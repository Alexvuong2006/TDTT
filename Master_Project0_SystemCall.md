# TỪ CON SỐ 0 ĐẾN 10 ĐIỂM VẤN ĐÁP: HỆ ĐIỀU HÀNH `xv6-riscv` & ĐỒ ÁN 0 (`trace` SYSTEM CALL)

> **Dành cho bạn:** Nếu bạn đang cảm thấy "mù mờ" về Hệ điều hành và chưa nhớ rõ Đồ án 0 hoạt động ra sao, **chỉ cần đọc thẳng từ Chương 0 đến Chương 12 theo đúng thứ tự**. Tài liệu được thiết kế theo nguyên tắc **không bao giờ dùng một thuật ngữ nào trước khi đã giải thích nó bằng ví dụ đời thường**. Đọc hết một lượt từ trên xuống dưới, mọi mảnh ghép sẽ tự khớp lại thành một bức tranh rõ như ban ngày!
>
> **Nhóm thực hiện:** Nhóm 4 (`24120070` – Vương Hữu Khang, `24120089` – Tạ Quang Mạnh, `24120122` – Phan Hữu Trọng Phúc)  
> **Mã nguồn:** `xv6-labs-2024` (nhánh `origin/syscall`), kiến trúc **RISC-V 64-bit**, chạy trên **QEMU**.

---

## LỘ TRÌNH 12 CHƯƠNG TĂNG DẦN TỪ CON SỐ 0

- **PHẦN A — NỀN TẢNG CHO NGƯỜI MỚI BẮT ĐẦU (Đọc để hiểu mọi thuật ngữ trước khi xem code)**
  - [Chương 0: Hệ điều hành là gì? `xv6`, RISC-V, QEMU là gì?](#chuong-0)
  - [Chương 1: Tiến trình (Process), `PID`, `fork()`, `exec()`, `exit()` là gì?](#chuong-1)
  - [Chương 2: Bên trong CPU có gì? Thanh ghi (Register) & Hợp ngữ (Assembly) cơ bản](#chuong-2)
  - [Chương 3: User Mode, Kernel Mode & System Call là gì? (Ẩn dụ đi ngân hàng)](#chuong-3)
  - [Chương 4: Toán học Bit & Bitmask — Giải mã các con số `32`, `2097152`, `32896`, `2147483647`](#chuong-4)
- **PHẦN B — CHÍNH THỨC VÀO ĐỒ ÁN 0 (Hiểu thiết kế & soi từng dòng code đã làm)**
  - [Chương 5: Đồ án 0 yêu cầu gì? Tư duy thiết kế 4 câu hỏi & Sơ đồ luồng chạy 10 bước](#chuong-5)
  - [Chương 6: Soi từng dòng code phía User Space (4 file sửa + `user/trace.c`)](#chuong-6)
  - [Chương 7: Soi từng dòng code phía Kernel Space (4 file sửa còn lại)](#chuong-7)
  - [Chương 8: Giải mã từng dòng output thực tế (`exec -> 3`, `open -> 3`, `read -> 1023, 966, 70, 0` & sao không có `exit`?)](#chuong-8)
- **PHẦN C — MỞ NẮP CA-PÔ HỆ ĐIỀU HÀNH (Đào sâu để lấy trọn điểm 9–10)**
  - [Chương 9: Bộ nhớ ảo Sv39, `TRAMPOLINE`, `TRAPFRAME` & Chuyến đi khứ hồi qua `trampoline.S` / `trap.c`](#chuong-9)
  - [Chương 10: Từ lúc bật máy tới Shell, `swtch.S`, Bí mật `forkret()`, `copyin`/`copyout`, Spinlock & Build](#chuong-10)
- **PHẦN D — TRA CỨU & THỰC CHIẾN VẤN ĐÁP**
  - [Chương 11: Từ điển tra cứu nhanh (Biến này, Hàm này, Macro này ở file nào, dòng nào?)](#chuong-11)
  - [Chương 12: Ngân hàng 35 Câu hỏi Vấn đáp (Sắp xếp từ 5 điểm → 8 điểm → 10 điểm) & Tóm tắt 60 giây](#chuong-12)

---

# PHẦN A — NỀN TẢNG CHO NGƯỜI MỚI BẮT ĐẦU

<a id="chuong-0"></a>
## Chương 0: Hệ điều hành là gì? `xv6`, RISC-V, QEMU là gì?

Trước khi đụng tới một dòng code nào, bạn cần biết chính xác 4 cái tên luôn xuất hiện trong môn này:

1. **Hệ điều hành (Operating System — OS) và Kernel (Hạt nhân) là gì?**
   - Máy tính thật sự chỉ có phần cứng vô tri: **CPU** (bộ não tính toán), **RAM** (bộ nhớ làm việc), **Ổ đĩa** (lưu file), **Bàn phím/Màn hình**.
   - Nếu không có người quản lý, 10 chương trình cùng chạy sẽ tranh nhau dùng CPU, ghi đè nát RAM của nhau và làm hỏng ổ đĩa.
   - **Hệ điều hành** chính là **người quản lý đứng ở giữa** phần cứng và các ứng dụng. Phần cốt lõi quyền lực nhất của hệ điều hành, chạy trực tiếp trên phần cứng, gọi là **Kernel (Hạt nhân)**.
2. **`xv6` là gì?**
   - Windows hay Linux dài hàng chục triệu dòng code, sinh viên không thể đọc nổi.
   - Các giáo sư đại học MIT đã viết ra **`xv6`** — một hệ điều hành mini hoàn chỉnh (chỉ khoảng vài nghìn dòng code C), có đủ hết mọi thứ của một hệ điều hành thật (quản lý tiến trình, bộ nhớ ảo, hệ thống file, system call...) để sinh viên tự tay đọc và sửa được!
3. **RISC-V là gì?**
   - CPU muốn hiểu lệnh thì phải nói chung một "ngôn ngữ máy" gọi là **kiến trúc tập lệnh (ISA)**. Laptop Windows thường dùng chip Intel/AMD (kiến trúc `x86`), điện thoại/Macbook dùng chip `ARM`, còn trong môn này `xv6` chạy trên kiến trúc mã nguồn mở hiện đại tên là **RISC-V 64-bit** (`rv64g`).
4. **QEMU là gì?**
   - Laptop của bạn dùng chip Intel/AMD chứ không có chip RISC-V thật! Nên ta dùng phần mềm **QEMU** để tạo ra một **cái máy tính ảo chạy chip RISC-V** ngay trong cửa sổ terminal của bạn. Khi bạn gõ `make qemu`, `xv6` sẽ khởi động bên trong cái máy ảo này.

> **Tóm lại Chương 0:** Bạn đang lập trình thêm tính năng mới vào phần lõi (**Kernel**) của một hệ điều hành mini (**`xv6`**) chạy trên chip **RISC-V** giả lập bằng **QEMU**.

---

<a id="chuong-1"></a>
## Chương 1: Tiến trình (Process), `PID`, `fork()`, `exec()`, `exit()` là gì?

### 1.1. Phân biệt Chương trình (Program) và Tiến trình (Process)
- **Chương trình (Program):** Là file thực thi nằm im trên ổ đĩa (ví dụ file `grep`, file `trace` trong ổ đĩa `fs.img`), giống như **cuốn sách dạy nấu ăn nằm trên kệ**.
- **Tiến trình (Process):** Là khi chương trình đó được nạp vào RAM và **đang thực sự chạy**, giống như **đầu bếp đang đứng nấu món ăn theo cuốn sách đó**. Bạn có thể mở 3 cửa sổ `grep` cùng lúc → đó là 1 chương trình nhưng tạo ra **3 tiến trình riêng biệt**.

### 1.2. `PID` và `struct proc` (Hồ sơ lý lịch của tiến trình)
- Để quản lý nhiều tiến trình cùng lúc, Kernel cấp cho mỗi tiến trình một con số nguyên duy nhất gọi là **`PID` (Process ID)** — giống như **số Căn cước công dân** (`1`, `2`, `3`, `4`...).
- Đồng thời, Kernel giữ cho mỗi tiến trình một **tờ hồ sơ lý lịch** gọi là **`struct proc`** (trong sách giáo khoa gọi là **PCB — Process Control Block**). Trong `xv6`, máy chạy tối đa **64 tiến trình** cùng lúc (`NPROC = 64`), tất cả nằm trong 1 mảng tĩnh `proc[64]`:
  ```c
  // File: kernel/param.h (dòng 1) & kernel/proc.c (dòng 11)
  #define NPROC 64               // Tối đa 64 tiến trình sống cùng lúc
  struct proc proc[NPROC];       // Kho chứa 64 tờ hồ sơ tiến trình

  // File: kernel/proc.h (dòng 85–108 — tờ hồ sơ lý lịch của mỗi tiến trình)
  struct proc {
    struct spinlock lock;
    enum procstate state;        // Trạng thái: UNUSED, RUNNABLE, RUNNING, SLEEPING, ZOMBIE...
    int pid;                     // Số CCCD (Process ID)
    struct proc *parent;         // Con trỏ tới tiến trình Cha
    uint64 sz;                   // Kích thước bộ nhớ User (byte)
    pagetable_t pagetable;       // Bản đồ bộ nhớ User riêng
    struct trapframe *trapframe; // Tủ giữ 31 thanh ghi User khi vào Kernel
    struct file *ofile[NOFILE];  // Mảng tối đa 16 cửa file đang mở (fd 0..15)
    struct inode *cwd;           // Thư mục làm việc hiện tại
    char name[16];               // Tên tiến trình (để debug)
    int trace_mask;              // [Đồ án 0 thêm vào] Bảng công tắc theo dõi syscall!
  };
  ```

### 1.3. Ba lệnh "sinh tử" của tiến trình: `fork()`, `exec()`, `exit()` / `wait()`
Trong hệ điều hành họ Unix (Linux, macOS, `xv6`), mọi chương trình mới đều được sinh ra bằng cặp đôi **`fork()` + `exec()`**:

1. **`fork()` — Nhân bản vô tính:**
   - Khi tiến trình A (gọi là **Cha**) gọi `fork()`, Kernel tạo ra một tiến trình B (gọi là **Con**) **giống hệt Cha** (copy toàn bộ bộ nhớ, biến, file đang mở, vị trí dòng code đang chạy dở).
   - Sau khi `fork()` xong, cả Cha lẫn Con cùng chạy tiếp từ dòng ngay sau `fork()`. Làm sao đoạn code biết mình đang chạy ở Cha hay ở Con? Nhờ **giá trị trả về** của `fork()`:
     ```c
     int pid = fork();
     if (pid == 0) {
       // Đoạn này CHỈ chạy ở tiến trình CON (vì Con nhận pid = 0)
     } else if (pid > 0) {
       // Đoạn này CHỈ chạy ở tiến trình CHA (vì Cha nhận PID thật của Con, ví dụ 4)
     } else {
       // pid == -1: Lỗi! Máy đã đầy 64 tiến trình, không đẻ thêm được nữa
     }
     ```
2. **`exec(tên_chương_trình, mảng_đối_số)` — Thay bộ quần áo mới:**
   - Lệnh `exec()` **KHÔNG tạo tiến trình mới**! Nó lấy chính tiến trình hiện tại, xóa sạch code/dữ liệu cũ trong RAM của tiến trình đó, rồi nạp code của chương trình mới vào chạy từ đầu hàm `main()`.
   - **HIỂU CỰC KỸ ĐIỂM NÀY:** Hãy coi tiến trình là **một con người**, còn chương trình đang chạy là **bộ quần áo** người đó mặc. `exec()` chỉ **thay quần áo mới**, còn con người đó vẫn giữ nguyên **số CCCD (`PID`)** và giữ nguyên **tờ hồ sơ `struct proc`** trong Kernel!
   - Nếu `exec()` thành công, nó không bao giờ quay lại dòng code cũ nữa (nhìn ví dụ thật ngay trong `user/trace.c:26–28`):
     ```c
     // File: user/trace.c (dòng 26–28)
     exec(nargv[0], nargv);          // Thành công -> thay áo thành grep, KHÔNG quay về đây nữa!
     printf("trace: exec failed\n"); // CHỈ chạy tới dòng này khi exec() bị lỗi (trả về -1)!
     exit(0);
     ```
   - **Tại sao Shell lại luôn ghép `fork()` + `exec()`?** Vì nếu Shell tự gọi `exec("grep")` luôn, chương trình Shell sẽ bị thay thế bằng `grep` và biến mất vĩnh viễn! Nên Shell phải `fork()` đẻ ra 1 đứa Con, rồi để đứa Con đó `exec("grep")`, còn Shell (Cha) vẫn sống khỏe mạnh chờ Con xong!
3. **`exit(mã_thoát)` và `wait()` — Kết thúc và dọn dẹp:**
   - Khi chạy xong, tiến trình gọi `exit(0)` (vd `user/grep.c:62`). Nó đóng hết file, đổi trạng thái sang **`ZOMBIE`** (đã chết nhưng vẫn giữ tờ hồ sơ lại chờ Cha đọc mã thoát) và rời khỏi CPU **vĩnh viễn** (`exit()` không bao giờ `return`!).
   - Tiến trình Cha gọi `wait()` (vd `user/init.c:42` hoặc `user/sh.c:170`) để chờ Con chết, đọc mã thoát của Con rồi xóa trắng tờ hồ sơ của Con:
     ```c
     // File: user/grep.c (dòng 62) & user/init.c (dòng 42)
     exit(0);                 // Tiến trình Con kết thúc, thành ZOMBIE
     wpid = wait((int *) 0);  // Tiến trình Cha chờ Con chết rồi thu gom hồ sơ
     ```

### 1.4. Áp dụng ngay: Tại sao khi chạy lệnh trong `xv6`, `PID` luôn là `3` và `open` luôn trả về `3`?
Khi bạn vừa bật `xv6` lên và thấy dấu nhắc `$ `:
1. Kernel tự tạo tiến trình đầu tiên **`PID 1`** chạy chương trình **`/init`** (`user/init.c:15-37`):
   ```c
   // File: user/init.c (dòng 19–37)
   if(open("console", O_RDWR) < 0){
     mknod("console", CONSOLE, 0);
     open("console", O_RDWR);     // Mở console -> chiếm cửa fd = 0 (stdin)
   }
   dup(0);                        // Nhân bản fd 0 -> chiếm cửa fd = 1 (stdout)
   dup(0);                        // Nhân bản fd 0 -> chiếm cửa fd = 2 (stderr)
   ...
   pid = fork();                  // PID 1 (init) đẻ ra tiến trình con PID 2!
   if(pid == 0){
     exec("sh", argv);            // PID 2 biến hình thành Shell (sh)
   }
   ```
   - Nhìn đoạn code trên bạn thấy ngay: `init` mở màn hình/bàn phím (`console`) thành **3 cửa vào/ra chuẩn (file descriptor)**: `0` = bàn phím (`stdin`), `1` = màn hình (`stdout`), `2` = kênh báo lỗi (`stderr`).
2. `init` (`PID 1`) `fork()` sinh ra **`PID 2`**, rồi `PID 2` `exec("sh")` chạy **Shell** (`user/sh.c`, kế thừa sẵn 3 cửa `0, 1, 2`).
3. Khi bạn gõ `$ trace 32 grep hello README` vào Shell (`PID 2`), hãy xem đúng 3 dòng code của Shell (`user/sh.c:168-170`):
   ```c
   // File: user/sh.c (dòng 168–170)
   if(fork1() == 0)               // Shell (PID 2) gọi fork() đẻ ra con PID 3!
     runcmd(parsecmd(buf));       // PID 3 chạy lệnh exec("trace", ...)
   wait(0);                       // Shell (PID 2) ngủ chờ PID 3 chạy xong
   ```
   - **`PID 3`** kế thừa sẵn 3 cửa `0, 1, 2`, rồi chạy `trace` → bật trace → gọi `exec("grep", ...)` (thay áo sang `grep`, **vẫn là `PID 3`**, vẫn giữ 3 cửa `0, 1, 2`).
   - Khi `grep` gọi `open("README")` để mở file, cửa `0, 1, 2` đã có chủ nên Kernel cấp số cửa trống nhỏ nhất tiếp theo là **`3`**!

> **Tóm lại Chương 1:** Bạn vừa hiểu luôn 2 bí ẩn lớn của đề bài: vì sao output luôn bắt đầu bằng `3:` (`PID 3`) và vì sao `syscall open -> 3` (`fd = 3`)!

---

<a id="chuong-2"></a>
## Chương 2: Bên trong CPU có gì? Thanh ghi (Register) & Hợp ngữ (Assembly) cơ bản

### 2.1. Thanh ghi (Register) là gì?
RAM thì rộng (hàng trăm MB) nhưng CPU chạy ra RAM lấy dữ liệu khá chậm. Vì vậy, ngay trong bụng CPU có **32 ô nhớ siêu tốc** kích thước 64-bit (8 byte) gọi là **Thanh ghi (Register)** — bạn cứ tưởng tượng như 32 tờ giấy nhớ dán ngay trên bàn làm việc của CPU.

Trong 32 thanh ghi của RISC-V, để hiểu Đồ án 0 bạn chỉ cần thuộc đúng **5 cái tên** sau:

| Tên thanh ghi | Nghĩa tiếng Anh | Vai trò dễ nhớ |
| :--- | :--- | :--- |
| **`PC`** | Program Counter | **Cái kẹp sách** — luôn trỏ tới địa chỉ dòng lệnh máy mà CPU đang chạy. Xong 1 lệnh (dài 4 byte), `PC` tự nhảy `+ 4` sang lệnh tiếp theo. |
| **`a0` đến `a5`** | Argument registers | **Ô truyền tham số** — Khi hàm A gọi hàm B (ví dụ `trace(32)`), đối số thứ nhất (`32`) được bỏ vào **`a0`**, đối số thứ hai vào `a1`... Khi hàm B chạy xong, **kết quả trả về** cũng được đặt lại vào **`a0`**! |
| **`a7`** | Argument 7 / Syscall number | **Ô ghi mã dịch vụ System Call** — Trước khi nhờ Kernel làm việc, User bắt buộc phải ghi mã số của System Call vào `a7` (ví dụ `22` cho `trace`, `5` cho `read`). |
| **`sp`** | Stack Pointer | **Con trỏ ngăn xếp** — Mỗi khi vào 1 hàm C, các biến cục bộ (như `int i;`, `int mask;`) được xếp chồng lên 1 vùng nhớ gọi là **Stack** (như chồng đĩa). `sp` luôn chỉ vào cái đĩa trên cùng. |
| **`ra`** | Return Address | **Địa chỉ đường về** — Giống như lúc bạn đang đọc trang 10 thì nhảy sang trang 50 tra từ điển: `ra` ghi nhớ *"lát tra xong nhớ quay lại trang 10!"*. |

> **Ví dụ siêu nhanh về `a0` và `ra`:** Khi `main()` ở dòng 17 gọi `int kq = trace(32);`:
> 1. Trình biên dịch bỏ số `32` vào **`a0`**, ghi địa chỉ dòng 18 vào **`ra`**, rồi nhảy vào hàm `trace`.
> 2. Hàm `trace` làm xong, bỏ kết quả `0` đè vào lại **`a0`**, rồi chạy lệnh `ret` (nhảy về địa chỉ trong **`ra`** là dòng 18).
> 3. Dòng 18 lấy số `0` từ **`a0`** gán vào biến `kq`! (Đó là lý do **`a0` vừa truyền tham số vào, vừa nhận kết quả về**!).

*(Ngoài 32 thanh ghi thông thường này, CPU còn có vài thanh ghi điều khiển đặc biệt gọi là **CSR** mà chỉ Kernel mới được đụng tới — ta sẽ làm quen từ từ ở Chương 9.)*

### 2.2. Hợp ngữ (Assembly) là gì?
Code C (`int x = 5;`) chỉ dành cho con người đọc. Trình biên dịch (`gcc`) sẽ dịch code C thành các lệnh siêu ngắn mà CPU hiểu trực tiếp — gọi là **Assembly (Hợp ngữ)**.

Trong Đồ án 0 phía User, bạn chỉ gặp đúng **3 lệnh Assembly** siêu đơn giản — ghép lại thành đúng 1 hàm trong `user/usys.S`:
```asm
# File: user/usys.S (sinh ra từ user/usys.pl)
.global trace
trace:
 li a7, SYS_trace   # 1. li (Load Immediate): bỏ con số 22 vào thanh ghi a7
 ecall              # 2. ecall (Environment Call): lệnh đặc biệt để gọi Kernel!
 ret                # 3. ret (Return): chạy xong rồi, nhảy về địa chỉ ghi trong ra
```

> **Tóm lại Chương 2:** Thanh ghi là ô nháp trong CPU. Gọi hàm thì bỏ tham số vào `a0..a5`, nhận kết quả về ở `a0`. Gọi Kernel thì ghi thêm mã số vào `a7` rồi chạy `ecall`.

---

<a id="chuong-3"></a>
## Chương 3: User Mode, Kernel Mode & System Call là gì? (Ẩn dụ đi ngân hàng)

Đây là khái niệm **quan trọng số 1** của toàn môn Hệ Điều Hành. Hãy tưởng tượng máy tính như **một ngân hàng**:

- **User Mode (Chế độ người dùng — U-Mode):** Là **sảnh khách hàng ngồi chờ**. Mọi chương trình bạn dùng (`sh`, `grep`, `trace`) đều chạy ở đây. Khách hàng chỉ được cầm đồ của riêng mình, **TUYỆT ĐỐI KHÔNG ĐƯỢC** tự trèo qua quầy vào kho tiền (ổ đĩa, RAM của chương trình khác, hay sổ quản lý `struct proc` của Kernel). Nhờ vậy, nếu một chương trình bị lỗi hay bị virus, nó không thể làm sập cả máy tính!
- **Kernel Mode / Supervisor Mode (Chế độ hạt nhân — S-Mode):** Là **phía sau quầy giao dịch và kho tiền**. Chỉ nhân viên ngân hàng (**Kernel của `xv6`**) mới được đứng ở đây, có toàn quyền đọc ổ cứng, điều khiển phần cứng, sửa sổ `struct proc`.
- **System Call (Lời gọi hệ thống):** Là **phiếu yêu cầu giao dịch**. Chương trình User muốn đọc file (`read`), tạo con (`fork`), hay bật camera theo dõi (`trace`) thì không thể tự làm được — nó phải điền phiếu nhờ Kernel làm hộ!

### Phân biệt "Gọi hàm thường" (Function Call) vs "System Call"
Hãy nhìn thẳng code thật của 2 hàm trong `xv6` để thấy sự khác biệt 1 trời 1 vực:
- **Gọi hàm thường** — ví dụ `atoi("32")` (`user/ulib.c:98-107`) chỉ tự tính toán trong User Mode, **không hề có `ecall`**:
  ```c
  // File: user/ulib.c (dòng 98–107) — Chạy 100% ở ghế khách hàng (User Mode)
  int
  atoi(const char *s)
  {
    int n = 0;
    while('0' <= *s && *s <= '9')
      n = n*10 + *s++ - '0';
    return n;
  }
  ```
- **Gọi System Call** — ví dụ `trace(32)` (`user/usys.S`, do `user/usys.pl` sinh ra) **bắt buộc nạp `a7` rồi bấm `ecall`** để nhờ Kernel ghi số `32` vào cuốn sổ `struct proc`:
  ```asm
  # File: user/usys.S — Phải nạp mã dịch vụ vào a7 và bấm chuông ecall!
  .global trace
  trace:
   li a7, SYS_trace   # Ghi mã dịch vụ 22 vào thanh ghi a7 (a0 đã chứa số 32)
   ecall              # Bấm chuông nâng quyền U-Mode -> S-Mode vào Kernel!
   ret                # Khi Kernel trả kết quả vào a0 và chạy sret, quay về đây!
  ```
- Tóm gọn 6 bước khi gọi `trace(32)`:
  1. Bỏ tham số `32` vào thanh ghi **`a0`**.
  2. Ghi mã dịch vụ `22` (`SYS_trace`) vào thanh ghi **`a7`**.
  3. Bấm chuông gọi nhân viên bằng lệnh phần cứng **`ecall`**.
  4. Phần cứng CPU lập tức **nâng quyền từ U-Mode lên S-Mode** và đưa CPU vào đúng **cửa đón khách duy nhất** của Kernel (cơ chế này gọi là **Trap** — Bẫy).
  5. Nhân viên (Kernel) đọc `a7` thấy số `22`, đọc `a0` lấy số `32`, ghi vào sổ `struct proc`, ghi kết quả `0` (thành công) lại vào `a0`.
  6. Nhân viên chạy lệnh phần cứng **`sret`** (Supervisor Return) để **hạ quyền từ S-Mode về U-Mode**, trả bạn về sảnh khách hàng với kết quả `0` nằm sẵn trong `a0`!

> **Tóm lại Chương 3:** System Call = điền `a0..a5` (tham số) + điền `a7` (mã syscall) + bấm `ecall` (lên Kernel) → Kernel làm hộ → ghi kết quả vào `a0` → bấm `sret` (về User).

---

<a id="chuong-4"></a>
## Chương 4: Toán học Bit & Bitmask — Giải mã `32`, `2097152`, `32896`, `2147483647`

Đừng sợ chữ "Bitmask", nó dễ như bật tắt công tắc đèn trong nhà bạn!

### 4.1. Biến `int` = Một bảng gồm 32 công tắc đèn
Trong ngôn ngữ C, một số nguyên `int` chiếm 4 byte = **32 bit**. Mỗi bit chỉ có thể là `0` (**TẮT**) hoặc `1` (**BẬT**). Ta đánh số 32 công tắc này **từ phải sang trái**, từ `0` đến `31`:

```text
Vị trí công tắc:  ...  7  6  5  4  3  2  1  0
Giá trị nhị phân: ...  0  0  1  0  0  0  0  0   = 2^5 = 32
                             ^
                     Công tắc số 5 đang BẬT!
```

Trong `xv6`, có **22 system call** được đánh số từ `1` đến `22`. Thay vì tạo 22 biến `bool` dài dòng tốn bộ nhớ, ta chỉ cần **đúng 1 biến `int trace_mask`** (4 byte) làm bảng công tắc:
- Công tắc số `1` đại diện cho `fork` (`SYS_fork = 1`)
- Công tắc số `5` đại diện cho `read` (`SYS_read = 5`)
- Công tắc số `22` đại diện cho `trace` (`SYS_trace = 22`)
- Công tắc nào bằng `1` → BẬT camera theo dõi syscall đó! Bằng `0` → TẮT!

### 4.2. Ba phép toán bit duy nhất cần biết (Lấy ví dụ cụ thể!)

1. **Dịch trái `1 << k` (Bật công tắc số `k`):**
   - Số `1` ở dạng nhị phân là `...0000 0001` (công tắc số `0` đang bật).
   - `1 << 5` nghĩa là đẩy số `1` sang trái 5 ô → `...0010 0000`. Trong hệ thập phân nó chính là **`2^5 = 32`**.
   - Muốn bật nhiều công tắc cùng lúc thì chỉ việc **cộng** (hoặc OR `|`) chúng lại!
     - Ví dụ muốn theo dõi cả `exec` (số 7: `2^7 = 128`) lẫn `open` (số 15: `2^15 = 32768`):
     - Ta cộng lại: `128 + 32768 = 32896`!
2. **Dịch phải `mask >> num` (Kéo công tắc số `num` về ô số `0`):**
   - Giả sử `mask = 32` (`...0010 0000`). Ta muốn xem công tắc số `5` đang bật hay tắt.
   - Ta đẩy cả dãy sang phải 5 ô: `32 >> 5` = `...0000 0001` → lúc này công tắc số `5` đã trượt về đúng ô ngoài cùng bên phải (ô số `0`)!
3. **Phép AND với 1 (`... & 1`) (Chỉ nhìn đúng ô số `0`):**
   - Phép `&` (AND): `1 & 1 = 1`, còn lại đều bằng `0`.
   - Khi lấy một số bất kỳ `& 1` (nhị phân `...0000 0001`), tất cả 31 ô bên trái bị nhân với `0` nên biến mất hết, chỉ còn sống sót đúng **ô số `0`**!
   - Ghép bước 2 và bước 3 lại, ta được công thức kiểm tra kinh điển của Đồ án 0:
     ```c
     if ((p->trace_mask >> num) & 1)
     ```
     - Nếu công tắc số `num` đang BẬT → kết quả là `1` (Đúng → in log!).
     - Nếu công tắc số `num` đang TẮT → kết quả là `0` (Sai → im lặng!).

### 4.3. Giải mã toàn bộ các con số trong bài chấm tự động (`grade-lab-syscall`)

Trích trực tiếp 6 kịch bản test trong file `grade-lab-syscall` (dòng 13–66):
```python
# File: grade-lab-syscall (dòng 13–66 — rút gọn)
r.run_qemu(shell_script(['trace 32 grep hello README']))          # 1 << 5  (read)
r.run_qemu(shell_script(['trace 2097152 grep hello README']))     # 1 << 21 (close)
r.run_qemu(shell_script(['trace 32896 grep hello README']))       # (1<<7) | (1<<15) (exec+open)
r.run_qemu(shell_script(['trace 2147483647 grep hello README']))  # 2^31 - 1 (tất cả 22 syscall)
r.run_qemu(shell_script(['grep hello README']))                   # mask = 0 (không in gì)
r.run_qemu(shell_script(['trace 2 usertests forkforkfork']))      # 1 << 1  (fork + kế thừa con)
```

| Lệnh test trong đề | Con số `mask` tính từ đâu ra? | Bật công tắc nào? |
| :--- | :--- | :--- |
| `trace 32 grep hello README` | `2^5 = 1 << 5 = 32` | Chỉ theo dõi `read` (số 5) |
| `trace 2097152 grep hello README` | `2^21 = 1 << 21 = 2097152` | Chỉ theo dõi `close` (số 21) |
| `trace 32896 grep hello README` | `2^7 + 2^15 = 128 + 32768 = 32896` | Theo dõi `exec` (7) và `open` (15) |
| `trace 2147483647 grep hello README` | `2^31 - 1` (nhị phân: `0111...1111`, 31 số `1`) | Bật TẤT CẢ công tắc từ `0..30` (theo dõi hết cả 22 syscall!) |
| `trace 2 usertests forkforkfork` | `2^1 = 1 << 1 = 2` | Chỉ theo dõi `fork` (số 1) |
| `grep hello README` (không `trace`) | `mask = 0` (toàn số `0`) | Không theo dõi gì cả |

### 4.4. Bảng đầy đủ 22 System Call trong `xv6` (`kernel/syscall.h`)

Toàn bộ file `kernel/syscall.h` (dòng 1–23):
```c
// File: kernel/syscall.h (dòng 1–23)
#define SYS_fork    1
#define SYS_exit    2
#define SYS_wait    3
#define SYS_pipe    4
#define SYS_read    5
#define SYS_kill    6
#define SYS_exec    7
#define SYS_fstat   8
#define SYS_chdir   9
#define SYS_dup    10
#define SYS_getpid 11
#define SYS_sbrk   12
#define SYS_sleep  13
#define SYS_uptime 14
#define SYS_open   15
#define SYS_write  16
#define SYS_mknod  17
#define SYS_unlink 18
#define SYS_link   19
#define SYS_mkdir  20
#define SYS_close  21
#define SYS_trace  22   // [MỚI THÊM cho Đồ án 0]
```

| Số (`num`) | Tên Macro | Chuỗi in ra | Giá trị `1 << num` | Nơi xử lý trong Kernel |
| :-: | :--- | :--- | ---: | :--- |
| 1 | `SYS_fork` | `"fork"` | 2 | `sys_fork` (`kernel/sysproc.c`) |
| 2 | `SYS_exit` | `"exit"` | 4 | `sys_exit` (`kernel/sysproc.c`) |
| 3 | `SYS_wait` | `"wait"` | 8 | `sys_wait` (`kernel/sysproc.c`) |
| 4 | `SYS_pipe` | `"pipe"` | 16 | `sys_pipe` (`kernel/sysfile.c`) |
| 5 | `SYS_read` | `"read"` | 32 | `sys_read` (`kernel/sysfile.c`) |
| 6 | `SYS_kill` | `"kill"` | 64 | `sys_kill` (`kernel/sysproc.c`) |
| 7 | `SYS_exec` | `"exec"` | 128 | `sys_exec` (`kernel/sysfile.c`) |
| 8 | `SYS_fstat` | `"fstat"` | 256 | `sys_fstat` (`kernel/sysfile.c`) |
| 9 | `SYS_chdir` | `"chdir"` | 512 | `sys_chdir` (`kernel/sysfile.c`) |
| 10 | `SYS_dup` | `"dup"` | 1024 | `sys_dup` (`kernel/sysfile.c`) |
| 11 | `SYS_getpid` | `"getpid"` | 2048 | `sys_getpid` (`kernel/sysproc.c`) |
| 12 | `SYS_sbrk` | `"sbrk"` | 4096 | `sys_sbrk` (`kernel/sysproc.c`) |
| 13 | `SYS_sleep` | `"sleep"` | 8192 | `sys_sleep` (`kernel/sysproc.c`) |
| 14 | `SYS_uptime` | `"uptime"` | 16384 | `sys_uptime` (`kernel/sysproc.c`) |
| 15 | `SYS_open` | `"open"` | 32768 | `sys_open` (`kernel/sysfile.c`) |
| 16 | `SYS_write` | `"write"` | 65536 | `sys_write` (`kernel/sysfile.c`) |
| 17 | `SYS_mknod` | `"mknod"` | 131072 | `sys_mknod` (`kernel/sysfile.c`) |
| 18 | `SYS_unlink` | `"unlink"` | 262144 | `sys_unlink` (`kernel/sysfile.c`) |
| 19 | `SYS_link` | `"link"` | 524288 | `sys_link` (`kernel/sysfile.c`) |
| 20 | `SYS_mkdir` | `"mkdir"` | 1048576 | `sys_mkdir` (`kernel/sysfile.c`) |
| 21 | `SYS_close` | `"close"` | 2097152 | `sys_close` (`kernel/sysfile.c`) |
| **22** | **`SYS_trace`** | **`"trace"`** | **4194304** | **`sys_trace` (`kernel/sysproc.c`)** |

---

# PHẦN B — CHÍNH THỨC VÀO ĐỒ ÁN 0

Chúc mừng bạn! Sau khi đọc xong Phần A, bạn đã nắm đủ 100% ngôn ngữ của Hệ điều hành. Bây giờ mở code Đồ án 0 ra, bạn sẽ thấy mọi thứ cực kỳ logic và dễ hiểu!

<a id="chuong-5"></a>
## Chương 5: Đồ án 0 yêu cầu gì? Tư duy thiết kế 4 câu hỏi & Luồng chạy 10 bước

### 5.1. Tư duy thiết kế Đồ án 0 từ con số 0 (Ghép từng mảnh ghép một!)

Trước khi nhìn vào code thật, hãy tạm quên hết mọi file phức tạp đi. Hãy đặt mình vào vị trí một sinh viên **tự nghĩ cách làm Đồ án 0 từ đầu**.

**Mục tiêu đề bài nói bằng tiếng Việt bình dân là:**
> Khi người dùng gõ `$ trace 32 grep hello README`, chương trình `trace` sẽ nhắn với Kernel: *"Này Kernel, từ giờ hễ tôi (hoặc con cháu tôi) gọi lệnh `read` (mã bit `32`) thì nhớ in kết quả ra màn hình giúp tôi nhé!"*. Sau đó `trace` biến hình thành `grep` để chạy thật. Còn các tiến trình khác (như Shell `sh`) thì **không bị in gì cả**.

Để làm được đúng điều đó, ta sẽ lần lượt gặp **4 bài toán nhỏ**. Giải xong 4 bài toán này là xong trọn vẹn 100% Đồ án 0!

---

#### Mảnh ghép 1: Làm sao bên User có "nút bấm" gọi `trace(32)` để gửi yêu cầu vào Kernel?

* **Vấn đề gặp phải:** `xv6` bản gốc chỉ có sẵn 21 system call (đánh số từ `1` đến `21`), hoàn toàn chưa có `trace`. Nếu bạn cứ thế viết `trace(32);` trong code C bên User, máy tính sẽ báo lỗi ngay vì không biết `trace` là ai, mã dịch vụ số mấy, và làm sao bấm chuông `ecall`.
* **Cách giải quyết — nối một dây chuyền gồm 4 mắt xích (xem thẳng 4 dòng code thêm vào):**
  ```c
  // 1. File: kernel/syscall.h (dòng 23) — đặt mã số dịch vụ
  #define SYS_trace  22

  // 2. File: user/user.h (dòng 25) — ghi tên hàm vào "thực đơn" User
  int trace(int);
  ```
  ```perl
  # 3. File: user/usys.pl (dòng 39) — tự sinh 3 lệnh Assembly (li a7, 22; ecall; ret)
  entry("trace");
  ```
  ```makefile
  # 4. File: Makefile (dòng 197) — đưa chương trình user/trace.c vào ổ đĩa ảo fs.img
  UPROGS=\
  	...
  	$U/_trace\
  ```
  1. **Đặt mã số dịch vụ (`kernel/syscall.h`):** Vì số `1..21` đã có chủ, ta đặt thêm `#define SYS_trace 22`. Cả bên User lẫn bên Kernel đều nhìn chung con số `22` này để hiểu ý nhau.
  2. **Ghi tên hàm vào "thực đơn" User (`user/user.h`):** Thêm dòng `int trace(int);` để trình biên dịch C bên User biết hàm `trace` nhận vào 1 số `int` (`mask`) và trả về 1 số `int`.
  3. **Tạo đoạn mã Assembly bấm chuông `ecall` (`user/usys.pl`):** Bạn nhớ Chương 2 và 3 chứ? Muốn gọi Kernel thì phải nạp mã `22` vào thanh ghi `a7` rồi chạy `ecall`. Thay vì bắt bạn viết tay bằng Assembly, `xv6` có sẵn file kịch bản `user/usys.pl`. Bạn chỉ cần thêm đúng 1 dòng `entry("trace");`, lúc biên dịch nó tự đẻ ra 3 lệnh Assembly (`li a7, 22; ecall; ret`)!
  4. **Đưa chương trình `trace` vào ổ đĩa ảo (`Makefile`):** Chương trình `user/trace.c` (đề bài đã tạo sẵn ở nhánh `syscall`) là nơi nhận dòng lệnh `trace 32 grep hello README`, gọi `trace(32)` rồi gọi `exec("grep", ...)`. Ta thêm `$U/_trace\` vào `Makefile` để khi build, máy biên dịch file này và chép vào ổ đĩa ảo `fs.img` của `xv6`. *(Nếu quên bước này, vào `xv6` gõ `trace` sẽ báo không tìm thấy lệnh!)*

---

#### Mảnh ghép 2: Kernel nhận được số `32` rồi thì cất ở đâu, và quản lý nó thế nào?

* **Vấn đề gặp phải:** Sau khi User gọi `trace(32)` xong, phải một lúc sau chương trình `grep` mới chạy và gọi `read()`. Lúc đó Kernel phải **nhớ được** rằng tiến trình này đang bật công tắc `32`! Vậy **cất số `32` vào đâu?**
  - *Nếu cất vào 1 biến toàn cục chung cho cả hệ điều hành:* **SAI!** Vì khi `PID 3` bật `trace(32)`, cả Shell (`PID 2`) lẫn các tiến trình khác cũng sẽ bị in log theo!
  - *Giải pháp đúng:* Nhớ Chương 1 không? Mỗi tiến trình đều có một **tờ hồ sơ lý lịch riêng** trong Kernel gọi là **`struct proc`**. Ta cất riêng vào tờ hồ sơ của từng tiến trình!
* **Cách giải quyết (sửa 2 file — xem thẳng 4 dòng code thêm vào):**
  ```c
  // 1. File: kernel/proc.h (dòng 107) — thêm 1 ô mới vào tờ hồ sơ struct proc
  struct proc {
    ...
    int trace_mask;              // Bảng 32 công tắc theo dõi syscall riêng của tiến trình
  };

  // 2. File: kernel/proc.c (dòng 149, 173, 309) — chăm sóc trace_mask theo vòng đời tiến trình
  // Trong allocproc():  p->trace_mask = 0;            // Mới tạo -> tắt hết mặc định
  // Trong freeproc():   p->trace_mask = 0;            // Chết/thu hồi -> xóa sạch
  // Trong fork():       np->trace_mask = p->trace_mask; // Đẻ con -> con kế thừa của cha!
  ```
  - *Lúc tiến trình đổi sang chạy chương trình khác (`exec`):* **Không cần sửa gì cả!** Vì như Chương 1 đã giải thích, `exec()` chỉ thay "bộ quần áo" (code bên User), còn tờ hồ sơ `struct proc` vẫn giữ nguyên nên `trace_mask` tự động còn nguyên!

---

#### Mảnh ghép 3: Viết hàm "nhân viên tiếp nhận" trong Kernel để đọc số `32` và ghi vào hồ sơ

* **Vấn đề gặp phải:** Khi User gọi `trace(32)` và bấm `ecall`, số `32` đang nằm trong thanh ghi `a0` của User. Ngay khi CPU nhảy vào Kernel, phần cứng và đoạn mã đón khách đã cất toàn bộ 31 thanh ghi của User (gồm cả `a0 = 32`) vào một cái **"tủ giữ đồ"** gắn kèm theo tiến trình gọi là **`trapframe`** *(chi tiết cái tủ ở Chương 9; hiện tại chỉ cần nhớ `p->trapframe->a0` chính là chỗ chứa số `32` mà User vừa gửi lên!)*. Bây giờ ta cần viết một hàm trong Kernel để lấy số `32` đó ra và lưu vào `trace_mask`.
* **Cách giải quyết (`kernel/sysproc.c:95–102`):** Viết hàm `sys_trace()` gồm đúng 3 dòng xử lý siêu ngắn gọn:
  ```c
  // File: kernel/sysproc.c (dòng 95–102)
  uint64
  sys_trace(void)
  {
    int mask;
    argint(0, &mask);            // 1. Lấy tham số đầu tiên (từ a0) bỏ vào mask (= 32)
    myproc()->trace_mask = mask; // 2. Ghi vào hồ sơ tiến trình đang chạy
    return 0;                    // 3. Báo thành công về cho User
  }
  ```

---

#### Mảnh ghép 4: Lắp "máy kiểm tra & in log" ở đâu để theo dõi được TẤT CẢ 22 System Call?

* **Vấn đề gặp phải:** `xv6` có tới 22 system call (`read`, `open`, `fork`, `close`, `exec`...). Chẳng lẽ ta phải chui vào cả 22 hàm khác nhau để dán lệnh `printf` vào từng chỗ sao? Làm thế vừa cực vừa dễ quên!
* **Điểm thông minh của kiến trúc `xv6`:** Mọi system call từ User bấm `ecall` đi vào Kernel **đều phải đi qua MỘT "quầy lễ tân" duy nhất** là hàm **`syscall()`** nằm trong file **`kernel/syscall.c`**!
  - Bình thường, quầy lễ tân `syscall()` làm 3 bước:
    1. Nhìn vào thanh ghi `a7` để biết khách gọi mã dịch vụ số mấy (gọi là `num`, ví dụ `num = 5` là `read`, `num = 22` là `trace`).
    2. Tra một **danh bạ con trỏ hàm (`syscalls[]`)** để gọi đúng nhân viên xử lý (ví dụ `syscalls[5]()` gọi `sys_read()`, `syscalls[22]()` gọi `sys_trace()`).
    3. Nhân viên làm xong trả kết quả về, lễ tân cất kết quả đó vào ô **`p->trapframe->a0`** để lát nữa trao lại cho User.
* **Cách giải quyết — ta chỉ cần lắp thêm đúng 3 thứ ngay tại quầy lễ tân (`kernel/syscall.c`):**
  ```c
  // File: kernel/syscall.c (dòng 104, 130, 133–156, 168–171)
  extern uint64 sys_trace(void);
  static uint64 (*syscalls[])(void) = { ... [SYS_trace] sys_trace }; // 1. Đăng ký vào danh bạ
  static char *syscall_names[]      = { ... [SYS_read] "read", ..., [SYS_trace] "trace" }; // 2. Bảng dịch số -> chữ

  // 3. Trong hàm syscall(): gọi hàm xong rồi kiểm tra công tắc để in log!
  p->trapframe->a0 = syscalls[num]();
  if ((p->trace_mask >> num) & 1) {
    printf("%d: syscall %s -> %d\n", p->pid, syscall_names[num], (int)p->trapframe->a0);
  }
  ```
  *(Hiểu nôm na: Nhân viên vừa làm xong và bỏ kết quả vào `a0`, lễ tân lập tức liếc vào tờ hồ sơ của tiến trình xem công tắc số `num` có đang BẬT không — nếu BẬT thì in ngay `<PID>: syscall <tên> -> <kết_quả>` lên màn hình! Nhờ đặt ở quầy lễ tân chung này, chỉ cần viết đúng 3 dòng code mà theo dõi được hết cả 22 system call!)*

---

#### Tóm gọn 4 mảnh ghép ↔ 8 file sửa (Nhìn một phát nhớ trọn Đồ án 0!)

| Mảnh ghép | Nhiệm vụ chính | Các file cần sửa |
| :--- | :--- | :--- |
| **1. Tạo nút bấm bên User** | Đặt mã số `22`, khai báo hàm, sinh lệnh `ecall`, đóng gói lệnh `trace` | `kernel/syscall.h`, `user/user.h`, `user/usys.pl`, `Makefile` |
| **2. Chỗ cất `mask` trong Kernel** | Thêm ô `trace_mask` vào hồ sơ tiến trình; lo khởi tạo, xóa, kế thừa khi `fork` | `kernel/proc.h`, `kernel/proc.c` |
| **3. Nhân viên nhận `mask`** | Đọc `mask` từ `a0` bằng `argint(0, &mask)` và lưu vào `myproc()->trace_mask` | `kernel/sysproc.c` |
| **4. Quầy lễ tân kiểm tra & in log** | Đăng ký `sys_trace`, thêm bảng tên chuỗi, kiểm tra bitmask rồi `printf` | `kernel/syscall.c` |

*(Bây giờ bạn đã thấy rõ bức tranh toàn cảnh rồi — sang Chương 6 và Chương 7 ta sẽ mở từng file trong 8 file này ra soi kỹ từng dòng code nhé!)*

### 5.2. Luồng chạy 10 bước quay chậm khi gõ `$ trace 32 grep hello README`

Đầu tiên, hãy nhìn **bản đồ tổng thể 10 bước** dưới đây, rồi đọc ngay phần **giải thích quay chậm từng bước** ở ngay bên dưới (chia thành 3 màn rất dễ hình dung!):

```mermaid
flowchart TD
    S1["Bước 1: Shell (PID 2) nhận lệnh<br>fork() sinh ra tiến trình con PID 3, con gọi exec('trace')"]
    S2["Bước 2: user/trace.c (User Mode)<br>Đổi chữ '32' thành số 32 bằng atoi()<br>Gọi trace(32) với tham số 32 đặt sẵn trong a0"]
    S3["Bước 3: user/usys.S (User Mode)<br>Nạp mã dịch vụ 22 (SYS_trace) vào thanh ghi a7<br>Bấm chuông ecall để nhảy vào Kernel"]
    S4["Bước 4: Phần cứng + kernel/trampoline.S (uservec)<br>Nâng U-Mode → S-Mode<br>Cất 31 thanh ghi User vào tủ TRAPFRAME<br>Đổi sang bản đồ bộ nhớ Kernel"]
    S5["Bước 5: kernel/trap.c (usertrap)<br>Kiểm tra thấy scause == 8 (đúng là System Call)<br>Tăng epc += 4 để lát quay về nhảy qua lệnh ecall<br>Gọi hàm điều phối syscall()"]
    S6["Bước 6: kernel/syscall.c (syscall)<br>Đọc a7 = 22 → tra bảng syscalls[22]<br>Gọi hàm sys_trace() trong kernel/sysproc.c"]
    S7["Bước 7: kernel/sysproc.c (sys_trace)<br>Dùng argint(0, mask) đọc số 32 từ trapframe.a0<br>Lưu vào hồ sơ tiến trình: trace_mask = 32<br>Trả về 0"]
    S8["Bước 8: Quay về syscall() → usertrapret() → sret<br>Ghi kết quả 0 vào trapframe.a0<br>Kiểm tra bit 22 của 32 bằng 0 nên không in<br>Trả 31 thanh ghi về User Space (với a0 = 0)"]
    S9["Bước 9: trace.c gọi exec('grep', ['grep','hello','README'])<br>Thay bộ quần áo sang code của grep<br>Hồ sơ struct proc giữ nguyên → trace_mask vẫn là 32!"]
    S10["Bước 10: grep chạy và gọi read() đọc README<br>Mỗi lần sys_read() làm xong, syscall() kiểm tra:<br>Bit 5 của 32 bằng 1 → IN RA MÀN HÌNH:<br>3: syscall read → 1023"]

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8 --> S9 --> S10
```

---

#### Màn 1: Khách hàng gọi `trace(32)` và bước qua cửa vào Kernel (Bước 1 → Bước 5)

* **Bước 1 — Shell (`PID 2`) nhận lệnh và đẻ ra `PID 3`:**
  - Bạn gõ `$ trace 32 grep hello README` rồi nhấn Enter. Shell (`PID 2`) chạy `fork1()` đẻ con `PID 3`, rồi con chạy `runcmd()` gọi `exec("trace", ...)`:
    ```c
    // File: user/sh.c (dòng 168–170 và dòng 75–81 trong runcmd())
    if(fork1() == 0)                 // Shell (PID 2) đẻ ra con PID 3
      runcmd(parsecmd(buf));         // Con chạy runcmd()
    wait(0);                         // Shell (PID 2) ngủ chờ con làm xong
    ...
    case EXEC:
      ecmd = (struct execcmd*)cmd;
      exec(ecmd->argv[0], ecmd->argv); // PID 3 gọi exec("trace", ["trace","32",...])
    ```
  - Lúc này tờ hồ sơ của `PID 3` đang có `trace_mask = 0` (chưa bật công tắc nào).

* **Bước 2 — `user/trace.c` chuẩn bị gọi `trace(32)` (đang ở User Mode):**
  ```c
  // File: user/trace.c (dòng 17–20)
  if (trace(atoi(argv[1])) < 0) {    // atoi("32") = 32 -> gọi trace(32)!
    fprintf(2, "%s: trace failed\n", argv[0]);
    exit(1);
  }
  ```
  - Theo quy ước RISC-V (Chương 2), ngay trước khi nhảy vào hàm `trace`, trình biên dịch tự động bỏ số **`32`** vào thanh ghi **`a0`**.

* **Bước 3 — `user/usys.S` nạp mã dịch vụ `22` và bấm chuông `ecall` (vẫn ở User Mode):**
  - CPU nhảy tới đoạn mã Assembly ngắn ngủn của hàm `trace` trong `user/usys.S` (do `user/usys.pl` sinh ra):
    ```asm
    # File: user/usys.S (được sinh tự động từ user/usys.pl)
    .global trace
    trace:
     li a7, SYS_trace   # Bỏ số 22 vào thanh ghi a7 (a0 đã chứa sẵn số 32!)
     ecall              # Bấm chuông gọi Kernel!
     ret                # Sau khi Kernel trả về, nhảy ngược về user/trace.c
    ```
  - Lúc bấm `ecall`, trên phiếu yêu cầu đã có đủ 2 thông tin: `a7 = 22` (*"tôi muốn dùng dịch vụ `trace`"*), `a0 = 32` (*"tham số là `32`"*).

* **Bước 4 — Phần cứng CPU & `kernel/trampoline.S` (`uservec`) đón khách vào Kernel:**
  - Ngay khoảnh khắc `ecall` chạy, phần cứng CPU tự làm liền một mạch: nâng quyền từ **User Mode → Kernel Mode (S-Mode)**, cắm kẹp sách `sepc` tại dòng `ecall`, ghi nguyên nhân `scause = 8` (mã số quy ước cho *"khách vừa bấm `ecall` gọi System Call"*), rồi nhảy vào cửa đón khách tên là **`uservec`** (`kernel/trampoline.S:22–98`):
    ```asm
    # File: kernel/trampoline.S (dòng 22–98 — rút gọn phần lặp 30 thanh ghi)
    uservec:
            csrw sscratch, a0      # Đặt tạm a0 (= 32) lên khay phụ sscratch để khỏi mất!
            li a0, TRAPFRAME       # Mở tủ giữ đồ TRAPFRAME của PID 3
            sd ra, 40(a0)          # Cất lần lượt 30 thanh ghi User vào tủ
            ...
            sd a7, 168(a0)         # Cất a7 (= 22, SYS_trace) vào p->trapframe->a7
            ...
            csrr t0, sscratch      # Lấy lại a0 gốc (= 32) từ khay phụ sscratch
            sd t0, 112(a0)         # Cất a0 (= 32) vào p->trapframe->a0!

            ld sp, 8(a0)           # Chuyển sang dùng Kernel Stack (kernel_sp)
            ld tp, 32(a0)          # Khôi phục số thứ tự lõi CPU (kernel_hartid)
            ld t0, 16(a0)          # Nạp địa chỉ hàm C usertrap() vào t0
            ld t1, 0(a0)           # Nạp bản đồ bộ nhớ Kernel (kernel_satp) vào t1
            sfence.vma zero, zero  # Chờ cất tủ xong hẳn
            csrw satp, t1          # Đổi sang bản đồ bộ nhớ Kernel!
            sfence.vma zero, zero  # Xóa bộ nhớ đệm địa chỉ cũ (TLB)
            jr t0                  # Nhảy thẳng vào hàm C usertrap() trong kernel/trap.c!
    ```
  - Nhìn vào code trên bạn thấy tận mắt: trước khi vào `usertrap()`, trong tủ `TRAPFRAME` của `PID 3` đã cất gọn **`a0 = 32`** (offset `112`) và **`a7 = 22`** (offset `168`)! *(Chương 9 sẽ giải thích sâu thêm vì sao cần `sscratch`, `TRAMPOLINE` và `sfence.vma`.)*

* **Bước 5 — `kernel/trap.c` (`usertrap()`) phân loại yêu cầu và gọi `syscall()`:**
  - Xem trực tiếp code thật của `usertrap()` trong `kernel/trap.c`:
    ```c
    // File: kernel/trap.c (dòng 51–68)
    p->trapframe->epc = r_sepc();   // Cất kẹp sách vào tủ (đang trỏ vào lệnh ecall)

    if(r_scause() == 8){            // Đúng số 8 -> đây là System Call từ User Mode!
      if(killed(p))
        exit(-1);

      p->trapframe->epc += 4;       // Dịch kẹp sách +4 byte sang lệnh 'ret' kế tiếp!
      intr_on();                    // Bật lại ngắt (vì đã đọc xong sepc/scause)
      syscall();                    // Gọi quầy lễ tân syscall()!
    }
    ```
  - Nếu không có dòng `p->trapframe->epc += 4;`, lát quay về User CPU sẽ chạy lại đúng lệnh `ecall` cũ và lặp vô tận!

---

#### Màn 2: Kernel bật công tắc `trace_mask = 32` rồi đưa khách về User (Bước 6 → Bước 8)

* **Bước 6 — Quầy lễ tân `syscall()` (`kernel/syscall.c`) gọi đúng nhân viên `sys_trace()`:**
  - Xem trực tiếp code thật của `syscall()` trong `kernel/syscall.c`:
    ```c
    // File: kernel/syscall.c (dòng 164–171)
    num = p->trapframe->a7;                                  // Mở tủ đọc a7 -> num = 22
    if(num > 0 && num < NELEM(syscalls) && syscalls[num]) {  // 22 hợp lệ (1..22)
      p->trapframe->a0 = syscalls[num]();                    // Gọi syscalls[22]() = sys_trace()
      if((p->trace_mask >> num) & 1) {                       // Kiểm tra công tắc số 22
        printf("%d: syscall %s -> %d\n", p->pid, syscall_names[num], (int)p->trapframe->a0);
      }
    }
    ```

* **Bước 7 — Nhân viên `sys_trace()` (`kernel/sysproc.c`) ghi số `32` vào hồ sơ `PID 3`:**
  - Xem trực tiếp code thật của `sys_trace()` trong `kernel/sysproc.c`:
    ```c
    // File: kernel/sysproc.c (dòng 95–102)
    uint64
    sys_trace(void)
    {
      int mask;
      argint(0, &mask);            // Mở tủ lấy p->trapframe->a0 (= 32) bỏ vào mask
      myproc()->trace_mask = mask; // Ghi 32 vào tờ hồ sơ struct proc của PID 3!
      return 0;                    // Báo thành công
    }
    ```
  - **(Từ giây phút này, công tắc số 5 `read` của `PID 3` đã chính thức BẬT!)**

* **Bước 8 — Lễ tân chốt sổ và đưa khách quay về User Space (`syscall()` → `usertrapret()` → `userret` → `sret`):**
  - Quay về `kernel/syscall.c:168–171`: Lễ tân ghi kết quả `0` vào tủ **`p->trapframe->a0 = 0`** (ghi đè lên số `32` cũ), rồi kiểm tra công tắc số `22`:
    ```c
    // File: kernel/syscall.c (dòng 168–171)
    p->trapframe->a0 = syscalls[num]();        // Ghi kết quả 0 vào p->trapframe->a0
    if((p->trace_mask >> num) & 1) {           // (32 >> 22) & 1 == 0 -> không in!
      printf("%d: syscall %s -> %d\n", p->pid, syscall_names[num], (int)p->trapframe->a0);
    }
    ```
    *(Lưu ý: nếu lúc đầu bạn gõ `trace 2147483647` thì bit `22` cũng đang bật, nên ngay tại dòng `170` nó sẽ in `3: syscall trace -> 0`!)*
  - `syscall()` xong việc, quay lại dòng `83` của `kernel/trap.c` gọi **`usertrapret()`**, rồi `usertrapret()` nhảy sang **`userret`** (`kernel/trampoline.S`) để chạy `sret`:
    ```c
    // File: kernel/trap.c (dòng 83 và trích cốt lõi hàm usertrapret() dòng 90–130)
    usertrapret();
    ...
    intr_off();                                // Tắt ngắt vì sắp đổi stvec về uservec
    w_stvec(TRAMPOLINE + (uservec - trampoline)); // Đặt lại cửa đón cho lần ecall sau
    unsigned long x = r_sstatus();
    x &= ~SSTATUS_SPP;                         // Đặt SPP = 0 -> hẹn sret hạ về User Mode
    x |= SSTATUS_SPIE;                         // Bật lại ngắt khi về User Mode
    w_sstatus(x);
    w_sepc(p->trapframe->epc);                 // Cắm lại kẹp sách vào lệnh 'ret' của usys.S!
    uint64 satp = MAKE_SATP(p->pagetable);
    ((void (*)(uint64))trampoline_userret)(satp); // Gọi userret(satp) trong trampoline.S
    ```
    ```asm
    # File: kernel/trampoline.S (dòng 101–151 — trích cốt lõi userret)
    userret:
            sfence.vma zero, zero
            csrw satp, a0          # Đổi lại sang bản đồ bộ nhớ của User!
            sfence.vma zero, zero
            li a0, TRAPFRAME
            ld ra, 40(a0)          # Khôi phục 30 thanh ghi cũ cho User
            ...
            ld a0, 112(a0)         # Khôi phục a0 = 0 (kết quả trả về của trace!)
            sret                   # Hạ S-Mode -> U-Mode, nhảy về lệnh 'ret' trong user/usys.S!
    ```
  - CPU hạ về User Mode, chạy lệnh `ret` trong `user/usys.S`, quay về đúng dòng `17` của `user/trace.c` với kết quả `trace(32) == 0`!

---

#### Màn 3: Biến hình thành `grep` và bắt đầu in log khi gọi `read()` (Bước 9 → Bước 10)

Đây là phần nhiều bạn dễ "lơ mơ" nhất: *Tại sao `trace.c` bật công tắc xong, chuyển sang chạy `grep` (một file code khác hẳn), mà mỗi lần `grep` đọc file thì Kernel lại tự động in ra đúng 4 dòng `1023`, `966`, `70`, `0`?* Hãy quay thật chậm từng bước!

---

* **Bước 9 — `user/trace.c` gọi `exec("grep", ...)` để "thay áo" thành `grep`:**
  1. **Chuẩn bị lệnh con ở `user/trace.c` (dòng 22–26):**  
     Sau khi `trace(32)` trả về `0`, `trace.c` cắt bỏ 2 từ đầu (`"trace"`, `"32"`), chép 3 từ còn lại sang mảng `nargv = ["grep", "hello", "README", 0]` rồi gọi `exec`:
     ```c
     // File: user/trace.c (dòng 22–26)
     for(i = 2; i < argc && i < MAXARG; i++){
       nargv[i-2] = argv[i];       // nargv[0]="grep", nargv[1]="hello", nargv[2]="README"
     }
     nargv[argc-2] = 0;            // nargv[3] = 0 (NULL đánh dấu hết mảng)
     exec(nargv[0], nargv);        // tức là exec("grep", ["grep", "hello", "README", 0])
     ```
  2. **Đi vào Kernel qua `user/usys.S` → `syscall()` → `sys_exec()` (`kernel/sysfile.c:434–469`):**  
     ```asm
     # File: user/usys.S — stub của exec
     .global exec
     exec:
      li a7, SYS_exec              # Nạp mã 7 vào thanh ghi a7 (a0="grep", a1=nargv)
      ecall                        # Bấm chuông vào Kernel!
      ret
     ```
     ```c
     // File: kernel/sysfile.c (dòng 434–469 — trích cốt lõi sys_exec())
     uint64 sys_exec(void) {
       char path[MAXPATH], *argv[MAXARG];
       argaddr(1, &uargv);                   // Lấy con trỏ mảng nargv từ a1
       if(argstr(0, path, MAXPATH) < 0) return -1; // Copy chuỗi "grep" từ User sang Kernel
       for(i=0;; i++){                       // Lần lượt copy từng chuỗi "grep", "hello", "README"
         fetchaddr(uargv+sizeof(uint64)*i, (uint64*)&uarg);
         if(uarg == 0){ argv[i] = 0; break; }
         argv[i] = kalloc();
         fetchstr(uarg, argv[i], PGSIZE);
       }
       int ret = exec(path, argv);           // Gọi hàm exec() thật trong kernel/exec.c!
       ...
       return ret;                           // Trả về argc (= 3) cho syscall()!
     }
     ```
  3. **Bên trong `kernel/exec.c`, Kernel làm 4 việc để "thay bộ quần áo":**
     ```c
     // File: kernel/exec.c (dòng 36, 49, 91–131 — các bước cốt lõi trong exec())
     if((ip = namei(path)) == 0) { ... return -1; } // 1. Tìm file thực thi "grep" trên đĩa
     if((pagetable = proc_pagetable(p)) == 0) goto bad; // 2. Tạo cuốn sổ User MỚI TINH
     ... // Nạp mã máy ELF của grep vào pagetable mới & cấp User Stack + Guard Page

     for(argc = 0; argv[argc]; argc++) {            // 3. Đếm argc (= 3) và đẩy chuỗi lên Stack mới
       sp -= strlen(argv[argc]) + 1;
       sp -= sp % 16;
       copyout(pagetable, sp, argv[argc], strlen(argv[argc]) + 1);
       ustack[argc] = sp;
     }
     ustack[argc] = 0;
     ... // Đẩy mảng con trỏ ustack lên Stack mới

     // 4. Chốt thay áo cho tiến trình PID 3:
     p->trapframe->a1 = sp;            // Đặt tham số thứ 2 (argv) cho main() của grep
     ...
     oldpagetable = p->pagetable;
     p->pagetable = pagetable;         // Thay cuốn sổ User mới (chứa grep)
     p->sz = sz;                       // Cập nhật kích thước bộ nhớ mới
     p->trapframe->epc = elf.entry;    // Trỏ kẹp sách sang hàm main() của grep!
     p->trapframe->sp = sp;            // Trỏ stack sang User Stack mới
     proc_freepagetable(oldpagetable, oldsz); // Xóa sổ cũ của trace.c

     return argc; // Trả về 3 -> syscall() ghi vào a0 làm tham số thứ 1 (argc) cho main()!
     ```
  4. **ĐIỂM MẤU CHỐT CỦA TOÀN BÀI:**  
     Nhìn thẳng vào đoạn code `kernel/exec.c` ở trên, bạn thấy tận mắt những thứ `exec()` **KHÔNG HỀ ĐỤNG TỚI** trên tờ hồ sơ `struct proc` của `PID 3`:
     - `p->pid` **vẫn là `3`** (không tạo người mới!).
     - `p->ofile[]` **vẫn giữ nguyên** 3 cửa `0` (`stdin`), `1` (`stdout`), `2` (`stderr`).
     - **`p->trace_mask` vẫn giữ nguyên là `32`!** (Vì `exec()` chỉ thay phần bộ nhớ User, không xóa hay reset tờ hồ sơ `struct proc`!).
  5. **Quầy lễ tân chốt sổ `exec` và nhảy thẳng vào `grep`:**
     - `syscall()` ghi kết quả `3` vào `p->trapframe->a0 = 3` (đây chính là tham số `argc = 3` truyền cho hàm `main(int argc, char *argv[])` của `grep`!).
     - Lễ tân kiểm tra `(32 >> 7) & 1`: số `32` chỉ bật bit `5`, bit `7` bằng `0` → **không in log cho `exec`**.
     - `usertrapret()` → `sret` trả về User Mode. Vì kẹp sách `epc` đã bị trỏ sang `main()` của `grep`, CPU **không quay về `trace.c` nữa** mà bắt đầu chạy ngay dòng đầu tiên của **`user/grep.c`**!

---

* **Bước 10 — `user/grep.c` chạy thật từng dòng và kích hoạt máy in trong `syscall()`:**

  Bây giờ `PID 3` đang mặc bộ áo `grep`, chạy hàm `main(3, ["grep", "hello", "README"])` trong `user/grep.c` (và đừng quên: trong hồ sơ Kernel, `p->trace_mask` của `PID 3` vẫn đang là **`32`** — tức bit `5` của `read` đang BẬT!):

  * **Bước 10a — `grep` mở file `README` (`user/grep.c:47, 54–62`):**
    ```c
    // File: user/grep.c (dòng 47, 54–62)
    pattern = argv[1];                       // pattern = "hello"
    ...
    for(i = 2; i < argc; i++){               // argv[2] = "README"
      if((fd = open(argv[i], O_RDONLY)) < 0){// Bấm ecall (a7 = 15, SYS_open) -> trả fd = 3
        printf("grep: cannot open %s\n", argv[i]);
        exit(1);
      }
      grep(pattern, fd);                     // Gọi hàm đọc và tìm kiếm trong file
      close(fd);                             // Đóng cửa fd = 3 (a7 = 21, SYS_close)
    }
    exit(0);                                 // Kết thúc tiến trình (a7 = 2, SYS_exit)
    ```
    - Khi chạy `open("README", O_RDONLY)`, Kernel cấp cửa trống nhỏ nhất là **`fd = 3`** (vì `0, 1, 2` đã mở sẵn). Lễ tân `syscall()` kiểm tra `(32 >> 15) & 1` = **`0`** (tắt) → **im lặng không in**, rồi trả `fd = 3` về cho `grep`.

  * **Bước 10b — `grep` vào vòng lặp `while` đọc từng khúc của file `README` (`user/grep.c:8, 17–34`):**  
    Xem nguyên văn vòng lặp trong `user/grep.c`:
    ```c
    // File: user/grep.c (dòng 8, 17–34)
    char buf[1024];                          // Giỏ chứa tối đa 1024 byte
    ...
    m = 0;
    while((n = read(fd, buf+m, sizeof(buf)-m-1)) > 0){ // Chừa 1 byte cuối cho '\0'
      m += n;
      buf[m] = '\0';
      p = buf;
      while((q = strchr(p, '\n')) != 0){     // Tách từng dòng kết thúc bằng '\n'
        *q = 0;
        if(match(pattern, p)){               // Nếu dòng có chữ "hello" -> in ra màn hình
          *q = '\n';
          write(1, p, q+1 - p);
        }
        p = q+1;                             // Sang đầu dòng tiếp theo
      }
      if(m > 0){
        m -= p - buf;                        // Số byte dư của dòng bị cắt ngang ở cuối buf
        memmove(buf, p, m);                  // Dời phần dư lên đầu buf cho lần đọc kế tiếp
      }
    }
    ```
    *(Giải thích nhanh: `sizeof(buf)` là `1024`, trừ `1` cho `'\0'`, trừ `m` byte dư từ lần đọc trước. Dưới đây minh họa theo ví dụ đề PDF `README` 2023 dài `2059` byte; trên repo `xv6-labs-2024` dài `2292` byte, phần dư lần 1 là `m = 52` nên in `1023, 971, 298, 0` — xem chi tiết thêm ở Chương 8!)*

    Hãy theo dõi **4 lần lặp** của vòng `while` này:

    1. **Lần lặp 1 (`m = 0`):**
       - `grep` gọi `read(3, buf + 0, 1023)` → đi qua `user/usys.S` → `syscall()` → `sys_read()` (`kernel/sysfile.c:68–80`) → in log ngay tại `kernel/syscall.c:168–171`:
         ```asm
         # File: user/usys.S — stub của read
         read:
          li a7, SYS_read          # Nạp mã 5 vào a7 (a0=3, a1=buf, a2=1023)
          ecall                    # Bấm chuông vào Kernel!
          ret
         ```
         ```c
         // File: kernel/sysfile.c (dòng 68–80 — hàm sys_read())
         uint64 sys_read(void) {
           struct file *f;
           int n; uint64 p;
           argaddr(1, &p);         // Lấy địa chỉ mảng buf của grep từ a1
           argint(2, &n);          // Lấy số byte cần đọc (= 1023) từ a2
           if(argfd(0, 0, &f) < 0) return -1; // Lấy file README từ fd = 3 (a0)
           return fileread(f, p, n);          // Đọc 1023 byte chép vào buf -> trả về 1023!
         }

         // Quay lại File: kernel/syscall.c (dòng 168–171)
         p->trapframe->a0 = syscalls[num]();  // Lưu kết quả 1023 vào p->trapframe->a0
         if((p->trace_mask >> num) & 1) {     // (32 >> 5) & 1 == 1 -> TRÚNG RỒI (BẬT)!
           printf("%d: syscall %s -> %d\n", p->pid, syscall_names[num], (int)p->trapframe->a0);
         }
         ```
       - Màn hình lập tức hiện ra:
         ```text
         3: syscall read -> 1023
         ```
       - Xong, `usertrapret()` → `sret` trả số `1023` về cho biến `n` của `grep`.
       - Trong thân vòng `while`, `grep` tách từng dòng có dấu xuống dòng `'\n'` để tìm chữ `"hello"` (không có dòng nào trùng nên không in kết quả tìm kiếm). Cuối khúc 1023 byte còn lẻ ra **57 byte** của một dòng chưa gặp `'\n'`; `grep` dùng `memmove` dời 57 byte đó lên đầu `buf` → sau lần 1, **`m = 57`**.

    2. **Lần lặp 2 (`m = 57`):**
       - `grep` gọi `read(3, buf + 57, 1024 - 57 - 1)` = `read(3, buf + 57, 966)`.
       - Lại đi đúng vòng tròn `ecall (a7 = 5)` → `sys_read()` đọc tiếp `966` byte → `syscall()` thấy bit `5` bật → in:
         ```text
         3: syscall read -> 966
         ```
       - Tổng cộng đến lúc này đã đọc được `1023 + 966 = 1989` byte của file `README`.

    3. **Lần lặp 3:**
       - `grep` gọi `read()` tiếp, nhưng file `README` (`2059` byte) chỉ còn đúng `2059 - 1989 = 70` byte cuối cùng!
       - `sys_read()` đọc nốt `70` byte trả về → `syscall()` thấy bit `5` bật → in:
         ```text
         3: syscall read -> 70
         ```

    4. **Lần lặp 4 (Chạm cuối file):**
       - `grep` chưa biết đã hết file nên vẫn gọi `read()` thêm 1 lần nữa.
       - `sys_read()` thấy đã chạm đáy file (EOF) nên trả về **`0`**.
       - `syscall()` vẫn thấy bit `5` bật → in:
         ```text
         3: syscall read -> 0
         ```
       - `grep` nhận `n = 0`, điều kiện `while(... > 0)` bị sai → **thoát vòng lặp `while`**!

  * **Bước 10c — `grep` đóng file và kết thúc (`user/grep.c:60–62`, `kernel/sysproc.c:9–16` & `kernel/proc.c:414–426`):**
    - Dòng `60`: gọi `close(3)` (`a7 = 21`, bit `21` trong `32` là `0` → không in) để đóng file `README`.
    - Dòng `62`: gọi `exit(0)` (`a7 = 2`) → vào `sys_exit()` (`kernel/sysproc.c:9–16`) gọi `exit(0)` → `PID 3` chuyển thành `ZOMBIE`, đánh thức **Shell (`PID 2`)** đang ngủ trong `wait(0)`:
      ```c
      // File: kernel/sysproc.c (dòng 9–16)
      uint64 sys_exit(void) {
        int n;
        argint(0, &n);
        exit(n);            // Đổi state = ZOMBIE, wakeup(p->parent), gọi sched() rời CPU!
        return 0;           // Không bao giờ chạy tới đây
      }

      // File: kernel/proc.c (dòng 414–426 — trong wait() của tiến trình Cha)
      if(pp->state == ZOMBIE){
        pid = pp->pid;
        ...
        freeproc(pp);       // Dọn sạch RAM & đặt lại pp->trace_mask = 0, pp->state = UNUSED
        release(&pp->lock);
        release(&wait_lock);
        return pid;         // Trả về cho Shell (PID 2) tiếp tục vòng lặp in "$ "!
      }
      ```

> **Tóm gọn Mục 5.2 trong 3 câu để không bao giờ quên:**
> - **Màn 1–2 (Bước 1–8):** `trace.c` gọi `trace(32)` → đi qua `ecall` vào Kernel → `sys_trace()` ghi số `32` vào hồ sơ `PID 3` → trả `0` về User.
> - **Màn 3a (Bước 9):** `trace.c` gọi `exec("grep", ...)` → đổi sang chạy `grep` nhưng hồ sơ `PID 3` vẫn giữ nguyên `trace_mask = 32`.
> - **Màn 3b (Bước 10):** `grep` mở `README` (`fd = 3`, không in vì bit 15 tắt) rồi lặp 4 lần gọi `read()` → mỗi lần `sys_read()` xong, `syscall()` thấy bit `5` bật nên in lần lượt `1023`, `966`, `70`, `0` rồi mới trả về cho `grep`!

---

<a id="chuong-6"></a>
## Chương 6: Soi từng dòng code phía User Space (4 file sửa + `user/trace.c`)

Trong file `.patch` nộp bài (`24120070_24120089_24120122.patch`), nhóm sửa tổng cộng **8 file** (4 file phía User/Build ở Chương này + 4 file phía Kernel ở Chương 7).

### File 1: `kernel/syscall.h` (dòng 23)
```c
// File: kernel/syscall.h (dòng 20–23)
#define SYS_mkdir  20
#define SYS_close  21
#define SYS_trace  22
```
> **Giảng viên giải thích:**
> - `#define` định nghĩa hằng số `SYS_trace` có giá trị là `22` (liền sau `SYS_close` là `21`).
> - Cả User (`user/usys.S`, do dòng `7` của `user/usys.pl` in ra `#include "kernel/syscall.h"`) lẫn Kernel (`kernel/syscall.c:7`) đều `#include` đúng file này:
>   ```c
>   // File: user/usys.pl (dòng 7) & kernel/syscall.c (dòng 7)
>   #include "kernel/syscall.h"
>   ```
>   Nhờ dùng chung 1 file header, User và Kernel không bao giờ bị lệch mã số `22`!

---

### File 2: `user/user.h` (dòng 25)
```c
// File: user/user.h (dòng 20–26 — danh sách khai báo system call cho User)
int dup(int);
int getpid(void);
char* sbrk(int);
int sleep(int);
int uptime(void);
int trace(int);   // [MỚI THÊM]
```
> **Giảng viên giải thích:**
> - Đây là file header khai báo tất cả các hàm và system call mà chương trình User được phép gọi.
> - Dòng `int trace(int);` báo cho trình biên dịch biết: *"Có hàm tên `trace`, nhận vào 1 số `int` (chính là `mask`) và trả về 1 số `int` (`0` nếu thành công, `-1` nếu thất bại)."*
> - **Nếu thiếu dòng này?** Khi biên dịch `user/trace.c`, GCC lập tức báo lỗi biên dịch vì không biết `trace` là hàm nào.

---

### File 3: `user/usys.pl` (dòng 39)
```perl
# File: user/usys.pl (dòng 7–16 và dòng 39)
print "#include \"kernel/syscall.h\"\n";

sub entry {
    my $name = shift;
    print ".global $name\n";
    print "${name}:\n";
    print " li a7, SYS_${name}\n";
    print " ecall\n";
    print " ret\n";
}
...
entry("trace");   # [MỚI THÊM]
```
> **Giảng viên giải thích:**
> - File `.pl` là kịch bản viết bằng ngôn ngữ Perl. Khi bạn chạy `make`, `Makefile` (dòng `159–160`) tự chạy:
>   ```makefile
>   # File: Makefile (dòng 159–160)
>   $U/usys.S : $U/usys.pl
>   	perl $U/usys.pl > $U/usys.S
>   ```
> - Thêm dòng `entry("trace");` sẽ sinh ra đúng 5 dòng Assembly sau trong `user/usys.S`:
>   ```asm
>   .global trace
>   trace:
>    li a7, SYS_trace
>    ecall
>    ret
>   ```
> - **Từng dòng làm gì?**
>   1. `.global trace`: Công khai tên hàm `trace` ra toàn cục để bộ liên kết (Linker) nối lệnh gọi `trace(...)` từ `trace.c` nhảy vào đây.
>   2. `trace:`: Vị trí bắt đầu hàm. *(Lúc nhảy vào đây, trình biên dịch đã tự động bỏ `mask` vào thanh ghi `a0` rồi!)*
>   3. `li a7, SYS_trace`: Nạp số `22` vào thanh ghi `a7`.
>   4. `ecall`: Bấm chuông chuyển từ User Mode sang Kernel Mode!
>   5. `ret`: Sau khi Kernel làm xong và trả về dòng ngay sau `ecall`, `ret` quay về hàm `main()` của `trace.c` với kết quả nằm trong `a0`.

---

### File 4: `user/trace.c` (Toàn bộ 29 dòng — File CÓ SẴN từ nhánh `origin/syscall`)

> **LƯU Ý SỐNG CÒN KHI VẤN ĐÁP:**
> 1. File `user/trace.c` **không xuất hiện trong file `.patch`** vì nhánh `origin/syscall` của MIT `xv6-labs-2024` đã có sẵn file này. Nhóm giữ nguyên nó và chỉ thêm `$U/_trace\` vào `Makefile` để build.
> 2. Trong báo cáo PDF nhóm ghi ngắn gọn `exec(argv[2], &argv[2])`, còn code thật bên dưới chép sang mảng `nargv` rồi gọi `exec(nargv[0], nargv)`. Cả 2 cách **chạy giống hệt nhau**, nhưng khi thầy mở file này bạn nhớ giải thích đúng theo biến `nargv` nhé!

```c
 1: #include "kernel/param.h"   // Lấy hằng số MAXARG = 32 (tối đa 32 tham số dòng lệnh)
 2: #include "kernel/types.h"   // Lấy các kiểu dữ liệu như uint, uchar
 3: #include "kernel/stat.h"    // Khai báo struct stat (chuẩn include của user/user.h)
 4: #include "user/user.h"      // Lấy khai báo trace(), atoi(), fprintf(), exec(), printf(), exit()
 5:
 6: int
 7: main(int argc, char *argv[])
 8: {
 9:   int i;
10:   char *nargv[MAXARG];
11:
12:   if(argc < 3 || (argv[1][0] < '0' || argv[1][0] > '9')){
13:     fprintf(2, "Usage: %s mask command\n", argv[0]);
14:     exit(1);
15:   }
16:
17:   if (trace(atoi(argv[1])) < 0) {
18:     fprintf(2, "%s: trace failed\n", argv[0]);
19:     exit(1);
20:   }
21:
22:   for(i = 2; i < argc && i < MAXARG; i++){
23:     nargv[i-2] = argv[i];
24:   }
25:   nargv[argc-2] = 0;
26:   exec(nargv[0], nargv);
27:   printf("trace: exec failed\n");
28:   exit(0);
29: }
```
> **Giảng viên chạy tay ví dụ `$ trace 32 grep hello README` qua từng dòng code:**
> - Đầu vào: `argc = 5`, `argv = ["trace", "32", "grep", "hello", "README"]`.
> - **Dòng 12–15:** Kiểm tra cú pháp: phải có ít nhất 3 từ (`argc >= 3`) và ký tự đầu của `argv[1]` phải là số `'0'..'9'` (chặn người dùng nhập chữ cái hoặc số âm). Nếu sai → in hướng dẫn ra kênh lỗi `fd = 2` (`stderr`) rồi `exit(1)`.
> - **Dòng 17–20:** `atoi("32")` (hàm thư viện ở `user/ulib.c:99`) đổi chuỗi `"32"` thành số nguyên `32`, rồi gọi system call `trace(32)`. Nếu Kernel trả về `< 0` thì báo lỗi và thoát.
> - **Dòng 22–25:** Cắt bỏ 2 từ đầu (`"trace"` và `"32"`), chép các từ còn lại vào mảng mới `nargv`:
>   - `nargv[0] = "grep"`, `nargv[1] = "hello"`, `nargv[2] = "README"`, `nargv[3] = 0` (`NULL` báo hết mảng).
> - **Dòng 26–28:** Gọi `exec("grep", nargv)` để thay bộ quần áo thành chương trình `grep`. Nếu `exec` **thành công**, code của `trace.c` bị thay hoàn toàn nên **dòng 27 và 28 không bao giờ chạy**! Chỉ khi gõ sai tên lệnh không tồn tại thì `exec` mới trả về `-1` và in `"trace: exec failed"`.

---

### File 5: `Makefile` (dòng 197)
```makefile
# File: Makefile (dòng 180–197 và dòng 277–278)
UPROGS=\
	$U/_cat\
	...
	$U/_zombie\
	$U/_trace\

fs.img: mkfs/mkfs README $(UEXTRA) $(UPROGS)
	mkfs/mkfs fs.img README $(UEXTRA) $(UPROGS)
```
> **Giảng viên giải thích:**
> - `$U` là viết tắt của thư mục `user`.
> - Thêm `$U/_trace\` vào `UPROGS` để khi gõ `make qemu`, `make` tự biên dịch `user/trace.c` thành file thực thi `user/_trace` rồi dòng `278` gọi `mkfs/mkfs` đóng gói nó vào ổ đĩa ảo `fs.img` dưới tên lệnh `trace` (tự bỏ dấu `_`).
> - **Nếu quên dòng này?** Trong `xv6`, gõ `trace 32 ...` sẽ báo `exec trace failed` vì ổ đĩa không có lệnh `trace`.

---

<a id="chuong-7"></a>
## Chương 7: Soi từng dòng code phía Kernel Space (4 file sửa còn lại)

### File 6: `kernel/proc.h` (dòng 107)
```c
struct proc {
  struct spinlock lock;
  ...
  // these are private to the process, so p->lock need not be held.
  uint64 kstack;               // Ngăn xếp Kernel riêng của tiến trình
  uint64 sz;                   // Kích thước bộ nhớ User (byte)
  pagetable_t pagetable;       // Bản đồ bộ nhớ User
  struct trapframe *trapframe; // Tủ cất 31 thanh ghi User khi vào Kernel
  struct context context;      // Cất 14 thanh ghi khi chuyển luồng Kernel
  struct file *ofile[NOFILE];  // Mảng 16 file đang mở (fd 0..15)
  struct inode *cwd;           // Thư mục làm việc hiện tại
  char name[16];               // Tên tiến trình (để debug)
  int trace_mask;              // [MỚI THÊM] Bảng 32 công tắc theo dõi syscall
};
```
> **Giảng viên giải thích:**
> - **Tại sao đặt `trace_mask` trong `struct proc` mà không dùng biến toàn cục?** Vì đề bài yêu cầu chỉ theo dõi tiến trình gọi `trace` và con cháu nó, không làm ảnh hưởng các tiến trình khác. Đặt trong `struct proc` giúp mỗi tiến trình có một bảng công tắc độc lập.
> - **Tại sao đặt dưới dòng comment `these are private to the process`?** Vì chỉ chính tiến trình đó khi đang chạy mới tự đọc/ghi `trace_mask` của nó, không tiến trình nào khác đụng vào nên không cần tốn công khóa `p->lock`.

---

### File 7: `kernel/proc.c` (Sửa 3 chỗ: `allocproc`, `freeproc`, `fork`)

```c
// Chỗ 1: Trong allocproc() (File: kernel/proc.c, dòng 110–152) — Cấp tờ hồ sơ mới
static struct proc*
allocproc(void)
{
  struct proc *p;
  for(p = proc; p < &proc[NPROC]; p++) {       // Quét 64 ô tìm ô UNUSED
    acquire(&p->lock);
    if(p->state == UNUSED) goto found;
    else release(&p->lock);
  }
  return 0;

found:
  p->pid = allocpid();
  p->state = USED;
  if((p->trapframe = (struct trapframe *)kalloc()) == 0){ ... } // Cấp 4KB cho tủ trapframe
  p->pagetable = proc_pagetable(p);                             // Tạo sổ User Page Table
  memset(&p->context, 0, sizeof(p->context));
  p->context.ra = (uint64)forkret;             // Hẹn lần chạy đầu nhảy vào forkret()
  p->context.sp = p->kstack + PGSIZE;

  p->trace_mask = 0;   // [MỚI THÊM] Mặc định tiến trình mới sinh ra KHÔNG bị trace

  return p;            // Lưu ý: trả về khi p->lock VẪN ĐANG ĐƯỢC GIỮ!
}
```

```c
// Chỗ 2: Trong freeproc() (File: kernel/proc.c, dòng 158–175) — Thu hồi hồ sơ tiến trình chết
static void
freeproc(struct proc *p)
{
  if(p->trapframe)
    kfree((void*)p->trapframe);                // Trả trang RAM tủ trapframe
  p->trapframe = 0;
  if(p->pagetable)
    proc_freepagetable(p->pagetable, p->sz);   // Trả toàn bộ RAM User của tiến trình
  p->pagetable = 0;
  p->sz = 0;
  p->pid = 0;
  p->parent = 0;
  p->name[0] = 0;
  p->chan = 0;
  p->killed = 0;
  p->xstate = 0;
  p->trace_mask = 0;   // [MỚI THÊM] Xóa sạch dấu vết cũ trước khi trả ô về UNUSED
  p->state = UNUSED;
}
```

```c
// Chỗ 3: Trong fork() (File: kernel/proc.c, dòng 283–332) — Cha 'p' nhân bản ra Con 'np'
int
fork(void)
{
  int i, pid;
  struct proc *np;
  struct proc *p = myproc();

  if((np = allocproc()) == 0) return -1;       // Tạo hồ sơ con (lúc này np->trace_mask == 0)
  if(uvmcopy(p->pagetable, np->pagetable, p->sz) < 0){ ... return -1; } // Copy RAM User
  np->sz = p->sz;

  *(np->trapframe) = *(p->trapframe);          // Copy sạch 31 thanh ghi User của cha
  np->trapframe->a0 = 0;                       // Riêng a0 của con = 0 (để con nhận fork()==0)

  np->trace_mask = p->trace_mask;              // [MỚI THÊM] Con kế thừa y hệt công tắc của Cha!

  for(i = 0; i < NOFILE; i++)                  // Copy các cửa file đang mở (fd 0, 1, 2...)
    if(p->ofile[i]) np->ofile[i] = filedup(p->ofile[i]);
  np->cwd = idup(p->cwd);
  safestrcpy(np->name, p->name, sizeof(p->name));

  pid = np->pid;
  release(&np->lock);                          // Nhả khóa con (từ allocproc)
  acquire(&wait_lock); np->parent = p; release(&wait_lock);
  acquire(&np->lock);  np->state = RUNNABLE; release(&np->lock); // Cho scheduler chạy con!
  return pid;                                  // Trả PID của con cho Cha!
}
```

> **Giảng viên giải thích 3 câu hỏi hay gặp ở file này:**
> 1. **Tại sao sửa cả `allocproc()` lẫn `freeproc()`?** `allocproc()` đảm bảo tiến trình mới luôn sạch (`0`); `freeproc()` dọn sạch trước khi trả slot vào kho `UNUSED` (lập trình phòng thủ giống `p->pid = 0`, `p->killed = 0`, `p->xstate = 0`).
> 2. **Tại sao bắt buộc phải có dòng `np->trace_mask = p->trace_mask;` trong `fork()`?** Vì `fork()` gọi `allocproc()` để tạo `np`, mà `allocproc()` vừa đặt `np->trace_mask = 0`. Nếu không chép từ Cha (`p`) sang Con (`np`), các tiến trình con sẽ không được trace và bài test `trace 2 usertests forkforkfork` sẽ **FAIL**!
> 3. **Tại sao không cần sửa `exec()`?** Như Chương 1 đã giải thích, `exec()` chỉ thay quần áo (bộ nhớ User), không tạo `struct proc` mới nên `p->trace_mask` giữ nguyên tự nhiên!

---

### File 8: `kernel/sysproc.c` (dòng 95–102)
```c
// File: kernel/sysproc.c (dòng 95–102)
uint64
sys_trace(void)
{
  int mask;
  argint(0, &mask);
  myproc()->trace_mask = mask;
  return 0;
}
```
> **Giảng viên giảng từng dòng (trích luôn code của `argint()` và `myproc()` để bạn khỏi mở file khác!):**
> - **Tại sao đặt ở `kernel/sysproc.c`?** Vì trong `xv6`, `sysproc.c` chứa các syscall liên quan đến tiến trình (`fork`, `exit`, `kill`, `getpid`...), còn `sysfile.c` chứa các syscall liên quan đến file (`open`, `read`, `write`...). `trace` sửa `struct proc` nên đặt ở `sysproc.c`.
> - **`uint64 sys_trace(void)`:** Mọi hàm trong bảng `syscalls[]` đều phải có chung chữ ký nhận `(void)` và trả về `uint64`.
> - **`argint(0, &mask);`** — Hàm này nằm ở `kernel/syscall.c:33-60`, bên trong nó làm đúng như sau:
>   ```c
>   // File: kernel/syscall.c (dòng 33–60)
>   static uint64
>   argraw(int n)
>   {
>     struct proc *p = myproc();
>     switch (n) {
>     case 0: return p->trapframe->a0;   // n = 0 -> trả về đúng thanh ghi a0 (= 32)!
>     case 1: return p->trapframe->a1;
>     ...
>     case 5: return p->trapframe->a5;
>     }
>     panic("argraw");
>     return -1;
>   }
>
>   void
>   argint(int n, int *ip)
>   {
>     *ip = argraw(n);                   // Gán giá trị đọc được vào biến *ip (tức mask)
>   }
>   ```
> - **`myproc()->trace_mask = mask;`** — Hàm `myproc()` nằm ở `kernel/proc.c:64-90`, bên trong nó làm đúng như sau:
>   ```c
>   // File: kernel/proc.c (dòng 64–90)
>   int cpuid() { return r_tp(); }       // Đọc thanh ghi tp lấy số thứ tự lõi CPU
>   struct cpu* mycpu(void) { return &cpus[cpuid()]; }
>   struct proc* myproc(void) {
>     push_off();                        // Tắt ngắt tạm để tránh bị chuyển sang CPU khác
>     struct cpu *c = mycpu();
>     struct proc *p = c->proc;          // Lấy con trỏ tiến trình đang chạy trên lõi này
>     pop_off();                         // Bật lại ngắt như cũ
>     return p;
>   }
>   ```
> - **`return 0;`**: Trả về `0` báo thành công (hàm `syscall()` sẽ ghi số `0` này vào `p->trapframe->a0`).

---

### File 9: `kernel/syscall.c` (dòng 104, 130, 133–156, 169–171)
```c
// 1. Khai báo hàm sys_trace nằm ở file khác (kernel/sysproc.c)
extern uint64 sys_trace(void);

// 2. Bảng con trỏ hàm điều phối: số hiệu -> hàm xử lý
static uint64 (*syscalls[])(void) = {
  ...
  [SYS_close]   sys_close,
  [SYS_trace]   sys_trace,   // Ô số 22 trỏ tới hàm sys_trace
};

// 3. Bảng tra cứu tên chuỗi để in log
static char *syscall_names[] = {
  [SYS_fork]    "fork",
  [SYS_exit]    "exit",
  ...
  [SYS_close]   "close",
  [SYS_trace]   "trace",     // Ô số 22 là chuỗi "trace"
};

// 4. Hàm trung tâm xử lý MỌI system call
void
syscall(void)
{
  int num;
  struct proc *p = myproc();

  num = p->trapframe->a7;
  if(num > 0 && num < NELEM(syscalls) && syscalls[num]) {
    // Gọi hàm xử lý syscall và lưu giá trị trả về vào a0
    p->trapframe->a0 = syscalls[num]();

    // [MỚI THÊM] Kiểm tra công tắc số 'num' có bật không -> in log!
    if((p->trace_mask >> num) & 1) {
      printf("%d: syscall %s -> %d\n", p->pid, syscall_names[num], (int)p->trapframe->a0);
    }
  } else {
    printf("%d %s: unknown sys call %d\n", p->pid, p->name, num);
    p->trapframe->a0 = -1;
  }
}
```
> **Giảng viên giải thích 5 điểm "ăn điểm tuyệt đối" ở file này (giải thích cả cú pháp C khó nhìn):**
> 1. **`extern` và `static` là gì?**
>    - **`extern uint64 sys_trace(void);`**: Hãy tưởng tượng bạn đang viết bài văn ở tờ giấy `syscall.c`, bạn muốn nhắc tới một hàm tên `sys_trace` nhưng hàm đó lại được viết ở tờ giấy khác (`sysproc.c`). Ghi chữ `extern` ở đầu giống như ghi chú cho trình biên dịch: *"Hàm này có tồn tại thật nhưng nằm ở file khác, đừng báo lỗi nhé, lát nữa bước ghép file (Linker) sẽ tự nối lại!"*.
>    - **`static`** trước `syscalls[]` và `syscall_names[]`: Ngược lại với `extern`, chữ `static` khóa 2 mảng này chỉ dùng **riêng tư trong nội bộ file `syscall.c`**, không cho file khác đụng vào tránh trùng tên.
> 2. **Đọc hiểu dòng kỳ quái `static uint64 (*syscalls[])(void)` và `[SYS_trace] sys_trace`:**
>    - Nhiều bạn thấy dấu `*`, `()`, `[]` rối mắt — thật ra nó siêu đơn giản! Bình thường bạn có mảng số nguyên `int a[]`, còn ở đây `syscalls[]` là **một mảng chứa địa chỉ các hàm (mảng con trỏ hàm)**, trong đó mỗi hàm đều nhận `(void)` và trả về `uint64`. Nhờ vậy, khi muốn gọi hàm số `22`, ta chỉ cần viết gọn lỏn `syscalls[22]()` là máy tự nhảy vào chạy `sys_trace()`!
>    - Cú pháp **`[SYS_trace] sys_trace`** (gọi là *Designated Initializer* của chuẩn C99) nghĩa là: *"Bỏ hàm `sys_trace` vào đúng ô số `22` của mảng!"*. Viết chỉ đích danh số ô như vậy sẽ không bao giờ bị lệch vị trí dù sau này có thêm/xóa dòng nào!
> 3. **Dòng `if(num > 0 && num < NELEM(syscalls) && syscalls[num])` dùng để làm gì?**
>    - Macro `NELEM` định nghĩa tại `kernel/defs.h:189`:
>      ```c
>      // File: kernel/defs.h (dòng 189)
>      #define NELEM(x) (sizeof(x)/sizeof((x)[0]))
>      ```
>      Đây là công thức đếm số ô của mảng — ở đây mảng `syscalls` có chỉ số `0..22` nên tổng cộng `23` ô (`NELEM == 23`).
>    - Dòng `if` này giống **bác bảo vệ kiểm tra vé**: nếu một chương trình lỗi hoặc kẻ gian cố tình nhét số bậy (`0`, `-1`, `999`) vào `a7` rồi bấm `ecall`, bác bảo vệ chặn lại ngay, nhảy xuống nhánh `else` in `unknown sys call` và trả về `-1`, tuyệt đối không đọc vượt ra ngoài mảng gây sập Kernel!
> 4. **Tại sao `if((p->trace_mask >> num) & 1)` phải đặt SAU `p->trapframe->a0 = syscalls[num]()`?**
>    - Phải chạy xong `syscalls[num]()` mới có **giá trị trả về** nằm trong `p->trapframe->a0` để in! (Nếu đặt lên trước, `a0` lúc đó đang là đối số đầu vào chứ chưa phải kết quả!).
>    - Hơn nữa, riêng với `trace(2147483647)`, phải chạy xong `sys_trace()` thì `p->trace_mask` mới được cập nhật từ `0` thành `2147483647`, nhờ đó nó mới tự in được dòng `3: syscall trace -> 0`!
> 5. **Tại sao bắt buộc phải ép kiểu `(int)p->trapframe->a0` trong `printf`?**
>    - Kiểu của `p->trapframe->a0` là `uint64` (số 64-bit **KHÔNG dấu**, chỉ hiểu số dương từ `0` trở lên), còn `%d` trong `printf` yêu cầu kiểu `int` (số 32-bit **CÓ dấu**, có cả số âm).
>    - Nếu **không ép kiểu**: Thứ nhất, trình biên dịch GCC bật cờ kiểm tra gắt `-Wall -Werror` sẽ **báo lỗi biên dịch ngay** không cho chạy! Thứ hai, khi một syscall bị lỗi và trả về `-1` (như `fork()` lúc đầy 64 tiến trình), trong máy tính số `-1` ở dạng nhị phân 64-bit là toàn bộ 64 số `1` (`0xFFFFFFFFFFFFFFFF`). Nếu hiểu theo không dấu nó biến thành con số khổng lồ `18446744073709551615`! Ép sang `(int)` sẽ cắt lấy 32 bit thấp và hiểu theo số có dấu (số bù 2) → in ra đúng **`-1`**!

---

<a id="chuong-8"></a>
## Chương 8: Giải mã từng dòng output thực tế (4 câu bẫy cực hay!)

Chạy lệnh `$ trace 2147483647 grep hello README` (theo dõi tất cả 22 syscall), màn hình in ra chính xác 8 dòng:
```text
3: syscall trace -> 0
3: syscall exec -> 3
3: syscall open -> 3
3: syscall read -> 1023
3: syscall read -> 966
3: syscall read -> 70
3: syscall read -> 0
3: syscall close -> 0
```

Cùng giải mã từng con số một để thầy hỏi dòng nào bạn cũng trả lời trơn tru:

1. **`3:` (PID 3):** Như Chương 1 đã học: `PID 1 = init`, `PID 2 = sh`, `PID 3` là tiến trình con do `sh` `fork()` ra để chạy `trace` rồi `exec` sang `grep`.
2. **`syscall trace -> 0`:** Do `2147483647` bật cả bit `22` (`SYS_trace`), và dòng `printf` nằm sau `sys_trace()` nên bản thân lệnh `trace` tự in chính nó trả về `0`.
3. **BẪY #1 — Tại sao `syscall exec -> 3` (sao lại trả về `3` chứ không phải `0`)?**
   - Xem trực tiếp `kernel/exec.c` (dòng `115`, `131`):
     ```c
     // File: kernel/exec.c (dòng 115 và 131)
     p->trapframe->a1 = sp;  // Tham số thứ 2 (argv) của main(argc, argv)
     ...
     return argc;            // Trả về 3 -> syscall() ghi vào p->trapframe->a0 (argc)!
     ```
   - Khi `exec()` thành công, nó nhảy thẳng vào hàm `main(int argc, char *argv[])` của `grep`. Theo quy ước RISC-V, `main` nhận `argc` ở thanh ghi `a0` và `argv` ở `a1`. Kernel gán `a1 = sp` (mảng `argv`), rồi cho `exec()` `return argc` để `syscall()` tự ghi `argc` vào `a0`!
   - Ta truyền 3 từ `["grep", "hello", "README"]` → `argc = 3` → **`syscall exec -> 3`**!
4. **BẪY #2 — Tại sao `syscall open -> 3`?**
   - Cửa `0` (`stdin`), `1` (`stdout`), `2` (`stderr`) đã bị `init` mở sẵn cho `console`. Khi `open()` chạy, Kernel gọi `fdalloc()` duyệt mảng `p->ofile[]` từ `0` lên và chọn ô trống đầu tiên — chính là **`3`**:
     ```c
     // File: kernel/sysfile.c (dòng 39–52)
     static int
     fdalloc(struct file *f)
     {
       int fd;
       struct proc *p = myproc();
       for(fd = 0; fd < NOFILE; fd++){
         if(p->ofile[fd] == 0){   // 0, 1, 2 đã có chủ -> gặp ô 3 trống đầu tiên!
           p->ofile[fd] = f;
           return fd;             // Trả về fd = 3!
         }
       }
       return -1;
     }
     ```
5. **BẪY #3 — Tại sao `read` ra `1023`, rồi giảm dần, cuối cùng `0` (sao không phải `1024`)?**
   - Xem trực tiếp `user/grep.c` (dòng `8`, `17–34`):
     ```c
     // File: user/grep.c (dòng 8, 17–34)
     char buf[1024];
     ...
     m = 0;
     while((n = read(fd, buf+m, sizeof(buf)-m-1)) > 0){
       m += n;
       buf[m] = '\0';
       p = buf;
       while((q = strchr(p, '\n')) != 0){ ... p = q+1; }
       if(m > 0){
         m -= p - buf;         // Tính số byte dư bị cắt ngang giữa dòng!
         memmove(buf, p, m);   // Dời m byte dư đó lên đầu mảng buf
       }
     }
     ```
   - `grep` có giỏ `1024` byte nhưng luôn **chừa 1 byte cuối** cho ký tự `'\0'`, đồng thời sau mỗi lần đọc, phần đuôi bị cắt ngang giữa dòng (chưa gặp `'\n'`) dài `m` byte sẽ được đẩy về đầu giỏ. Nên lần đọc kế tiếp chỉ đọc tối đa `1024 - m - 1` byte!
   - **Lưu ý thực tế cực chuẩn giữa đề PDF 2023 và repo 2024:**
     - **Trên ví dụ trong đề PDF (bản `README` năm 2023 dài `2059` byte):** Lần 1 đọc `1023` (cắt ngang dư `m = 57` byte) → Lần 2 đọc `1024 - 57 - 1 = 966` → Lần 3 đọc nốt `70` byte cuối → Lần 4 gặp EOF trả `0`.
     - **Trên file `README` thật trong repo `xv6-labs-2024` của bạn (dài `2292` byte):** Lần 1 đọc `1023` (cắt ngang đúng chuỗi `"Shivam Handa, ... jaichenhengj"` dài `m = 52` byte) → Lần 2 đọc `1024 - 52 - 1 = 971` (dư `m = 62` byte) → Lần 3 đọc nốt `298` byte cuối → Lần 4 gặp EOF trả `0`! *(Đó là lý do bài chấm tự động `grade-lab-syscall` dùng `\d+` thay vì khóa cứng con số!)*
6. **`syscall close -> 0`:** `user/grep.c:60` gọi `close(fd)` đóng cửa `fd = 3`, vào `sys_close()` trong `kernel/sysfile.c:97–108` giải phóng ô `ofile[3]` và trả về `0`:
   ```c
   // File: kernel/sysfile.c (dòng 97–108)
   uint64 sys_close(void) {
     int fd; struct file *f;
     if(argfd(0, &fd, &f) < 0) return -1;
     myproc()->ofile[fd] = 0;  // Trả lại cửa fd = 3 thành trống
     fileclose(f);
     return 0;                 // Thành công trả về 0!
   }
   ```
7. **BẪY #4 — Bit `SYS_exit` (số 2) đang BẬT trong `2147483647`, tại sao KHÔNG CÓ dòng `3: syscall exit -> 0`?**
   - Xem trực tiếp code thật của `sys_exit()` và `exit()`:
     ```c
     // File: kernel/sysproc.c (dòng 9–16)
     uint64
     sys_exit(void)
     {
       int n;
       argint(0, &n);
       exit(n);
       return 0;  // not reached (KHÔNG BAO GIỜ CHẠY TỚI ĐÂY!)
     }

     // File: kernel/proc.c (dòng 384–391)
     p->xstate = status;
     p->state = ZOMBIE;
     release(&wait_lock);
     // Jump into the scheduler, never to return.
     sched();               // Rời khỏi CPU vĩnh viễn!
     panic("zombie exit");
     ```
   - Hàm `exit(n)` chuyển tiến trình thành `ZOMBIE` rồi gọi `sched()` rời CPU vĩnh viễn — **KHÔNG BAO GIỜ `return` quay về hàm `syscall()`**! Vì vậy dòng `if((p->trace_mask >> num) & 1) printf(...)` nằm sau `syscalls[num]()` không bao giờ chạy tới được với `exit`!

---

# PHẦN C — MỞ NẮP CA-PÔ HỆ ĐIỀU HÀNH (ĐÀO SÂU ĐỂ LẤY ĐIỂM 9–10)

> Đến hết Phần B, bạn đã nắm chắc 8 điểm vấn đáp và hiểu 100% từng dòng code nhóm mình viết. Phần C này mở nắp ca-pô giải thích **những cơ chế tinh túy nhất của Hệ điều hành** nằm phía sau để dù giảng viên hỏi xoáy sâu tới tận phần cứng hay đa lõi CPU, bạn vẫn trả lời đỉnh cao!

<a id="chuong-9"></a>
## Chương 9: Bộ nhớ ảo, `TRAMPOLINE`, `TRAPFRAME` & Chuyến đi khứ hồi qua `trampoline.S` / `trap.c`

> **Đừng sợ chương này!** Nghe tên toàn chữ tiếng Anh khó nhớ (`Sv39`, `TRAMPOLINE`, `TRAPFRAME`, `satp`, `sfence.vma`, `sscratch`...), nhưng thật ra tất cả chỉ xoay quanh **đúng 1 câu chuyện rất đời thường**: *Khi khách hàng (User) bấm chuông `ecall`, làm sao CPU đổi từ "thế giới User" sang "thế giới Kernel" một cách an toàn mà không làm mất dữ liệu của khách và không bị crash?*
>
> Ta sẽ bóc tách từng khái niệm **từng cái một**, mỗi cái chỉ 1–2 phút đọc là hiểu ngay!

---

### 9.1. Bộ nhớ ảo (Virtual Memory) & Page Table: Ẩn dụ "Số phòng giả và Cuốn sổ tra phòng"

**Vấn đề ban đầu:**  
Giả sử `sh` và `grep` đang chạy cùng lúc. Cả hai chương trình đều nói: *"Cho tôi lưu biến `x` vào ô nhớ số `0x1000`!"*. Nếu cả hai cùng ghi thẳng vào ô RAM thật số `0x1000`, `grep` sẽ ghi đè nát dữ liệu của `sh`!

**Giải pháp thông minh của Hệ điều hành:**
1. **Địa chỉ ảo (VA) vs Địa chỉ vật lý (PA):**  
   Chương trình không bao giờ được nhìn thấy địa chỉ RAM thật. Nó chỉ làm việc với **địa chỉ ảo (số phòng giả)**, ví dụ `0x1000`.
2. **Page Table (Cuốn sổ dịch địa chỉ):**  
   Kernel phát cho **mỗi tiến trình một cuốn sổ dịch địa chỉ riêng** (`p->pagetable`). Mỗi khi CPU đọc/ghi địa chỉ ảo `0x1000`, phần cứng CPU tự lật cuốn sổ ra dịch sang **địa chỉ RAM thật (PA)**:
   - Sổ của `sh` ghi: `0x1000 → ô RAM thật A`.
   - Sổ của `grep` ghi: `0x1000 → ô RAM thật B`.
   - Thế là `sh` và `grep` cứ tưởng mình độc chiếm cả RAM, hoàn toàn **không bao giờ đụng nhau**!
   - Bản thân Kernel cũng có **1 cuốn sổ riêng** tên là `kernel_pagetable` (dịch sang vùng code của Kernel, ổ đĩa, màn hình).
3. **Thanh ghi `satp` — "Bàn tay cầm cuốn sổ":**  
   Tại một thời điểm, CPU chỉ cầm được **1 cuốn sổ duy nhất**. Thanh ghi **`satp`** chính là nơi ghi xem CPU đang cầm cuốn sổ nào:
   - Lúc chạy User (`grep`) → `satp` cầm sổ của `grep` (`p->pagetable`).
   - Lúc vào Kernel (`syscall`) → CPU phải **đổi `satp` sang cầm sổ của Kernel** (`kernel_pagetable`).
   ```c
   // File: kernel/riscv.h (dòng 225–227) — cách tạo giá trị nạp vào thanh ghi satp
   #define SATP_SV39 (8L << 60)                                    // Chọn chế độ Sv39 (3 tầng)
   #define MAKE_SATP(pagetable) (SATP_SV39 | (((uint64)pagetable) >> 12))
   ```

**Thêm 3 mảnh kiến thức nhỏ về cuốn sổ này (nhớ đúng ý chính, kèm code thật):**
- **Trang nhớ (Page) & Cây 3 tầng Sv39:** Nếu dịch lẻ từng byte thì cuốn sổ sẽ dày hàng tỷ dòng! Nên CPU gom mỗi **4096 byte (4KB = `PGSIZE`)** thành **1 Trang (Page)** rồi dịch theo trang. Kiến trúc RISC-V trong `xv6` dùng chế độ **Sv39**: chia cuốn sổ thành **mục lục 3 cấp** giống mục lục sách (*Tập `L2` → Chương `L1` → Trang `L0`*), dùng tới trang nào mới tạo mục tới đó nên rất tiết kiệm RAM. Xem hàm `walk()` duyệt 3 tầng này trong `kernel/vm.c`:
  ```c
  // File: kernel/vm.c (dòng 96–118 — walk(): tra mục lục 3 tầng L2 -> L1 -> L0)
  pte_t *
  walk(pagetable_t pagetable, uint64 va, int alloc)
  {
    if(va >= MAXVA) panic("walk");
    for(int level = 2; level > 0; level--) {           // Đi từ tầng 2 -> tầng 1
      pte_t *pte = &pagetable[PX(level, va)];          // Lấy 9 bit chỉ mục ở tầng này
      if(*pte & PTE_V) {
        pagetable = (pagetable_t)PTE2PA(*pte);         // Nhảy xuống bảng tầng dưới
      } else {
        if(!alloc || (pagetable = (pde_t*)kalloc()) == 0) return 0;
        memset(pagetable, 0, PGSIZE);
        *pte = PA2PTE(pagetable) | PTE_V;
      }
    }
    return &pagetable[PX(0, va)];                      // Trả về con trỏ tới mục PTE tầng 0!
  }
  ```
- **Mục PTE & 5 lá cờ quyền hạn (`kernel/riscv.h:354, 360–364`):** Mỗi dòng kết quả trong sổ gọi là **1 PTE** (*Page Table Entry*), ghi 2 thứ: **(1) Vị trí trang RAM thật**, và **(2) 5 biển báo quyền hạn** trước cửa phòng:
  ```c
  // File: kernel/riscv.h (dòng 354, 360–364)
  #define PGSIZE 4096      // 1 trang nhớ = 4096 byte (4KB)
  #define PTE_V (1L << 0)  // Valid: trang này có tồn tại không?
  #define PTE_R (1L << 1)  // Read:  cho phép đọc
  #define PTE_W (1L << 2)  // Write: cho phép ghi
  #define PTE_X (1L << 3)  // Exec:  cho phép chạy mã máy
  #define PTE_U (1L << 4)  // User:  biển "Khách hàng (User Mode) được vào!"
  ```
  - Nếu `PTE_U = 1` thì User Mode vào được; nếu **`PTE_U = 0`** thì **CẤM User Mode**, chỉ nhân viên (Kernel / S-Mode) mới được vào — User cố thò tay vào là bị CPU bắn lỗi giết ngay!
- **TLB & lệnh `sfence.vma zero, zero` ("Xé tờ giấy nháp cũ"):**  
  Lần nào cũng lật sổ 3 cấp thì chậm, nên trong bụng CPU có **1 tờ giấy nháp nhớ nhanh** gọi là **TLB** (ghi sẵn mấy địa chỉ vừa tra gần nhất).  
  **Nguy hiểm:** Khi CPU vừa đổi sang cầm cuốn sổ khác (`csrw satp`), **tờ giấy nháp TLB vẫn còn ghi kết quả của cuốn sổ CŨ!** Vì vậy, mỗi khi đổi `satp`, Kernel bắt buộc chạy lệnh **`sfence.vma zero, zero`** để **xé bỏ tờ giấy nháp TLB cũ**, ép CPU tra lại đúng trên cuốn sổ mới:
  ```c
  // File: kernel/riscv.h (dòng 342–347) — hàm C bọc lệnh xóa TLB
  static inline void
  sfence_vma()
  {
    // zero, zero nghĩa là xóa sạch toàn bộ các mục trong TLB
    asm volatile("sfence.vma zero, zero");
  }
  ```

---

### 9.2. Tại sao phải đẻ ra 2 cái tên lạ hoắc: `TRAPFRAME` và `TRAMPOLINE`?

Hãy tưởng tượng khoảnh khắc chương trình `trace` vừa bấm nút **`ecall`**. Lúc này hệ thống rơi vào một **tình huống cực kỳ oái oăm**:
- Phần cứng CPU chỉ mới **nâng quyền từ User Mode → Kernel Mode (S-Mode)**, chứ **KHÔNG tự cất 31 thanh ghi của User** và **KHÔNG tự đổi cuốn sổ `satp` sang sổ Kernel**!
- Nghĩa là ngay giây đầu tiên bước vào Kernel, CPU vẫn đang cầm **cuốn sổ của User** và 31 thanh ghi vẫn đầy dữ liệu quý giá của User (`a0 = 32`, `a7 = 22`, `sp` của User...).

Từ tình huống oái oăm đó, bắt buộc sinh ra **2 vấn đề** — và mỗi vấn đề sinh ra đúng **1 trang nhớ đặc biệt**:

1. **Vấn đề 1 → Sinh ra `TRAPFRAME` ("Tủ giữ đồ của khách"):**  
   Muốn chạy code C của Kernel (`usertrap`, `syscall`), Kernel sẽ phải dùng các thanh ghi `a0, t0, sp...` → sẽ **xóa nát hết 31 thanh ghi của User**!  
   → **Giải pháp:** Cấp cho mỗi tiến trình 1 trang nhớ gọi là **`TRAPFRAME`**, giống như **tủ giữ đồ ở cửa ngân hàng** — việc đầu tiên khi vào Kernel là cất sạch 31 thanh ghi của User vào tủ này, lát xong việc mở tủ trả lại nguyên vẹn! Nhìn cấu trúc tủ `struct trapframe` trong `kernel/proc.h` (chú ý các con số offset `0, 8, 16, 24, 32, 112, 168` — chúng khớp từng byte với `kernel/trampoline.S` ở mục 9.4!):
   ```c
   // File: kernel/proc.h (dòng 43–80 — cấu trúc 288 byte của tủ giữ đồ trapframe)
   struct trapframe {
     /*   0 */ uint64 kernel_satp;   // Cuốn sổ Kernel Page Table
     /*   8 */ uint64 kernel_sp;     // Đỉnh Kernel Stack của tiến trình
     /*  16 */ uint64 kernel_trap;   // Địa chỉ hàm usertrap()
     /*  24 */ uint64 epc;           // Kẹp sách lưu địa chỉ lệnh User
     /*  32 */ uint64 kernel_hartid; // Số thứ tự lõi CPU (tp)
     /*  40 */ uint64 ra;            // Từ offset 40..280: 31 thanh ghi của User
     /*  48 */ uint64 sp;
     ...
     /* 112 */ uint64 a0;            // <-- Đối số 0 (mask=32) & kết quả trả về!
     /* 120 */ uint64 a1; ... /* 160 */ uint64 a6;
     /* 168 */ uint64 a7;            // <-- Số hiệu System Call (SYS_trace=22)!
     /* 176 */ uint64 s2; ... /* 280 */ uint64 t6;
   };
   ```
2. **Vấn đề 2 → Sinh ra `TRAMPOLINE` ("Cây cầu chung tọa độ"):**  
   Để vào nhà Kernel, CPU phải chạy lệnh đổi sổ `csrw satp` (từ sổ User → sổ Kernel). Hãy tưởng tượng CPU đang đứng ở địa chỉ `X` trên sổ User để chạy lệnh `csrw satp`. Ngay mili-giây sau khi đổi sang sổ Kernel, con trỏ lệnh `PC` sẽ bước tiếp sang lệnh `X + 4`. **Nếu trên sổ Kernel, địa chỉ `X + 4` lại trống trơn hoặc là code khác → CPU hụt chân rơi xuống vực (crash ngay)!**  
   → **Giải pháp:** Đặt đoạn code chuyển đổi (`kernel/trampoline.S`) lên một trang nhớ tên là **`TRAMPOLINE`**, và gắn nó ở **CÙNG MỘT ĐỊA CHỈ ẢO CAO NHẤT (`MAXVA - 4096`)** trên **CẢ HAI cuốn sổ** (sổ User lẫn sổ Kernel)! Nhìn hình 2 cuốn sổ đặt cạnh nhau là hiểu ngay:

```text
      CUỐN SỔ CỦA USER (p->pagetable)                  CUỐN SỔ CỦA KERNEL (kernel_pagetable)
+-----------------------------------------+      +-----------------------------------------+  <-- Đỉnh MAXVA
| TRAMPOLINE (cây cầu - R, X, KHÔNG PTE_U)| <==> | TRAMPOLINE (CÙNG ĐỊA CHỈ ẢO - R, X)     |  <-- MAXVA - 4096
+-----------------------------------------+      +-----------------------------------------+
| TRAPFRAME (tủ đồ - R, W, KHÔNG PTE_U)   |      | KSTACK (ngăn xếp Kernel cho 64 tiến trình)|
+-----------------------------------------+      +-----------------------------------------+
|        ... vùng trống ...               |      | Toàn bộ RAM vật lý 0x80000000..PHYSTOP  |
+-----------------------------------------+      | (code Kernel, struct proc, trapframe...)|
| Heap + Stack + Guard Page (PTE_U = 0)   |      +-----------------------------------------+
| Code (Text) + Dữ liệu (Data) của User   |      | Phần cứng: UART0 (màn hình), Disk, PLIC |
+-----------------------------------------+      +-----------------------------------------+  <-- 0x0
```

> **Câu hỏi cực hay thầy rất thích hỏi:** *"Ủa, cả `TRAMPOLINE` lẫn `TRAPFRAME` nằm trong cuốn sổ User mà sao lại KHÔNG bật cờ `PTE_U`? Thế thì làm sao dùng được?"*  
> Xem trực tiếp code tạo cuốn sổ User trong `kernel/proc.c` (`proc_pagetable`) và `kernel/memlayout.h`:
> ```c
> // File: kernel/memlayout.h (dòng 44 và 59)
> #define TRAMPOLINE (MAXVA - PGSIZE)      // Đỉnh cao nhất
> #define TRAPFRAME  (TRAMPOLINE - PGSIZE) // Ngay dưới TRAMPOLINE
>
> // File: kernel/proc.c (dòng 193–206, trong proc_pagetable — gắn lên CUỐN SỔ USER)
> // Chỉ gắn PTE_R | PTE_X (KHÔNG có PTE_U!)
> mappages(pagetable, TRAMPOLINE, PGSIZE, (uint64)trampoline, PTE_R | PTE_X);
> // Chỉ gắn PTE_R | PTE_W (KHÔNG có PTE_U!)
> mappages(pagetable, TRAPFRAME, PGSIZE, (uint64)(p->trapframe), PTE_R | PTE_W);
>
> // File: kernel/vm.c (dòng 54, trong kvmmake — gắn lên CUỐN SỔ KERNEL ở CÙNG địa chỉ TRAMPOLINE!)
> kvmmap(kpgtbl, TRAMPOLINE, (uint64)trampoline, PGSIZE, PTE_R | PTE_X);
>
> // File: kernel/exec.c (dòng 83–86) & kernel/vm.c (dòng 373–381 — tạo Guard Page chặn tràn Stack!)
> uvmalloc(pagetable, sz, sz + (USERSTACK+1)*PGSIZE, PTE_W); // Cấp 1 trang Guard + 1 trang Stack
> uvmclear(pagetable, sz - (USERSTACK+1)*PGSIZE);            // Xóa PTE_U của trang Guard!
> // Bên trong uvmclear():
> pte = walk(pagetable, va, 0);
> *pte &= ~PTE_U;                                            // User chạm vào là bắn Page Fault!
> ```
> **Trả lời siêu dễ hiểu:**
> - Khi chương trình đang chạy bình thường ở **User Mode**, vì `PTE_U = 0` nên User **bị khóa cửa**, tuyệt đối không thể tự mở tủ `TRAPFRAME` sửa gian lận hay nhảy bậy vào `TRAMPOLINE`.
> - Còn ngay khi User bấm **`ecall`**, phần cứng CPU đã **nâng quyền lên S-Mode (Kernel Mode) TRƯỚC** rồi mới chạy dòng đầu tiên của `TRAMPOLINE`! Ở S-Mode, CPU có quyền nhân viên nên mở được cả `TRAMPOLINE` lẫn `TRAPFRAME` dù lúc đó vẫn đang cầm cuốn sổ của User!

---

### 9.3. Làm quen 5 thanh ghi điều khiển (CSR) trước khi đi qua cầu

Ngoài 32 thanh ghi thông thường (`a0..a7`, `sp`, `ra`...), CPU RISC-V có 5 "bảng điều khiển riêng của nhân viên" (gọi là **CSR**) dùng riêng cho việc ra/vào Kernel. Chỉ cần liếc qua 5 dòng này là đọc mục 9.4 nhẹ như lông hồng:

| Tên CSR | Ví von dễ nhớ | Vai trò chính xác |
| :--- | :--- | :--- |
| **`stvec`** | **Bảng chỉ đường khi có chuông** | Ghi địa chỉ hàm CPU phải nhảy tới khi có trap (đang ở User thì trỏ tới **`uservec`**; đang ở Kernel thì trỏ tới **`kernelvec`**) |
| **`sepc`** | **Cái kẹp sách** | Phần cứng tự lưu địa chỉ dòng lệnh `ecall` vào đây; khi chạy `sret`, CPU nhảy về đúng địa chỉ ghi trong này |
| **`scause`** | **Tờ giấy ghi lý do bấm chuông** | Phần cứng tự ghi nguyên nhân trap vào đây: số **`8`** nghĩa là *"User vừa bấm `ecall` gọi System Call"* |
| **`sstatus`** | **Bảng 2 bóng đèn trạng thái** | Đèn **`SPP`**: nhớ mode trước đó (`0` = User, `1` = Kernel). Đèn **`SIE` / `SPIE`**: bật/tắt ngắt phần cứng |
| **`sscratch`** | **Cái khay trống để đồ tạm** | 1 ô nhớ trống cho `uservec` đặt tạm thanh ghi `a0` trong lúc đi tìm chìa khóa mở tủ `TRAPFRAME` |

*(Trong `kernel/trap.c`, mỗi khi bạn thấy hàm `r_sepc()`, `r_scause()`, `w_stvec(...)`... thì chúng đều là các hàm đọc/ghi CSR 1 dòng định nghĩa sẵn trong `kernel/riscv.h`!)*
```c
// File: kernel/riscv.h (dòng 51–261, trích các hàm hay gặp trong kernel/trap.c)
static inline uint64 r_sstatus() { uint64 x; asm volatile("csrr %0, sstatus" : "=r" (x)); return x; }
static inline void   w_sstatus(uint64 x) { asm volatile("csrw sstatus, %0" : : "r" (x)); }
static inline uint64 r_sepc()    { uint64 x; asm volatile("csrr %0, sepc" : "=r" (x)); return x; }
static inline void   w_sepc(uint64 x)    { asm volatile("csrw sepc, %0" : : "r" (x)); }
static inline uint64 r_scause()  { uint64 x; asm volatile("csrr %0, scause" : "=r" (x)); return x; }
static inline void   w_stvec(uint64 x)   { asm volatile("csrw stvec, %0" : : "r" (x)); }
```

---

### 9.4. Chuyến đi khứ hồi quay chậm: `ecall` → `uservec` → `usertrap` → `syscall` → `usertrapret` → `userret` → `sret`

```mermaid
flowchart TD
    T1["1. User chạy lệnh ecall<br>Phần cứng tự nâng S-Mode, ghi sepc, scause=8<br>Nhảy tới stvec (uservec trên cầu TRAMPOLINE)"]
    T2["2. uservec (kernel/trampoline.S)<br>Cất tạm a0 vào sscratch → cất 31 thanh ghi vào tủ TRAPFRAME<br>Nạp kernel_sp, kernel_hartid → đổi satp sang sổ Kernel + sfence.vma<br>Nhảy vào hàm C usertrap()"]
    T3["3. usertrap() (kernel/trap.c)<br>Đổi stvec = kernelvec → lưu sepc vào epc<br>Thấy scause == 8 → tăng epc += 4 → bật ngắt intr_on()<br>Gọi quầy lễ tân syscall()"]
    T4["4. syscall() (kernel/syscall.c)<br>Chạy sys_trace() / sys_read(), ghi kết quả vào trapframe.a0<br>Kiểm tra trace_mask → in log nếu công tắc bật"]
    T5["5. usertrapret() (kernel/trap.c)<br>Tắt ngắt intr_off() → đổi stvec = uservec<br>Cài SPP=0, SPIE=1, sepc=epc → nhảy tới userret"]
    T6["6. userret (kernel/trampoline.S)<br>Đổi satp về sổ User + sfence.vma<br>Mở tủ TRAPFRAME trả lại 31 thanh ghi (với a0 = kết quả mới)<br>Chạy sret → hạ về User Mode!"]

    T1 --> T2 --> T3 --> T4 --> T5 --> T6
```

Bây giờ ta đọc quay chậm **từng chặng một** để hiểu **TẠI SAO** tác giả `xv6` phải viết từng dòng như vậy:

#### Chặng 1 — Phần cứng CPU phản ứng ngay khi `ecall` nổ (4 việc tự động)
1. Cắm kẹp sách: lưu địa chỉ lệnh `ecall` vào **`sepc`**.
2. Gạt đèn **`sstatus`**: ghi `SPP = 0` (nhớ rằng khách đi từ User vào) và tắt ngắt (`SIE = 0`).
3. Ghi lý do: **`scause = 8`** (System Call từ User Mode).
4. Nâng quyền lên **S-Mode** và nhảy tới địa chỉ trong `stvec` → chính là nhãn **`uservec`** trong `kernel/trampoline.S:22`!

#### Chặng 2 — Trên cầu `TRAMPOLINE`: `uservec` (`kernel/trampoline.S:22–98`) cất đồ & đổi sổ
Xem trực tiếp code thật của `uservec` trong `kernel/trampoline.S`:
```asm
# File: kernel/trampoline.S (dòng 22–98, rút gọn phần lặp 30 thanh ghi)
uservec:
        csrw sscratch, a0        # 1. Đặt tạm a0 (= mask 32) lên khay phụ sscratch!
        li a0, TRAPFRAME         # 2. Mượn a0 làm tay cầm trỏ vào tủ TRAPFRAME

        sd ra, 40(a0)            # 3. Cất lần lượt 30 thanh ghi của User vào tủ
        sd sp, 48(a0)
        ...                      #    (gp, tp, t0..t2, s0..s1, a1..a7, s2..s11, t3..t6)
        sd a7, 168(a0)           #    (a7 = 22 được cất ở offset 168!)
        ...
        csrr t0, sscratch        # 4. Lấy lại a0 gốc (= 32) từ khay phụ sscratch
        sd t0, 112(a0)           #    và cất nốt vào ngăn p->trapframe->a0 (offset 112)!

        ld sp, 8(a0)             # 5. Đổi sang Kernel Stack (kernel_sp)
        ld tp, 32(a0)            # 6. Khôi phục ID lõi CPU (kernel_hartid) vào tp
        ld t0, 16(a0)            # 7. Nạp địa chỉ hàm C usertrap() vào t0
        ld t1, 0(a0)             # 8. Nạp cuốn sổ Kernel (kernel_satp) vào t1

        sfence.vma zero, zero    # 9. Chờ mọi lệnh lưu 31 thanh ghi xong hẳn trên sổ User
        csrw satp, t1            # 10. ĐỔI TAY SANG CẦM CUỐN SỔ CỦA KERNEL!
        sfence.vma zero, zero    # 11. Xé tờ giấy nháp TLB cũ để khỏi dịch nhầm địa chỉ!
        jr t0                    # 12. Nhảy thẳng vào hàm C usertrap()!
```
- **Tại sao phải mượn khay phụ `sscratch`?** Vì muốn mở tủ `TRAPFRAME` thì phải nạp địa chỉ tủ vào `a0`, mà `a0` lại đang cầm tham số `mask = 32` của User — đặt tạm lên `sscratch` để khỏi bị ghi đè mất!
- **Nhờ đang đứng trên cây cầu `TRAMPOLINE`** (có cùng địa chỉ ảo trên cả 2 cuốn sổ), nên ngay sau dòng `csrw satp, t1`, dòng `sfence.vma` và `jr t0` chạy êm ru không bị crash!

#### Chặng 3 — Trong nhà Kernel: `usertrap()` (`kernel/trap.c:37–84`)
Xem trực tiếp code thật của `usertrap()` trong `kernel/trap.c`:
```c
// File: kernel/trap.c (dòng 37–84)
void
usertrap(void)
{
  int which_dev = 0;

  if((r_sstatus() & SSTATUS_SPP) != 0)      // 1. Kiểm tra đèn SPP == 0 (đúng từ User vào)
    panic("usertrap: not from user mode");

  w_stvec((uint64)kernelvec);               // 2. Đang ở Kernel -> đổi chuông sang kernelvec!

  struct proc *p = myproc();
  p->trapframe->epc = r_sepc();             // 3. Cất kẹp sách sepc vào tủ

  if(r_scause() == 8){                      // 4. Đúng mã 8 -> System Call!
    if(killed(p))
      exit(-1);

    p->trapframe->epc += 4;                 // 5. Dịch kẹp sách +4 byte qua khỏi lệnh ecall!
    intr_on();                              // 6. Đọc xong sepc/scause rồi -> bật lại ngắt!
    syscall();                              // 7. Gọi quầy lễ tân syscall() (Đồ án 0!)
  } else if((which_dev = devintr()) != 0){
    // Ngắt thiết bị (đồng hồ, bàn phím, ổ đĩa)
  } else {
    ...
    setkilled(p);
  }

  if(killed(p))
    exit(-1);
  if(which_dev == 2)
    yield();                                // Hết lượt đồng hồ -> nhường CPU

  usertrapret();                            // 8. Xong việc -> đưa khách về User!
}
```
- **Nhớ kỹ dòng 5 (`epc += 4`):** Nếu quên cộng 4, lúc `sret` quay về CPU sẽ chạy lại đúng lệnh `ecall` → lặp vô tận!
- **Nhớ kỹ dòng 2 (`w_stvec(kernelvec)`) và dòng 6 (`intr_on()`):** Xem luôn code của `intr_on()`, `intr_off()` và `kerneltrap()` để thấy chúng hoạt động cực đơn giản:
  ```c
  // File: kernel/riscv.h (dòng 288–299 — bật/tắt bóng đèn SSTATUS_SIE)
  static inline void intr_on()  { w_sstatus(r_sstatus() |  SSTATUS_SIE); } // Bật ngắt
  static inline void intr_off() { w_sstatus(r_sstatus() & ~SSTATUS_SIE); } // Tắt ngắt

  // File: kernel/trap.c (dòng 135–146 — hàm đón trap khi ĐANG ở trong Kernel!)
  void kerneltrap() {
    uint64 sepc = r_sepc();
    uint64 sstatus = r_sstatus();
    if((sstatus & SSTATUS_SPP) == 0)
      panic("kerneltrap: not from supervisor mode"); // Bắt buộc phải đến từ S-Mode!
    if(intr_get() != 0)
      panic("kerneltrap: interrupts enabled");
    ... // Xử lý ngắt thiết bị (đồng hồ/UART/đĩa) rồi khôi phục sepc & sstatus
  }
  ```

#### Chặng 4 — Đưa khách về User: `usertrapret()` (`kernel/trap.c:90–130`) → `userret` (`trampoline.S:101–151`) → `sret`
Xem trực tiếp code thật của cả hai hàm chiều về:
```c
// File: kernel/trap.c (dòng 90–130)
void
usertrapret(void)
{
  struct proc *p = myproc();

  intr_off();                               // 1. Tắt ngắt vì sắp đổi stvec về uservec!

  uint64 trampoline_uservec = TRAMPOLINE + (uservec - trampoline);
  w_stvec(trampoline_uservec);              // 2. Cài lại chuông đón khách cho lần ecall sau

  // 3. Ghi sẵn 4 thông tin của Kernel vào tủ TRAPFRAME cho lần vào sau:
  p->trapframe->kernel_satp = r_satp();
  p->trapframe->kernel_sp = p->kstack + PGSIZE;
  p->trapframe->kernel_trap = (uint64)usertrap;
  p->trapframe->kernel_hartid = r_tp();     // Cập nhật ID lõi CPU mới nhất!

  // 4. Chỉnh 2 bóng đèn của sstatus: SPP = 0 (về User), SPIE = 1 (bật ngắt ở User)
  unsigned long x = r_sstatus();
  x &= ~SSTATUS_SPP;
  x |= SSTATUS_SPIE;
  w_sstatus(x);

  w_sepc(p->trapframe->epc);                // 5. Cắm lại kẹp sách vào lệnh kế tiếp (ret hoặc main)

  uint64 satp = MAKE_SATP(p->pagetable);    // 6. Gọi userret(satp) trên cầu TRAMPOLINE!
  uint64 trampoline_userret = TRAMPOLINE + (userret - trampoline);
  ((void (*)(uint64))trampoline_userret)(satp);
}
```
```asm
# File: kernel/trampoline.S (dòng 101–151, rút gọn phần lặp 30 thanh ghi)
userret:
        sfence.vma zero, zero    # 1. Chờ thao tác trên sổ Kernel xong hẳn
        csrw satp, a0            # 2. Đổi tay cầm lại CUỐN SỔ CỦA USER!
        sfence.vma zero, zero    # 3. Xé tờ giấy nháp TLB cũ

        li a0, TRAPFRAME         # 4. Mở tủ TRAPFRAME
        ld ra, 40(a0)            # 5. Trả lại 30 thanh ghi cũ cho User
        ...
        ld a0, 112(a0)           # 6. Cuối cùng trả lại a0 (đã chứa KẾT QUẢ MỚI của syscall!)
        sret                     # 7. Hạ S-Mode -> U-Mode, bật ngắt, nhảy PC = sepc!
```

> **Tóm tắt toàn bộ Chương 9 trong 5 câu ngắn gọn để nhớ suốt đời:**
> 1. **Page Table** là cuốn sổ dịch địa chỉ ảo → thật riêng của mỗi tiến trình; **`satp`** là bàn tay chọn cuốn sổ; **`sfence.vma`** là lệnh xé tờ giấy nháp TLB cũ khi đổi sổ.
> 2. **`TRAPFRAME`** là tủ giữ 31 thanh ghi của User khi vào Kernel; **`TRAMPOLINE`** là cây cầu nằm ở cùng 1 địa chỉ ảo trên cả 2 cuốn sổ để CPU đổi `satp` không bị hụt chân.
> 3. Cả 2 trang đều đặt **`PTE_U = 0`** để khóa User Mode, nhưng khi bấm `ecall` CPU đã lên S-Mode nên vẫn mở được hợp pháp.
> 4. Vào Kernel: `ecall` → `uservec` (mượn `sscratch` cất `a0`, cất 31 thanh ghi vào tủ, đổi `satp`) → `usertrap` (`stvec = kernelvec`, `scause == 8`, **`epc += 4`**, `intr_on()`, gọi `syscall()`).
> 5. Về User: `usertrapret` (`intr_off()`, `stvec = uservec`, `SPP = 0`, `SPIE = 1`, `sepc = epc`) → `userret` (đổi `satp` về User, trả 31 thanh ghi với `a0` là kết quả mới, chạy **`sret`**).

---

<a id="chuong-10"></a>
## Chương 10: Từ lúc bật máy tới Shell, `swtch.S`, Bí mật `forkret()`, `copyin`/`copyout`, Spinlock & Build

> **Cách đọc chương này:** Chương 10 gom **6 mảnh ghép còn lại** của Hệ điều hành `xv6` để bạn nhìn thấy trọn vẹn bức tranh cả môn học. Đừng vội đọc lướt — mỗi mục dưới đây là một **câu chuyện nhỏ độc lập** dài 1 phút, đọc xong mục nào chắc nịch mục đó!

---

### 10.1. Chuyện gì xảy ra từ giây đầu tiên bấm nút nguồn (`0x80000000`) cho tới lúc thấy dấu nhắc `$ `?

Khi bạn gõ `make qemu`, máy tính ảo vừa bật điện lên còn **trống trơn**: chưa có bộ nhớ ảo, chưa có tiến trình, thậm chí chưa có Stack để chạy hàm C! `xv6` khởi động qua đúng **4 chặng nối tiếp nhau**:

```mermaid
flowchart TD
    B1["Chặng 1: kernel/entry.S (địa chỉ 0x80000000 - Machine Mode)<br>Mỗi lõi CPU tự lấy 1 ngăn xếp tạm 4KB từ stack0 để chạy được code C<br>Nhảy vào hàm start()"]
    B2["Chặng 2: kernel/start.c (Machine Mode → Supervisor Mode)<br>Ủy quyền mọi lỗi và ngắt (gồm cả ecall!) xuống S-Mode<br>Cất số thứ tự lõi CPU (hartid) vào thanh ghi tp<br>Chạy lệnh mret để hạ xuống S-Mode và nhảy vào main()"]
    B3["Chặng 3: kernel/main.c (Supervisor Mode)<br>Khởi tạo kho RAM (kinit), Sổ địa chỉ Kernel (kvminit), Bảng 64 tiến trình (procinit)<br>Tạo tiến trình User đầu tiên (userinit → PID 1)<br>Vào vòng lặp chia ca vô tận scheduler()"]
    B4["Chặng 4: PID 1 (init) → PID 2 (sh) → PID 3 (trace)<br>init mở console thành cửa 0, 1, 2 rồi fork() ra sh (PID 2)<br>sh chờ bạn gõ lệnh, rồi fork() ra PID 3 chạy trace"]

    B1 --> B2 --> B3 --> B4
```

> **Giảng viên giải thích 3 điều dễ gây lú nhất trong sơ đồ trên (kèm trích code thật!):**
> 1. **Machine Mode (M-Mode) là gì?** Ngoài Khách hàng (User Mode) và Nhân viên (Supervisor Mode = Kernel), chip RISC-V còn có chế độ **Giám đốc cao nhất (M-Mode)**. Lúc máy vừa bật điện, CPU luôn bắt đầu ở M-Mode (`entry.S` và `start.c`), làm vài thủ tục bàn giao quyền lực trong vài mili-giây rồi chạy lệnh `mret` hạ xuống S-Mode cho Kernel làm việc luôn.
> 2. **Tại sao dòng `w_medeleg(0xffff);` ở `kernel/start.c:31` lại sống còn với Đồ án 0?**  
>    Mặc định khi bật máy, mọi lỗi và lệnh `ecall` đều bay thẳng lên phòng Giám đốc (M-Mode). Lệnh `w_medeleg(0xffff)` nghĩa là Giám đốc ký giấy **ủy quyền toàn bộ ngoại lệ (bao gồm `ecall` từ User!) xuống cho Nhân viên (S-Mode)** xử lý. Nếu không có dòng này, bấm `ecall` sẽ không bao giờ nhảy vào `uservec` của `xv6`!
> 3. **Tại sao phải chép `hartid` vào thanh ghi `tp` (`kernel/start.c:44-45`)?**  
>    Máy tính có nhiều lõi CPU (lõi `0`, lõi `1`, lõi `2`...). Chỉ ở M-Mode phần cứng mới cho đọc số thứ tự lõi (`mhartid`); xuống S-Mode thì bị cấm đọc! Nên trước khi rời M-Mode, `start.c` khéo léo ghi số thứ tự lõi vào thanh ghi đa dụng `tp`. Nhờ đó về sau ở S-Mode, hàm `cpuid()` (`kernel/proc.c:65`) chỉ cần liếc thanh ghi `tp` là biết ngay mình đang chạy trên lõi CPU số mấy!
>
> ```asm
> # File: kernel/entry.S (dòng 7–19 — Chặng 1: chạy tại 0x80000000 ở Machine Mode)
> _entry:
>         la sp, stack0        # Lấy mảng stack0 (khai báo trong start.c: char stack0[4096*NCPU])
>         li a0, 1024*4
>         csrr a1, mhartid     # Đọc số thứ tự lõi CPU (0, 1, 2...)
>         addi a1, a1, 1
>         mul a0, a0, a1
>         add sp, sp, a0       # sp = stack0 + (hartid + 1) * 4096 -> đã có stack chạy C!
>         call start           # Nhảy sang hàm start() trong kernel/start.c
> ```
> ```c
> // File: kernel/start.c (dòng 18–48 — Chặng 2: bàn giao từ M-Mode xuống S-Mode)
> unsigned long x = r_mstatus();
> x &= ~MSTATUS_MPP_MASK;
> x |= MSTATUS_MPP_S;        // Hẹn mret hạ xuống Supervisor Mode (S-Mode)
> w_mstatus(x);
> w_mepc((uint64)main);      // Hẹn mret nhảy thẳng vào hàm main() trong kernel/main.c
> ...
> w_medeleg(0xffff);         // Ủy quyền mọi Exception (gồm ecall!) xuống S-Mode!
> w_mideleg(0xffff);         // Ủy quyền mọi Interrupt (timer, ổ đĩa...) xuống S-Mode
> ...
> int id = r_mhartid();      // Đọc số thứ tự lõi CPU (chỉ đọc được ở M-Mode!)
> w_tp(id);                  // Cất vào thanh ghi tp để cpuid() đọc sau này
> asm volatile("mret");      // Chuyển M-Mode -> S-Mode và nhảy vào main()!
>
> // File: kernel/main.c (dòng 19–44 — Chặng 3: khởi tạo toàn bộ phân hệ Kernel)
> kinit();                   // Khởi tạo kho RAM vật lý (cắt thành từng trang 4KB)
> kvminit();                 // Dựng cuốn sổ địa chỉ Kernel (kernel_pagetable)
> kvminithart();             // Bật bộ nhớ ảo Sv39
> procinit();                // Khởi tạo bảng 64 hồ sơ tiến trình proc[NPROC]
> trapinit();                // Khởi tạo hệ thống xử lý trap
> ...
> userinit();                // Tạo tiến trình User đầu tiên (PID 1 -> /init)!
> ...
> scheduler();               // Vào vòng lặp chia ca vô tận!
>
> // File: kernel/proc.c (dòng 236–258 — bên trong userinit(): đẻ ra PID 1 đầu tiên!)
> void userinit(void) {
>   struct proc *p = allocproc();          // Lấy hồ sơ trống đầu tiên -> allocpid() trả PID = 1!
>   initproc = p;
>   uvmfirst(p->pagetable, initcode, sizeof(initcode)); // Chép mã máy gọi exec("/init") vào 0x0
>   p->sz = PGSIZE;
>   p->trapframe->epc = 0;                 // Kẹp sách ở đầu chương trình (0x0)
>   p->trapframe->sp = PGSIZE;             // User Stack ở đỉnh trang đầu tiên
>   safestrcpy(p->name, "initcode", sizeof(p->name));
>   p->cwd = namei("/");                   // Thư mục hiện tại là gốc "/"
>   p->state = RUNNABLE;                   // Sẵn sàng để scheduler() chọn chạy!
>   release(&p->lock);
> }
> ```

---

### 10.2. Bộ lập lịch `scheduler()`, 6 trạng thái tiến trình & Tại sao có cả `trapframe` lẫn `context` (`swtch.S`)?

**Đặt vấn đề dễ hiểu:**  
Máy tính của bạn chỉ có vài lõi CPU (ví dụ 1–3 lõi), nhưng lại chạy tới hàng chục tiến trình cùng lúc (`init`, `sh`, `trace`, `usertests`...). Làm sao 1 lõi CPU chạy được nhiều tiến trình cùng lúc?

**Câu trả lời:** Kernel có một **ông trọng tài chia ca** tên là **`scheduler()`** (`kernel/proc.c:451`). Cứ mỗi khoảng 0.1 giây (khi đồng hồ gõ 1 tiếng ngắt timer), hoặc khi 1 tiến trình đang phải ngồi chờ đọc ổ đĩa / chờ con chết (`wait`), tiến trình đó tạm nhường CPU lại cho ông trọng tài `scheduler()`, để ông chọn một tiến trình khác đang rảnh (`RUNNABLE`) lên chạy tiếp! Vì CPU đổi ca siêu nhanh (chục lần mỗi giây), mắt người nhìn vào tưởng tất cả đang chạy song song!

Nhìn vào **6 trạng thái sống** của một tờ hồ sơ `struct proc`:

```mermaid
flowchart LR
    UNUSED["UNUSED<br>(Hồ sơ trống)"] -->|"allocproc()"| USED["USED<br>(Đang khởi tạo)"]
    USED -->|"fork() xong"| RUNNABLE["RUNNABLE<br>(Xếp hàng chờ CPU)"]
    RUNNABLE -->|"scheduler() gọi lên chạy"| RUNNING["RUNNING<br>(Đang chạy trên CPU)"]
    RUNNING -->|"Hết ca làm (yield)"| RUNNABLE
    RUNNING -->|"Ngủ chờ ổ đĩa / wait (sleep)"| SLEEPING["SLEEPING<br>(Đang ngủ)"]
    SLEEPING -->|"Có dữ liệu đánh thức (wakeup)"| RUNNABLE
    RUNNING -->|"Gọi exit()"| ZOMBIE["ZOMBIE<br>(Đã chết, chờ cha gom)"]
    ZOMBIE -->|"Cha gọi wait() → freeproc()"| UNUSED
```

Xem luôn code thật của 4 mũi tên chuyển trạng thái (`yield`, `sched`, `sleep`, `wakeup`) trong `kernel/proc.c`:
```c
// File: kernel/proc.c (dòng 497–525 — yield() và sched(): nhường CPU về cho scheduler)
void sched(void) {
  int intena = mycpu()->intena;
  swtch(&p->context, &mycpu()->context); // Đổi từ tiến trình p -> quay về scheduler()!
  mycpu()->intena = intena;
}
void yield(void) {                       // Chạy khi hết lượt đồng hồ (timer interrupt)
  struct proc *p = myproc();
  acquire(&p->lock);
  p->state = RUNNABLE;                   // Đổi RUNNING -> RUNNABLE
  sched();                               // Trả CPU lại cho scheduler()
  release(&p->lock);
}

// File: kernel/proc.c (dòng 565–598 — sleep() và wakeup(): đi ngủ và đánh thức)
// Bên trong sleep(void *chan, struct spinlock *lk):
acquire(&p->lock); release(lk);
p->chan = chan;
p->state = SLEEPING;                     // Đổi RUNNING -> SLEEPING
sched();                                 // Trả CPU cho scheduler()
p->chan = 0;
release(&p->lock); acquire(lk);

// Bên trong wakeup(void *chan):
for(p = proc; p < &proc[NPROC]; p++) {
  if(p != myproc()){
    acquire(&p->lock);
    if(p->state == SLEEPING && p->chan == chan)
      p->state = RUNNABLE;               // Đánh thức: đổi SLEEPING -> RUNNABLE!
    release(&p->lock);
  }
}
```

#### Câu hỏi kinh điển: Tại sao mỗi tiến trình có TẬN HAI chỗ cất thanh ghi là `trapframe` và `context` (`swtch.S`)?

Hãy phân biệt bằng **2 tình huống đời thực khác hẳn nhau**:

| Tiêu chí | `struct trapframe` (trong `trampoline.S`) | `struct context` (trong `swtch.S`) |
| :--- | :--- | :--- |
| **Ai đổi sang ai?** | **Khách hàng (User Mode) ↔ Nhân viên (Kernel Mode)** | **Nhân viên đang xử lý cho tiến trình A ↔ Ông trọng tài `scheduler()`** (cả 2 đều ở trong Kernel Mode!) |
| **Đổi như thế nào?** | Đổi **BẤT NGỜ** (ví dụ đồng hồ gõ ngắt cắt ngang đúng lúc khách đang tính toán dở trên đủ thứ thanh ghi!) | Đổi **CHỦ ĐỘNG CÓ HẸN TRƯỚC** bằng một lời gọi hàm C bình thường: `swtch(&old, &new)`! |
| **Cần cất bao nhiêu thanh ghi?** | Bắt buộc cất sạch **TẤT CẢ 31 thanh ghi** (bỏ sót 1 cái là khách bị mất dữ liệu ngay!). | Chỉ cần cất đúng **14 thanh ghi** (`ra, sp, s0..s11`)! |
| **Tại sao `context` chỉ cần 14 thanh ghi?** | — | Vì theo quy ước lập trình C trên RISC-V, khi hàm A chủ động gọi hàm B (`swtch`), các thanh ghi nháp tạm (`t0..t6`, `a0..a7`) gọi là **caller-saved** (hàm A tự biết sau lời gọi hàm chúng có thể bị đổi nên tự cất trước nếu cần). Hàm B (`swtch.S`) chỉ có trách nhiệm giữ nguyên 14 thanh ghi cố định gọi là **callee-saved** (`ra, sp, s0..s11`)! |

Xem trực tiếp code thật của vòng lặp `scheduler()` và `swtch.S`:
```c
// File: kernel/proc.c (dòng 464–480 — bên trong scheduler())
for(p = proc; p < &proc[NPROC]; p++) {
  acquire(&p->lock);
  if(p->state == RUNNABLE) {
    p->state = RUNNING;
    c->proc = p;
    swtch(&c->context, &p->context); // Bàn giao CPU từ scheduler -> tiến trình p!
    c->proc = 0;                     // Khi p nhường lại CPU, quay về đúng dòng này
    found = 1;
  }
  release(&p->lock);
}
```
```asm
# File: kernel/swtch.S (dòng 8–40 — void swtch(struct context *old, struct context *new))
.globl swtch
swtch:
        sd ra, 0(a0)       # Cất 14 thanh ghi (ra, sp, s0..s11) của luồng cũ vào *old (a0)
        sd sp, 8(a0)
        sd s0, 16(a0)
        ...
        sd s11, 104(a0)

        ld ra, 0(a1)       # Nạp 14 thanh ghi (ra, sp, s0..s11) của luồng mới từ *new (a1)
        ld sp, 8(a1)       # Đổi sang Kernel Stack của luồng mới!
        ld s0, 16(a1)
        ...
        ld s11, 104(a1)
        ret                # Nhảy PC = ra (của luồng mới -> ví dụ nhảy vào forkret!)
```

---

### 10.3. BẪY #5 KINH ĐIỂN — Bí mật `forkret()`: Tại sao trong `trace 2 usertests forkforkfork`, tiến trình CON không in `4: syscall fork -> 0`?

Đây là câu hỏi **đánh rớt rất nhiều bạn** khi vấn đáp, nhưng nhìn sơ đồ 2 con đường dưới đây bạn sẽ cười òa vì nó quá rõ ràng!

Giả sử **Cha (`PID 3`, đang có `trace_mask = 2`)** gọi `fork()` để đẻ ra **Con (`PID 4`)**. Hãy nhìn **2 con đường hoàn toàn khác nhau** của Cha và Con:

```text
ĐƯỜNG ĐI CỦA CHA (PID 3):
  ecall(fork) → usertrap() → syscall() → sys_fork() → fork() trả về 4
                                 |
                                 v
                       QUAY LẠI HÀM syscall()!
                       Ghi p->trapframe->a0 = 4
                       Kiểm tra (2 >> 1) & 1 == 1 → IN RA: "3: syscall fork -> 4"
                       → usertrapret() → sret → về User (nhận 4)

ĐƯỜNG ĐI CỦA CON (PID 4) LÚC MỚI CHÀO ĐỜI:
  (Trong fork(), allocproc() cài sẵn: np->context.ra = forkret;
   và fork() đặt sẵn: np->trapframe->a0 = 0; np->trace_mask = 2;)
                                 |
                                 v
  scheduler() chọn PID 4 → swtch() nhảy thẳng vào forkret()
                                 |
                                 v
                       forkret() nhả khóa rồi gọi thẳng usertrapret() → sret → về User (nhận 0)
                       (KHÔNG HỀ ĐI QUA HÀM syscall()!)
```

> **Chốt lại 1 câu ghi điểm 10 (kèm code thật chứng minh):**
> ```c
> // File: kernel/proc.c (dòng 145–147 — trong allocproc() cài địa chỉ nhảy đầu tiên cho con)
> memset(&p->context, 0, sizeof(p->context));
> p->context.ra = (uint64)forkret;   // Khi swtch() chạy lệnh 'ret', con nhảy thẳng vào forkret()!
> p->context.sp = p->kstack + PGSIZE;
>
> // File: kernel/proc.c (dòng 530–549 — hàm forkret())
> void
> forkret(void)
> {
>   static int first = 1;
>   release(&myproc()->lock);        // Nhả p->lock mà scheduler() đang giữ
>   if (first) {
>     fsinit(ROOTDEV);               // Chỉ chạy 1 lần duy nhất cho PID 1 (init)
>     first = 0;
>     __sync_synchronize();
>   }
>   usertrapret();                   // Về thẳng User Space (a0 = 0), BỎ QUA syscall()!
> }
> ```
> - **Tiến trình Cha (`PID 3`)** quay lại qua hàm **`syscall()`** nên nó đi qua dòng `if((p->trace_mask >> num) & 1) printf(...)` và in **`3: syscall fork -> 4`**.
> - **Tiến trình Con (`PID 4`)** lúc mới sinh ra đi theo **"cửa riêng" `scheduler() → swtch() → forkret() → usertrapret()`** — hoàn toàn **bỏ qua hàm `syscall()`** nên nó **KHÔNG in `4: syscall fork -> 0`**!
> - Nhưng ngay sau khi Con đã sống ở User Space, nếu chính **Con (`PID 4`)** tự gọi `fork()` để đẻ ra Cháu (`PID 5`), thì lần này Con tự bấm `ecall` → đi qua `syscall()` → và in ra **`4: syscall fork -> 5`** bình thường (vì Con đã kế thừa `trace_mask = 2` từ Cha!).

---

### 10.4. Truyền dữ liệu qua biên giới User ↔ Kernel: Khi nào dùng `argint()`, khi nào phải dùng `copyin()` / `copyout()`?

Hãy so sánh **2 loại tham số** mà User gửi lên cho Kernel:

1. **Loại 1 — Gửi một CON SỐ đơn giản (như `trace(32)`):**
   - Số `32` nhỏ xíu, nhét gọn lỏn vào thanh ghi `a0` (và được `uservec` cất vào tủ `p->trapframe->a0`).
   - Nên hàm `sys_trace()` chỉ cần gọi **`argint(0, &mask)`** (`kernel/syscall.c:57`) để mở tủ lấy thẳng con số `32` ra là xong!
2. **Loại 2 — Gửi một CHUỖI CHỮ hoặc STRUCT dài (như `open("README", O_RDONLY)`):**
   - Một thanh ghi chỉ rộng 8 byte, không thể nhét cả chuỗi `"README"` hay cả một `struct stat` vào thanh ghi được!
   - Do đó User chỉ đặt **địa chỉ ảo (con trỏ)** nơi đang chứa chữ `"README"` trong RAM User (ví dụ `0x2000`) vào thanh ghi `a0`.
   - **TẠI SAO Kernel KHÔNG ĐƯỢC đọc thẳng `*0x2000` bằng con trỏ C thông thường?** Có 2 lý do chết người:
     1. *Lệch cuốn sổ:* Kernel đang cầm **cuốn sổ Kernel (`kernel_pagetable`)**, còn `0x2000` là địa chỉ trên **cuốn sổ User (`p->pagetable`)** — đọc thẳng sẽ đọc nhầm rác hoặc crash!
     2. *Lỗ hổng bảo mật:* Hacker bên User có thể cố tình lừa gửi con trỏ trỏ vào vùng bí mật của Kernel (`0x80000000`)!
   - **Giải pháp an toàn (`kernel/syscall.c:66–80` & `kernel/vm.c:124–141, 402–479`):** Kernel dùng `argaddr()` / `argstr()` để lấy địa chỉ `0x2000`, rồi dùng bộ ba hàm **`copyin()`** (User → Kernel), **`copyinstr()`** (chuỗi User → Kernel), hoặc **`copyout()`** (Kernel → User). Nhìn code thật bên dưới bạn thấy nó kiểm tra nghiêm ngặt `PTE_V`, `PTE_U` (và `PTE_W` trong `copyout`) trước khi copy từng byte:
     ```c
     // File: kernel/syscall.c (dòng 66–80 — lấy con trỏ và lấy chuỗi từ tham số User)
     void argaddr(int n, uint64 *ip) { *ip = argraw(n); }
     int  argstr(int n, char *buf, int max) {
       uint64 addr;
       argaddr(n, &addr);                  // Lấy địa chỉ ảo chuỗi từ thanh ghi a[n]
       return fetchstr(addr, buf, max);    // Gọi copyinstr(p->pagetable, buf, addr, max)
     }

     // File: kernel/vm.c (dòng 124–141 — walkaddr kiểm tra địa chỉ User có hợp lệ không)
     uint64
     walkaddr(pagetable_t pagetable, uint64 va)
     {
       pte_t *pte;
       if(va >= MAXVA) return 0;
       pte = walk(pagetable, va, 0);
       if(pte == 0) return 0;
       if((*pte & PTE_V) == 0) return 0; // Trang không tồn tại -> chặn!
       if((*pte & PTE_U) == 0) return 0; // Không phải trang của User -> chặn hacker!
       return PTE2PA(*pte);              // Trả về địa chỉ RAM vật lý thật
     }

     // File: kernel/vm.c (dòng 425–444 — copyin copy an toàn từ User sang Kernel)
     int
     copyin(pagetable_t pagetable, char *dst, uint64 srcva, uint64 len)
     {
       uint64 n, va0, pa0;
       while(len > 0){
         va0 = PGROUNDDOWN(srcva);
         pa0 = walkaddr(pagetable, va0); // Dịch địa chỉ ảo User -> địa chỉ thật RAM
         if(pa0 == 0) return -1;         // Địa chỉ láo -> báo lỗi, KHÔNG crash Kernel!
         n = PGSIZE - (srcva - va0);
         if(n > len) n = len;
         memmove(dst, (void *)(pa0 + (srcva - va0)), n);
         len -= n; dst += n; srcva = va0 + PGSIZE;
       }
       return 0;
     }

     // File: kernel/vm.c (dòng 402–412 — copyout() kiểm tra thêm quyền ghi PTE_W!)
     if((*pte & PTE_W) == 0)
       return -1;                          // Cấm ghi đè lên trang code chỉ-đọc của User!
     pa0 = walkaddr(pagetable, va0);       // Vẫn kiểm tra PTE_V và PTE_U qua walkaddr()
     memmove((void *)(pa0 + (dstva - va0)), src, n);

     // File: kernel/vm.c (dòng 456–478 — copyinstr() copy từng ký tự tới khi gặp '\0')
     while(got_null == 0 && max > 0){
       va0 = PGROUNDDOWN(srcva);
       pa0 = walkaddr(pagetable, va0);     // Kiểm tra từng trang qua walkaddr()
       if(pa0 == 0) return -1;
       char *p = (char *)(pa0 + (srcva - va0));
       while(n > 0){
         if(*p == '\0'){ *dst = '\0'; got_null = 1; break; }
         else *dst = *p;
         --n; --max; p++; dst++;
       }
       srcva = va0 + PGSIZE;
     }
     ```

> **Liên hệ Đồ án 0:** Thầy hỏi *"Tại sao `sys_trace()` của em không dùng `copyin`/`copyout`?"* → Bạn trả lời gọn bâng: *"Dạ vì `trace(int mask)` chỉ truyền duy nhất 1 số nguyên `int` nằm sẵn trong thanh ghi `a0`, không truyền con trỏ vùng nhớ User, nên chỉ cần `argint(0, &mask)` là đủ!"*

---

### 10.5. Đồng bộ đa lõi (Spinlock), Chứng minh `trace_mask` an toàn & Tại sao `printf` không bị trộn chữ?

Tách thành **4 chuyện nhỏ siêu dễ hiểu**:

#### Chuyện 1: Tại sao máy nhiều lõi CPU lại cần Khóa quay (Spinlock)?
Tưởng tượng máy có 2 lõi CPU cùng gọi `allocpid()` để cấp số `PID` mới cùng một tích tắc:
- Nếu không có khóa: cả lõi 0 lẫn lõi 1 cùng đọc `nextpid` thấy bằng **`5`**, cả hai cùng tăng lên `6` và **cùng cấp `PID = 5` cho 2 tiến trình khác nhau** → lỗi tranh chấp dữ liệu (**Race Condition**)!
- Xem cách `xv6` bảo vệ `nextpid` bằng khóa `pid_lock` trong `kernel/proc.c:92-103`:
  ```c
  // File: kernel/proc.c (dòng 92–103)
  int
  allocpid()
  {
    int pid;
    acquire(&pid_lock);   // Cầm chìa khóa trước khi đụng vào biến dùng chung nextpid!
    pid = nextpid;
    nextpid = nextpid + 1;
    release(&pid_lock);   // Xong việc thì trả chìa khóa cho lõi CPU khác vào!
    return pid;
  }
  ```

Để giải quyết, `xv6` dùng **Spinlock** (`kernel/spinlock.c`) — giống như **1 chiếc chìa khóa nhà vệ sinh công cộng duy nhất**:
- Ai muốn sửa biến dùng chung phải gọi **`acquire(&lk)`** để cầm chìa khóa.
- Lõi CPU thứ 2 đến sau thấy chìa khóa đã bị cầm (`lk->locked == 1`) thì đứng tại chỗ **xoay vòng lặp `while` chờ ở cửa** (tiếng Anh là *spin*, nên gọi là *Spinlock*!).
- Lõi 1 làm xong gọi **`release(&lk)`** trả chìa khóa về `0` → Lõi 2 lập tức giật lấy chìa khóa đi vào!

#### Chuyện 2: Bên trong `acquire(&lk)` làm 3 việc gì? (Trích thẳng `kernel/spinlock.c`)
```c
// File: kernel/spinlock.c (dòng 22–43)
void
acquire(struct spinlock *lk)
{
  push_off();                                      // Bước 1: Tắt ngắt chống Self-Deadlock!
  if(holding(lk))
    panic("acquire");
  while(__sync_lock_test_and_set(&lk->locked, 1) != 0) // Bước 2: Lệnh nguyên tử amoswap.w.aq
    ;                                                  // Nếu đang là 1 thì xoay vòng chờ (spin)
  __sync_synchronize();                            // Bước 3: Dựng hàng rào 'fence' cấm đảo lệnh
  lk->cpu = mycpu();
}

// File: kernel/spinlock.c (dòng 47–72 — hàm trả khóa release())
void
release(struct spinlock *lk)
{
  if(!holding(lk))
    panic("release");
  lk->cpu = 0;
  __sync_synchronize();                            // Đảm bảo mọi lệnh ghi trong phòng hoàn tất trước khi nhả!
  __sync_lock_release(&lk->locked);                // Lệnh nguyên tử amoswap.w zero -> đặt locked = 0
  pop_off();                                       // Giảm noff và bật lại ngắt nếu đã trả hết khóa
}

// File: kernel/spinlock.c (dòng 89–110 — cơ chế đếm tầng khóa lồng nhau)
void push_off(void) {
  int old = intr_get();
  intr_off();
  if(mycpu()->noff == 0) mycpu()->intena = old;    // Lưu trạng thái ngắt ban đầu
  mycpu()->noff += 1;                              // Tăng số tầng khóa đang giữ
}
void pop_off(void) {
  struct cpu *c = mycpu();
  c->noff -= 1;                                    // Giảm số tầng khóa
  if(c->noff == 0 && c->intena) intr_on();         // Chỉ bật lại ngắt khi đã trả HẾT khóa!
}
```
1. **`push_off()` — Tắt ngắt trước khi cầm khóa:**  
   *Tại sao?* Để tránh **Tự khóa chết mình (Self-Deadlock)**! Tưởng tượng bạn đang cầm chìa khóa phòng trong tay thì bị một cuộc gọi khẩn cấp (ngắt đồng hồ) cắt ngang trên chính CPU đó, mà hàm xử lý ngắt lại đòi đúng chiếc chìa khóa bạn đang cầm → hàm ngắt đứng chờ bạn trả khóa, còn bạn chờ hàm ngắt chạy xong mới trả khóa → **treo cứng cả máy mãi mãi!**  
   *(Và tại sao dùng cặp `push_off()` / `pop_off()` chứ không bật/tắt ngắt thẳng? Vì đôi khi 1 hàm cầm **2 chìa khóa lồng nhau** — `push_off()` đếm số tầng vào `mycpu()->noff`; `pop_off()` chỉ bật lại ngắt khi đã trả hết tất cả chìa khóa: `noff == 0`!)*
2. **Lệnh phần cứng `amoswap.w.aq`:**  
   Nếu chỉ viết `if (lk->locked == 0) lk->locked = 1;` bằng C thường thì 2 lõi CPU vẫn có thể cùng vượt qua câu `if` cùng lúc! Chip RISC-V cung cấp lệnh nguyên tử **`amoswap`** — vừa kiểm tra vừa đặt `1` trong **đúng 1 thao tác phần cứng không thể bị xen ngang**.
3. **`__sync_synchronize()` (lệnh `fence`):**  
   CPU hiện đại hay tự tối ưu bằng cách đảo thứ tự lệnh chạy trước/sau. Lệnh `fence` dựng một **bức tường rào** cấm CPU đảo các lệnh đọc/ghi bên trong phòng ra ngoài trước khi đã cầm chắc chìa khóa!

#### Chuyện 3: Tại sao `myproc()` phải tắt ngắt (`push_off`/`pop_off`), còn `p->trace_mask` lại KHÔNG cần khóa `p->lock`?
- **Về `myproc()` (`kernel/proc.c:83`):**
  ```c
  // File: kernel/proc.c (dòng 82–90)
  struct proc*
  myproc(void)
  {
    push_off();               // Tắt ngắt để CPU không bị đổi lõi giữa 2 dòng dưới!
    struct cpu *c = mycpu();  // Dòng 1: Hỏi tôi đang ở lõi CPU số mấy? (r_tp())
    struct proc *p = c->proc; // Dòng 2: Lấy tiến trình đang chạy trên lõi đó
    pop_off();                // Khôi phục trạng thái ngắt
    return p;
  }
  ```
  Nếu không tắt ngắt ở giữa, lỡ đúng lúc vừa xong dòng 1 thì ngắt đồng hồ bốc tiến trình sang chạy ở lõi CPU khác → dòng 2 đọc nhầm tiến trình của lõi cũ! Nên phải bọc `push_off()` / `pop_off()`.
- **Về `p->trace_mask` (Đồ án 0):** Tại sao ta viết thẳng `myproc()->trace_mask = mask;` mà không gọi `acquire(&p->lock)`?
  1. Một tiến trình tại một thời điểm chỉ chạy trên **duy nhất 1 lõi CPU** — khi nó đang chạy `sys_trace()` hoặc `syscall()`, không có tiến trình hay lõi CPU nào khác đụng tới `trace_mask` của nó.
  2. Lúc tạo mới (`allocproc`), lúc xóa (`freeproc`), và lúc nhân bản (`fork`), khóa `p->lock` (hoặc `np->lock`) vốn **đang được giữ sẵn** trước khi tiến trình con được đưa ra cho `scheduler()` thấy (`RUNNABLE`).  
  ⇒ **Tuyệt đối không thể xảy ra Race Condition!**

#### Chuyện 4: Hai tiến trình trên 2 lõi CPU cùng in log trace có bị trộn chữ cái vào nhau không?
- **Không!** Xem thẳng `kernel/printf.c:70–72, 156–157`:
  ```c
  // File: kernel/printf.c (dòng 70–72 và dòng 156–157)
  locking = pr.locking;
  if(locking)
    acquire(&pr.lock);   // Khóa cửa trước khi in cả chuỗi "%d: syscall %s -> %d\n"
  ...                    // In từng ký tự ra màn hình (UART0)
  if(locking)
    release(&pr.lock);   // In xong dấu '\n' mới nhả khóa cho lõi CPU khác in!
  ```
- Do đó, từng dòng log luôn nguyên vẹn chữ nào ra chữ nấy (chỉ có thứ tự dòng của PID 3 với dòng của PID 4 có thể xen kẽ nhau tùy lõi CPU nào giành được `pr.lock` trước).

---

### 10.6. Quy trình Build (`Makefile`) & Vì sao phải chuẩn hóa `LF` + `make clean`?

Khi bạn gõ `make qemu`, máy tính tự chạy một **dây chuyền lắp ráp gồm 4 bước** (xem thẳng luật trong `Makefile` và `kernel/kernel.ld`):
```makefile
# File: Makefile (dòng 148–163)
ULIB = $U/ulib.o $U/usys.o $U/printf.o $U/umalloc.o

_%: %.o $(ULIB)                            # Nối trace.o + ULIB -> file thực thi user/_trace
	$(LD) $(LDFLAGS) -T $U/user.ld -o $@ $^

$U/usys.S : $U/usys.pl                     # Bước 1: Tự sinh file Assembly user/usys.S
	perl $U/usys.pl > $U/usys.S

$U/usys.o : $U/usys.S                      # Biên dịch user/usys.S -> user/usys.o
	$(CC) $(CFLAGS) -c -o $U/usys.o $U/usys.S

# File: Makefile (dòng 277–288 và 306–317 — đóng gói fs.img, dọn clean, chạy QEMU)
fs.img: mkfs/mkfs README $(UEXTRA) $(UPROGS)
	mkfs/mkfs fs.img README $(UEXTRA) $(UPROGS) # Đóng gói _trace -> /trace vào ổ đĩa ảo!

clean:
	rm -rf */*.o */*.d */*.asm */*.sym $U/usys.S $U/_* $K/kernel mkfs/mkfs fs.img ...

QEMUOPTS = -machine virt -bios none -kernel $K/kernel -m 128M -smp $(CPUS) -nographic ...
qemu: $K/kernel fs.img
	$(QEMU) $(QEMUOPTS)                         # Khởi động máy ảo RISC-V chạy kernel + fs.img!
```
```ld
/* File: kernel/kernel.ld (dòng 10–19) */
. = 0x80000000;                            /* Cố định Kernel bắt đầu tại 0x80000000 */
.text : {
  *(.text .text.*)
  . = ALIGN(0x1000);
  _trampoline = .;
  *(trampsec)                              /* Đặt trampoline.S vừa khít 1 trang 4096 byte */
  . = ALIGN(0x1000);
  ASSERT(. - _trampoline == 0x1000, "error: trampoline larger than one page");
```
1. **Đẻ mã Assembly User:** Chạy `perl user/usys.pl > user/usys.S`, rồi biên dịch thành `user/usys.o` và gom chung vào thư viện User `ULIB`.
2. **Biên dịch chương trình `trace`:** Biên dịch `user/trace.c` → `user/trace.o`, rồi nối với `ULIB` thành file chạy `user/_trace`.
3. **Đóng gói ổ đĩa ảo `fs.img`:** Công cụ `mkfs/mkfs` đọc danh sách `UPROGS` (trong đó nhóm đã thêm `$U/_trace\`) rồi chép toàn bộ các chương trình User (bỏ dấu `_` ở đầu) vào file ảnh đĩa `fs.img`.
4. **Biên dịch Kernel & chạy QEMU:** Nối toàn bộ `kernel/*.c, *.S` theo bản thiết kế `kernel/kernel.ld` (cố định `_entry` tại `0x80000000` và kiểm tra trang `TRAMPOLINE` không vượt quá 4KB) thành file `kernel/kernel`, rồi mở QEMU nạp `kernel/kernel` + `fs.img`!

> **Hai mẹo nộp bài thầy hay hỏi thêm:**
> - **Lỗi `LF` vs `CRLF` trên Windows:** Linux/Unix dùng ký tự xuống dòng là `LF` (`\n`), còn Windows dùng `CRLF` (`\r\n`). Nếu Git trên Windows tự đổi sang `CRLF`, lệnh `git diff` sẽ báo bạn sửa trắng cả nghìn dòng cũ! Nhóm đã cấu hình `git config core.autocrlf false` và giữ chuẩn `LF` để file `.patch` sạch bong chỉ chứa đúng 8 file sửa.
> - **Ý nghĩa `make clean`:** Xóa sạch các file biên dịch tạm (`.o`, `.asm`, `usys.S`, `kernel/kernel`, `fs.img`) nặng hàng chục MB để gói `.zip` nộp lên Moodle nhỏ gọn và đảm bảo khi giảng viên giải nén ra sẽ biên dịch lại sạch sẽ từ đầu!

> **Tóm tắt toàn bộ Chương 10 trong 5 câu ngắn gọn:**
> 1. **Boot:** `entry.S` (cấp stack tạm) → `start.c` (M-Mode ủy quyền `ecall` bằng `medeleg`, lưu `hartid` vào `tp`, `mret` xuống S-Mode) → `main.c` → `init` (PID 1) → `sh` (PID 2) → `trace` (PID 3).
> 2. **`trapframe` vs `context`:** `trapframe` cất hết 31 thanh ghi (User ↔ Kernel bị cắt ngang bất ngờ); `context`/`swtch.S` chỉ cất 14 thanh ghi callee-saved (Kernel ↔ `scheduler()` chủ động bàn giao ca).
> 3. **Bí mật `forkret()`:** Con `fork()` đi qua `scheduler() → swtch() → forkret() → usertrapret()`, bỏ qua `syscall()`, nên không in `fork -> 0`.
> 4. **Truyền tham số:** Số thường nằm trong `a0` thì dùng `argint()` (như `sys_trace`); con trỏ tới chuỗi/struct ở User phải dùng `copyin`/`copyout` kiểm tra qua User Page Table.
> 5. **Đồng bộ đa lõi:** Spinlock dùng `push_off()` (chống Self-Deadlock) + `amoswap` + `fence`. `trace_mask` là tài sản riêng nên không cần `p->lock`; Kernel `printf` có `pr.lock` nên không trộn chữ.

---

# PHẦN D — TRA CỨU & THỰC CHIẾN VẤN ĐÁP

<a id="chuong-11"></a>
## Chương 11: Từ điển tra cứu nhanh (Biến này, Hàm này, Macro này ở đâu?)

### 11.1. Bảng Biến, Kiểu dữ liệu & Trường Struct

| Ký hiệu | Kiểu dữ liệu | Định nghĩa (File : Dòng) | Vai trò một câu dễ nhớ |
| :--- | :--- | :--- | :--- |
| `uint64` | `unsigned long` (8B) | `kernel/types.h:8` | Số nguyên 64-bit không dấu (độ rộng thanh ghi RISC-V) |
| `proc[NPROC]` | `struct proc[64]` | `kernel/proc.c:11` | Bảng chứa tối đa 64 hồ sơ tiến trình của toàn máy |
| `cpus[NCPU]` | `struct cpu[8]` | `kernel/proc.c:9` | Mảng lưu tiến trình đang chạy (`c->proc`) trên từng lõi CPU |
| `p->trace_mask` | `int` (4B) | `kernel/proc.h:107` | Bảng 32 công tắc bit lưu các syscall đang theo dõi |
| `p->pid` | `int` | `kernel/proc.h:93` | Số CCCD duy nhất của tiến trình |
| `p->name` | `char[16]` | `kernel/proc.h:106` | Tên chương trình đang chạy (để debug) |
| `p->state` | `enum procstate` | `kernel/proc.h:89` | 1 trong 6 trạng thái sống: `UNUSED..ZOMBIE` |
| `p->trapframe` | `struct trapframe *` | `kernel/proc.h:102` | Con trỏ tới trang tủ giữ 31 thanh ghi User khi vào Kernel |
| `p->trapframe->a7` | `uint64` (offset 168) | `kernel/proc.h:65` | Chứa số hiệu syscall (`22` = `SYS_trace`) do `usys.S` nạp |
| `p->trapframe->a0` | `uint64` (offset 112) | `kernel/proc.h:58` | Lúc vào chứa đối số 0 (`mask`); lúc ra chứa giá trị trả về |
| `p->trapframe->epc` | `uint64` (offset 24) | `kernel/proc.h:47` | Kẹp sách lưu địa chỉ lệnh User (`usertrap` cộng thêm `4`) |
| `p->pagetable` | `pagetable_t` | `kernel/proc.h:101` | Bản đồ bộ nhớ User riêng của tiến trình |
| `p->context` | `struct context` | `kernel/proc.h:103` | Lưu 14 thanh ghi khi `swtch()` chuyển luồng Kernel |
| `syscalls[]` | `static uint64 (*[])(void)` | `kernel/syscall.c:108` | Bảng 23 con trỏ hàm ánh xạ số hiệu → hàm `sys_*` |
| `syscall_names[]` | `static char *[]` | `kernel/syscall.c:133` | Bảng 23 chuỗi tên syscall dùng để `printf` |
| `num` | `int` | `kernel/syscall.c:161` | Biến cục bộ lưu số hiệu syscall đọc từ `a7` |
| `mask` | `int` | `kernel/sysproc.c:98` | Biến cục bộ nhận tham số từ `argint(0, &mask)` |
| `np` | `struct proc *` | `kernel/proc.c:286` | Con trỏ tới tiến trình con mới sinh trong `fork()` |
| `nargv[MAXARG]` | `char *[32]` | `user/trace.c:10` | Mảng chuỗi chứa tên lệnh và đối số truyền cho `exec()` |

### 11.2. Bảng Hàm & Macro cốt lõi

| Tên Hàm / Macro | Định nghĩa (File : Dòng) | Làm việc gì? | Ai gọi nó? |
| :--- | :--- | :--- | :--- |
| `SYS_trace` (`22`) | `kernel/syscall.h:23` | Mã số định danh của system call `trace` | `user/usys.S`, `kernel/syscall.c` |
| `NELEM(x)` | `kernel/defs.h:189` | Đếm số phần tử mảng tĩnh (`sizeof(x)/sizeof(x[0])` = `23`) | `syscall()` (`syscall.c:165`) |
| `NPROC`, `MAXARG`, `NOFILE` | `kernel/param.h:1,3,8` | Hằng số giới hạn (`64`, `32`, `16`) | `proc.c`, `trace.c`, `exec.c` |
| `trace(int)` | `user/user.h:25` + `usys.S` | Stub Assembly nạp `a7 = 22`, gọi `ecall`, rồi `ret` | `user/trace.c:17` |
| `atoi(const char *)` | `user/ulib.c:99` | Đổi chuỗi số (`"32"`) thành số nguyên `int` (`32`) | `user/trace.c:17` |
| `uservec` / `userret` | `kernel/trampoline.S:22,101` | Cất/trả 31 thanh ghi User, đổi `satp`, xóa TLB (`sfence.vma`) | Phần cứng / `usertrapret()` |
| `usertrap()` / `usertrapret()` | `kernel/trap.c:37,90` | Đón trap từ User (`scause==8`, `epc+=4`, `syscall()`), về User | `uservec` / `usertrap()`, `forkret()` |
| `syscall()` | `kernel/syscall.c:159` | Đọc `a7`, gọi `syscalls[num]()`, lưu `a0`, check `trace_mask` | `usertrap()` (`trap.c:67`) |
| `sys_trace()` | `kernel/sysproc.c:96` | Đọc `mask` qua `argint(0, &mask)`, lưu `trace_mask`, trả `0` | `syscall()` qua `syscalls[22]()` |
| `argint()` / `argraw()` | `kernel/syscall.c:57,34` | Lấy tham số thứ `n` (`0..5`) từ `p->trapframe->a0..a5` | `sys_trace()` và các `sys_*` |
| `myproc()` / `mycpu()` / `cpuid()` | `kernel/proc.c:83,74,65` | `push_off()`, đọc `tp` lấy lõi CPU → `c->proc`, `pop_off()` | Toàn bộ Kernel |
| `allocproc()` / `freeproc()` | `kernel/proc.c:110,158` | Cấp phát & thu hồi hồ sơ tiến trình, đặt `trace_mask = 0` | `fork()`, `userinit()`, `wait()` |
| `fork()` | `kernel/proc.c:283` | Nhân bản tiến trình, `np->trapframe->a0 = 0`, copy `trace_mask` | `sys_fork()` |
| `exec()` | `kernel/exec.c:23` | Nạp ELF mới, giữ nguyên `struct proc`, trả về `argc` | `sys_exec()` |
| `forkret()` | `kernel/proc.c:530` | Cửa xuất phát của con `fork()`: nhả `p->lock`, gọi `usertrapret()` | `swtch()` (từ `scheduler()`) |
| `acquire()` / `release()` | `kernel/spinlock.c:22,47` | Khóa quay `amoswap`, kèm `push_off`/`pop_off` và `fence` | Toàn bộ Kernel |

---

<a id="chuong-12"></a>
## Chương 12: Ngân hàng 35 Câu hỏi Vấn đáp (Sắp xếp tăng dần: 5đ → 8đ → 10đ)

### Mức 1 — Cơ bản bắt buộc phải thuộc (Lấy chắc 5–6 điểm)

**Câu 1: Đồ án 0 yêu cầu làm gì?**
> Hiện thực system call `trace(int mask)` cho phép theo dõi các system call được chỉ định bằng bitmask trên tiến trình gọi nó và các tiến trình con của nó, in ra `<pid>: syscall <tên> -> <giá_trị_trả_về>`.

**Câu 2: System Call là gì? Khác gì lời gọi hàm (Function Call) thường?**
> Function Call chạy hoàn toàn trong User Mode (như `atoi()`). System Call là cầu nối cho phép User Mode nhờ Kernel (S-Mode) làm hộ việc đặc quyền, bắt buộc phải bấm lệnh phần cứng `ecall` để nâng quyền và nhảy vào Kernel an toàn.

**Câu 3: Nhóm đã sửa bao nhiêu file? Tại sao `user/trace.c` không có trong `.patch`?**
> Nhóm sửa đúng **8 file**: `kernel/syscall.h`, `user/user.h`, `user/usys.pl`, `Makefile`, `kernel/proc.h`, `kernel/proc.c`, `kernel/sysproc.c`, `kernel/syscall.c`. File `user/trace.c` đã có sẵn từ nhánh `origin/syscall` của `xv6-labs-2024`, nhóm chỉ thêm `$U/_trace\` vào `Makefile` để biên dịch.

**Câu 4: Quy ước truyền tham số System Call trên RISC-V như thế nào?**
> Số hiệu system call (như `SYS_trace = 22`) đặt trong thanh ghi **`a7`**; các đối số (như `mask = 32`) đặt trong **`a0` đến `a5`**; sau khi Kernel làm xong, giá trị trả về được ghi vào **`a0`**.

**Câu 5: Giải thích biểu thức `(p->trace_mask >> num) & 1`?**
> Dịch phải `trace_mask` đi `num` bit để kéo bit thứ `num` về vị trí bit `0`, sau đó AND với `1` để lấy đúng giá trị bit đó (`1` = đang bật trace → in log, `0` = tắt).

**Câu 6: Tại sao dùng Bitmask mà không dùng mảng 22 biến `int`?**
> Vì 1 biến `int` 32-bit đại diện gọn cho 32 công tắc bật/tắt, chỉ tốn 4 byte cho mỗi tiến trình và kiểm tra trong `O(1)` (2 lệnh CPU).

**Câu 7: Tại sao `user/usys.pl` lại cần thiết?**
> Ngôn ngữ C chuẩn không thể nạp trực tiếp số vào `a7` và gọi lệnh phần cứng `ecall`. `usys.pl` là script Perl tự động sinh các stub Assembly trong `user/usys.S` lúc chạy `make`.

**Câu 8: File `.patch` dùng để làm gì và tại sao phải `make clean` trước khi nén nộp bài?**
> File `.patch` (`git diff`) chỉ chứa đúng những dòng thêm/xóa để giảng viên kiểm tra nhanh và chấm tự động bằng `git apply`. Lệnh `make clean` xóa các file biên dịch tạm (`.o`, `.asm`, `fs.img`, `kernel`) giúp gói nộp nhẹ và build lại sạch từ đầu.

---

### Mức 2 — Soi Code từng dòng, từng biến, từng hàm (Lấy 7–8 điểm)

**Câu 9: Tại sao lưu `trace_mask` trong `struct proc` mà không dùng biến toàn cục?**
> Để mỗi tiến trình có trạng thái trace độc lập, không ảnh hưởng các tiến trình khác (`sh`, `init`...).

**Câu 10: Tại sao phải đặt `p->trace_mask = 0` ở cả `allocproc()` lẫn `freeproc()`?**
> `allocproc()` đảm bảo tiến trình mới mặc định không bị trace; `freeproc()` xóa sạch dấu vết tiến trình cũ trước khi trả slot về `UNUSED` (lập trình phòng thủ).

**Câu 11: Tại sao phải thêm `np->trace_mask = p->trace_mask` trong `fork()`? Quên thì sao?**
> Vì `fork()` gọi `allocproc()` đặt `np->trace_mask = 0`. Nếu không chép từ cha `p` sang con `np`, tiến trình con sẽ không được trace và fail test `trace 2 usertests forkforkfork`.

**Câu 12: Tại sao không cần sửa `kernel/exec.c` mà sau `exec("grep", ...)` thì `trace_mask` vẫn còn?**
> `exec()` chỉ thay thế bộ nhớ User (`pagetable`, `sz`, `epc`, `sp`) và `name`, còn `struct proc` và PID giữ nguyên nên `p->trace_mask` vẫn còn nguyên.

**Câu 13: Tại sao trong `user/usys.S`, nhãn `trace:` không thấy lệnh nạp `mask` vào `a0`?**
> Theo RISC-V Calling Convention, khi `user/trace.c` gọi `trace(atoi(argv[1]))`, trình biên dịch đã tự động bỏ đối số đầu tiên vào `a0` trước khi nhảy vào `trace:`.

**Câu 14: Tại sao `sys_trace()` lại có chữ ký `uint64 sys_trace(void)` không có tham số nào?**
> Vì tất cả 22 hàm `sys_*` nằm chung trong mảng con trỏ hàm `static uint64 (*syscalls[])(void)`. Tham số từ User đã được cất trong `p->trapframe->a0..a5`, nên `sys_trace()` tự lấy bằng `argint(0, &mask)`.

**Câu 15: `argint(0, &mask)` bên trong hoạt động ra sao? Sao không dùng `copyin()`?**
> `argint(0, &mask)` gọi `argraw(0)` đọc thẳng `myproc()->trapframe->a0`. Không cần `copyin()` vì `mask` là số nguyên nằm ngay trong thanh ghi `a0`, không phải con trỏ trỏ tới bộ nhớ User.

**Câu 16: `NELEM(syscalls)` định nghĩa ở đâu, bằng mấy, dùng làm gì?**
> Định nghĩa tại `kernel/defs.h:189` (`sizeof(x)/sizeof((x)[0])`), bằng `23` (chỉ số `0..22`). Dùng để kiểm tra biên chống truy cập ngoài mảng nếu `a7` chứa số hiệu không hợp lệ.

**Câu 17: Tại sao phải ép kiểu `(int)p->trapframe->a0` trong `printf`?**
> `a0` là `uint64`, format là `%d` (`int`). Không ép kiểu thì GCC với `-Wall -Werror` báo lỗi biên dịch ngay; đồng thời ép sang `(int)` giúp in đúng số âm `-1` khi syscall thất bại (như `fork -> -1`).

**Câu 18: Nếu đưa `if((p->trace_mask >> num) & 1) printf(...)` lên TRƯỚC `p->trapframe->a0 = syscalls[num]()` thì sao?**
> Sai 3 chỗ: (1) In nhầm đối số `a0` thay vì giá trị trả về; (2) `trace(2147483647)` không tự in `syscall trace -> 0` vì lúc đó `trace_mask` vẫn là `0`; (3) `exit` lại bị in trước khi thoát.

**Câu 19: Nếu tiến trình gọi `trace(32)`, rồi gọi `trace(128)`, rồi gọi `trace(0)` thì sao?**
> `sys_trace()` gán đè `myproc()->trace_mask = mask`, nên sau `trace(128)` chỉ còn trace `exec`, và sau `trace(0)` thì tắt hoàn toàn.

**Câu 20: Tại sao không thể tách thành 2 lệnh `$ trace 32` rồi mới gõ `$ grep hello README`?**
> Nếu gõ `$ trace 32` riêng, Shell (`PID 2`) `fork()` ra `PID 3`, `PID 3` bật trace rồi thoát ngay; Shell vẫn có `trace_mask = 0`. Lệnh `grep` sau chạy trên `PID 4` mới từ Shell nên không bị trace. Phải `trace()` rồi `exec()` trên cùng `PID 3`.

**Câu 21: Nếu User cố tình nạp `a7 = 99` hoặc `a7 = 0` rồi gọi `ecall` thì Kernel có crash không?**
> Không! Điều kiện `if(num > 0 && num < NELEM(syscalls) && syscalls[num])` chặn lại, nhảy sang `else` in `unknown sys call` và trả về `-1`.

---

### Mức 3 — Câu hỏi Bẫy, Kiến trúc Phần cứng & Mở rộng (Lấy 9–10 điểm xuất sắc!)

**Câu 22 (BẪY #1): Tại sao `trace 2147483647 grep hello README` bật bit `SYS_exit` nhưng KHÔNG in `syscall exit`?**
> Vì `sys_exit()` gọi `exit(n)` → chuyển tiến trình sang `ZOMBIE` → gọi `sched()` rời CPU vĩnh viễn, không bao giờ `return` về hàm `syscall()`, nên dòng `printf` sau `syscalls[num]()` không bao giờ chạy.

**Câu 23 (BẪY #2): Tại sao trong `trace 2 usertests forkforkfork`, tiến trình con kế thừa `trace_mask = 2` nhưng KHÔNG in `4: syscall fork -> 0`?**
> Vì lần chạy đầu tiên của con đi qua `scheduler() → swtch() → forkret() → usertrapret() → sret` (nhận `a0 = 0`), bỏ qua hoàn toàn hàm `syscall()`. Con chỉ in từ các lệnh `fork()` do chính nó tự gọi sau đó.

**Câu 24 (BẪY #3): Tại sao `syscall exec -> 3` chứ không phải `-> 0`?**
> Xem `kernel/exec.c:131`: `exec()` cố tình `return argc` (`3` cho `["grep", "hello", "README"]`) để `syscall()` lưu vào `p->trapframe->a0`, làm tham số đầu tiên `argc` cho hàm `main(argc, argv)` của `grep`.

**Câu 25 (BẪY #4): Tại sao `syscall open -> 3` và `syscall read` ra đúng `1023`, `966`, `70`, `0`?**
> `open -> 3` vì `fd 0, 1, 2` đã được `init` mở sẵn cho `console`. `read` ra `1023, 966, 70, 0` vì `user/grep.c` dùng `buf[1024]` và đọc `sizeof(buf) - m - 1` (chừa 1 byte cho `'\0'`): lần 1 đọc `1023` (dư `57` byte dòng dở dang), lần 2 đọc `1024 - 57 - 1 = 966`, lần 3 đọc nốt `70` byte cuối của file `README` (`2059` byte), lần 4 gặp EOF trả `0`.

**Câu 26: Khi `ecall` chạy ở U-Mode, phần cứng RISC-V tự làm 4 việc gì?**
> (1) Lưu PC lệnh `ecall` vào `sepc`; (2) Lưu mode cũ (`0`) vào `sstatus.SPP`, tắt ngắt (`SIE = 0`); (3) Ghi `scause = 8`; (4) Nâng quyền lên S-Mode và nhảy tới `stvec` (`uservec`). *(Chuyển về S-Mode thay vì M-Mode nhờ `w_medeleg(0xffff)` ở `start.c:31`.)*

**Câu 27: Tại sao `usertrap()` phải thực hiện `p->trapframe->epc += 4`?**
> Vì `sepc` lưu địa chỉ của chính lệnh `ecall` (dài 4 byte). Không cộng 4 thì khi `sret` quay về User sẽ chạy lại đúng lệnh `ecall` và lặp vô tận.

**Câu 28: Tại sao `TRAMPOLINE` phải map ở cùng một địa chỉ ảo trong cả User và Kernel Page Table, và không có `PTE_U`?**
> Map cùng địa chỉ ảo để ngay khi `uservec` đổi `satp` sang Kernel Page Table, lệnh kế tiếp (`sfence.vma`) vẫn nằm đúng vị trí không bị Page Fault. Không bật `PTE_U` để chặn User tự truy cập khi ở U-Mode (còn khi vào `uservec`, CPU đã ở S-Mode rồi).

**Câu 29: Tại sao `uservec` phải cất `a0` vào `sscratch` và kẹp `csrw satp` giữa 2 lệnh `sfence.vma`?**
> Cất `a0` vào `sscratch` để mượn `a0` chứa địa chỉ `TRAPFRAME` mà không làm mất đối số 0 của User. Kẹp 2 lệnh `sfence.vma`: lệnh trước chờ ghi xong hết trên Page Table cũ, lệnh sau xóa sạch bộ nhớ đệm TLB cũ.

**Câu 30: Phân biệt `struct trapframe` (31 thanh ghi) và `struct context` trong `swtch.S` (14 thanh ghi)?**
> `trapframe` dùng cho chuyển **User ↔ Kernel** (ngắt có thể cắt ngang bất ngờ nên phải cứu hết 31 thanh ghi). `context` dùng cho chuyển **Kernel Thread ↔ Scheduler** qua lời gọi hàm C `swtch()`, nên theo ABI chỉ cần giữ 14 thanh ghi callee-saved (`ra, sp, s0..s11`).

**Câu 31: Tại sao `myproc()` phải gọi `push_off()` / `pop_off()`?**
> Tắt ngắt tạm thời để ngăn timer interrupt chuyển tiến trình sang lõi CPU khác giữa lúc đọc `cpuid()` và tra `cpus[id].proc`.

**Câu 32: Tại sao truy cập `p->trace_mask` không cần `acquire(&p->lock)`?**
> `trace_mask` thuộc vùng riêng tư của tiến trình (`kernel/proc.h:98`). Khi `RUNNING`, chỉ duy nhất 1 CPU chạy tiến trình đó tự đọc/ghi nó; còn lúc `allocproc`, `freeproc`, `fork`, khóa `p->lock`/`np->lock` đang được giữ sẵn và con chưa `RUNNABLE` → không bao giờ có race condition.

**Câu 33: Kernel `printf` khác gì User `printf`? 2 lõi CPU cùng in log trace có bị trộn chữ không?**
> User `printf` (`user/printf.c`) gọi syscall `write(1, ...)`; Kernel `printf` (`kernel/printf.c`) ghi thẳng ra UART0. Không bị trộn chữ trong cùng 1 dòng vì Kernel `printf` giữ khóa `pr.lock` xuyên suốt cả lần in.

**Câu 34 (MỞ RỘNG): Muốn in thêm ĐỐI SỐ ĐẦU TIÊN của syscall (vd `3: syscall read(3) -> 1023`), sửa ở đâu để không bị bẫy?**
> Phải lưu `uint64 arg0 = p->trapframe->a0;` **TRƯỚC** dòng `p->trapframe->a0 = syscalls[num]();`, vì dòng đó sẽ ghi đè giá trị trả về lên `a0` làm mất đối số đầu tiên!

**Câu 35 (MỞ RỘNG): Muốn in luôn cả `syscall exit` khi bit `SYS_exit` bật thì sửa ở đâu?**
> Kiểm tra `if((p->trace_mask >> SYS_exit) & 1)` và gọi `printf("%d: syscall exit -> %d\n", p->pid, n);` ngay trong `sys_exit()` trước khi gọi `exit(n)` (vì `exit(n)` không bao giờ return về `syscall()`).

---

## TÓM TẮT 60 GIÂY TRƯỚC KHI VÀO PHÒNG VẤN ĐÁP

1. **8 file sửa trong `.patch`:** `syscall.h`, `user.h`, `usys.pl`, `Makefile`, `proc.h`, `proc.c` (`allocproc`, `freeproc`, `fork`), `sysproc.c` (`sys_trace`), `syscall.c` (`syscalls[]`, `syscall_names[]`, `syscall()`). *(File `user/trace.c` đã có sẵn ở nhánh `syscall`.)*
2. **Luồng 10 bước:** `trace.c` → `usys.S` (`a7 = 22`, `ecall`) → `trampoline.S` (`uservec`: `sscratch`, lưu 31 reg, đổi `satp`) → `trap.c` (`usertrap`: `scause == 8`, `epc += 4`) → `syscall.c` → `sysproc.c` (`argint(0, &mask)`, `myproc()->trace_mask = mask`) → `syscall.c` (`(p->trace_mask >> num) & 1`, `(int)p->trapframe->a0`) → `usertrapret` → `userret` (`sret`).
3. **5 câu bẫy tủ:**
   - `exec -> 3` vì `exec()` trả về `argc` cho `main(argc, argv)`.
   - `open -> 3` vì `fd 0, 1, 2` đã mở sẵn cho `console`.
   - `read -> 1023, 966, 70, 0` vì `buf[1024]` chừa 1 byte `'\0'` và `57` byte dư dòng.
   - `exit` không bao giờ in vì gọi `sched()` không return về `syscall()`.
   - Tiến trình con không in `fork -> 0` vì đi qua `forkret() → usertrapret()`, bỏ qua `syscall()`.
