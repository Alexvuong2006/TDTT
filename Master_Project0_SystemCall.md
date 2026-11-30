# CẨM NANG HỌC HIỂU 100% ĐỒ ÁN 0 (`trace` SYSTEM CALL) & CỐT LÕI HỆ ĐIỀU HÀNH `xv6-riscv`

> **Cách đọc tài liệu này:** Tài liệu được viết theo đúng phong cách **giảng viên đứng lớp giảng từng bước**. Mỗi dòng code, mỗi biến, mỗi khái niệm hệ điều hành đều đi kèm **ví dụ đời thực** và **giải thích cặn kẽ bằng tiếng Việt bình dân** để bạn đọc tới đâu hiểu ngay tới đó — không cần học vẹt, đi vấn đáp thầy hỏi kiểu gì cũng trả lời tự tin 10/10.
>
> **Nhóm thực hiện:** Nhóm 4 (`24120070` – Vương Hữu Khang, `24120089` – Tạ Quang Mạnh, `24120122` – Phan Hữu Trọng Phúc)  
> **Mã nguồn:** `xv6-labs-2024` (nhánh `origin/syscall`), kiến trúc **RISC-V 64-bit**, chạy giả lập trên **QEMU**.

---

## MỤC LỤC (Bấm để nhảy nhanh)

- **TẦNG 1: HIỂU TRỌN BÀI TOÁN & NỀN TẢNG TRONG 10 PHÚT**
  - [Bài 1: Đồ án 0 bắt mình làm cái gì? (Giải thích bằng ví dụ đời thực)](#bai-1)
  - [Bài 2: User Mode, Kernel Mode & System Call là gì? (Ẩn dụ đi ngân hàng)](#bai-2)
  - [Bài 3: Bitmask là gì? Tại sao lại truyền `32`, `2097152`, `32896`, `2147483647`?](#bai-3)
  - [Bài 4: Chuyện gì xảy ra từng bước khi gõ `trace 32 grep hello README`?](#bai-4)
- **TẦNG 2: SOI TỪNG DÒNG CODE CỦA ĐỒ ÁN 0 (8 FILE SỬA + `user/trace.c`)**
  - [Bài 5: Tổng quan 8 file trong `.patch` & Lưu ý sống còn về `user/trace.c`](#bai-5)
  - [Bài 6: Giải phẫu từng dòng code ở phía User Space (`syscall.h`, `user.h`, `usys.pl`, `trace.c`, `Makefile`)](#bai-6)
  - [Bài 7: Giải phẫu từng dòng code ở phía Kernel Space (`proc.h`, `proc.c`, `sysproc.c`, `syscall.c`)](#bai-7)
  - [Bài 8: Giải mã từng dòng output thực tế (Tại sao `exec -> 3`, `open -> 3`, `read -> 1023, 966, 70, 0`, và sao không có `exit`?)](#bai-8)
- **TẦNG 3: MỞ NẮP CA-PÔ HỆ ĐIỀU HÀNH `xv6-riscv` (ĐỂ TINH THÔNG OS)**
  - [Bài 9: Từ lúc bật máy (`0x80000000`) tới dấu nhắc shell — Tại sao PID của `trace` luôn là `3`?](#bai-9)
  - [Bài 10: Bộ nhớ ảo Sv39, Page Table & Tại sao phải có `TRAMPOLINE` và `TRAPFRAME`?](#bai-10)
  - [Bài 11: Chuyến đi khứ hồi qua `trampoline.S` (`uservec`/`userret`) và `trap.c` (`usertrap`/`usertrapret`)](#bai-11)
  - [Bài 12: Vòng đời tiến trình, `swtch.S` & Bí mật `forkret()` (Tại sao con không in `fork -> 0`?)](#bai-12)
  - [Bài 13: Truyền dữ liệu User ↔ Kernel (`argint`, `copyin`, `copyout`) & Đồng bộ đa lõi (Spinlock)](#bai-13)
- **TẦNG 4: TỪ ĐIỂN TRA CỨU NHANH & 35 CÂU HỎI VẤN ĐÁP THỰC CHIẾN**
  - [Bài 14: Từ điển tra cứu nhanh: Biến này, Hàm này, Macro này ở file nào, dòng nào?](#bai-14)
  - [Bài 15: Ngân hàng 35 Câu hỏi Vấn đáp (Từ Cơ bản đến Câu hỏi Bẫy khó nhất)](#bai-15)

---

# TẦNG 1: HIỂU TRỌN BÀI TOÁN & NỀN TẢNG TRONG 10 PHÚT

<a id="bai-1"></a>
## Bài 1: Đồ án 0 bắt mình làm cái gì?

Khi một chương trình bình thường (ví dụ `grep hello README`) chạy trên máy tính, nó âm thầm nhờ hệ điều hành (Kernel) làm hàng loạt việc như: mở file (`open`), đọc file (`read`), đóng file (`close`)... Người dùng đứng ngoài nhìn vào **không biết nó đã gọi những gì**.

**Nhiệm vụ của Đồ án 0** là lắp thêm một chiếc **"camera giám sát"** vào trong hệ điều hành `xv6`, gọi là system call `trace(int mask)`:

1. Ta tạo ra một lệnh gọi hệ thống mới tên là `trace(mask)`.
2. Tham số `mask` là một con số nguyên cho biết **"muốn bật camera theo dõi những hành động (system call) nào"**. Ví dụ: `32` nghĩa là chỉ theo dõi lệnh `read`.
3. Mỗi khi tiến trình đang bị gắn camera gọi một hành động nằm trong danh sách theo dõi, thì ngay lúc hành động đó làm xong, Kernel tự động in lên màn hình một dòng báo cáo:
   ```text
   <PID>: syscall <tên_hành_động> -> <kết_quả_trả_về>
   ```
   Ví dụ: `3: syscall read -> 1023` (Tiến trình số 3 vừa gọi `read` và đọc được 1023 byte).
4. **Quy tắc cách ly cực quan trọng:**
   - Gắn camera cho tiến trình nào thì **chỉ theo dõi tiến trình đó** và **các tiến trình con/cháu do nó sinh ra sau này (bằng `fork`)**.
   - Các tiến trình khác đang chạy trong máy (như `init`, `sh` hay chương trình khác) **không bị ảnh hưởng gì cả**.
5. Có sẵn chương trình `trace` để người dùng gõ trên terminal, ví dụ:
   ```text
   $ trace 32 grep hello README
   ```
   Câu lệnh này nghĩa là: *"Hãy bật camera theo dõi lệnh `read` (số 32), rồi chạy lệnh `grep hello README`!"*

---

<a id="bai-2"></a>
## Bài 2: User Mode, Kernel Mode & System Call là gì? (Ẩn dụ đi ngân hàng)

Rất nhiều sinh viên học thuộc định nghĩa mà không hiểu bản chất. Hãy tưởng tượng hệ điều hành giống như **một ngân hàng**:

- **User Space / User Mode (Chế độ người dùng — U-Mode):** Giống như **khu vực khách hàng ngồi chờ**. Các chương trình bạn viết (`sh`, `grep`, `trace`) chạy ở đây. Khách hàng **TUYỆT ĐỐI KHÔNG ĐƯỢC** tự trèo qua quầy vào kho tiền (ổ cứng, RAM vật lý, bảng quản lý tiến trình). Nếu một khách hàng bị lỗi (crash) hay là kẻ gian, ngân hàng vẫn an toàn tuyệt đối.
- **Kernel Space / Supervisor Mode (Chế độ hạt nhân — S-Mode):** Giống như **phía sau quầy giao dịch và kho tiền**. Chỉ nhân viên ngân hàng (Kernel của `xv6`) mới được chạy ở đây, có toàn quyền đọc/ghi ổ đĩa, quản lý RAM, sửa thông tin tiến trình (`struct proc`).
- **System Call (Lời gọi hệ thống):** Là **phiếu yêu cầu giao dịch**. Khách hàng không được tự lấy tiền, nên phải điền phiếu yêu cầu nhờ nhân viên làm hộ (như `open`, `read`, `fork`, `trace`).

### Vậy khách hàng "nộp phiếu" cho nhân viên bằng cách nào trong CPU RISC-V?

CPU RISC-V quy ước rõ cách điền phiếu bằng **các thanh ghi** (bạn cứ tưởng tượng thanh ghi là những **ô trống trên phiếu yêu cầu** nằm ngay trong CPU):

- **Ô `a7` (thanh ghi `a7`):** Ghi **MÃ DỊCH VỤ** (System Call Number). Ví dụ: số `5` là `read`, số `1` là `fork`, số `22` là `trace`.
- **Các ô `a0` đến `a5`:** Ghi **THÔNG TIN ĐẦU VÀO** (các đối số truyền vào hàm). Ví dụ: gọi `trace(32)` thì ô `a0` ghi số `32`.
- **Lệnh phần cứng `ecall` (Environment Call):** Giống như **nút bấm chuông gọi nhân viên**. Ngay khi CPU chạy lệnh `ecall`, phần cứng tự động chuyển quyền từ Khách hàng (U-Mode) sang Nhân viên (S-Mode) và nhảy thẳng vào cửa đón khách duy nhất của Kernel (không cho khách tự nhảy linh tinh vào giữa kho tiền!).
- **Ô `a0` lúc trả về:** Khi nhân viên (Kernel) làm xong, nhân viên xóa ô `a0` và ghi **KẾT QUẢ** vào ô `a0` (ví dụ `0` là thành công, `-1` là lỗi, `1023` là số byte đọc được).
- **Lệnh phần cứng `sret` (Supervisor Return):** Nhân viên bấm nút đưa bạn trở về khu vực Khách hàng (U-Mode) cùng kết quả nằm trong `a0`.

> **Giảng viên tóm tắt:** Tại sao gọi hàm thường (như `atoi("32")`) không cần `ecall`? Vì `atoi` chỉ cộng trừ nhân chia trên dữ liệu của chính bạn (ngồi ngay ghế khách hàng tự tính toán), không đụng tới kho tiền của ngân hàng. Còn `trace(32)` phải sửa biến `trace_mask` nằm trong sổ quản lý của Kernel (`struct proc`), nên **bắt buộc** phải đi qua `ecall`!

---

<a id="bai-3"></a>
## Bài 3: Bitmask là gì? Tại sao lại truyền `32`, `2097152`, `32896`, `2147483647`?

### 3.1. Hiểu Bitmask bằng "Bảng 32 công tắc đèn"
Trong `xv6`, có tổng cộng **22 system call**, được đánh số từ `1` đến `22` trong `kernel/syscall.h`.

Nếu bây giờ bạn muốn nhớ xem tiến trình này đang bật theo dõi những syscall nào:
- **Cách dở:** Tạo một mảng 22 biến `int trace_fork; int trace_read; ...` → tốn tận `22 × 4 = 88` byte cho mỗi tiến trình, code kiểm tra dài ngoằng.
- **Cách thiên tài (Bitmask):** Một biến `int` trong C có **32 bit** (32 chữ số `0` hoặc `1`). Hãy coi 32 bit đó là **32 cái công tắc đèn** xếp hàng ngang, đánh số từ phải sang trái bắt đầu từ `0` đến `31`:
  - Công tắc bằng `1` = **BẬT** theo dõi syscall đó.
  - Công tắc bằng `0` = **TẮT** theo dõi syscall đó.
  - Chỉ tốn đúng **4 byte** bộ nhớ và kiểm tra trong đúng **1 nhịp CPU**!

### 3.2. Cách tính con số `mask` từ công tắc
Muốn bật công tắc ở vị trí số `num`, ta dùng phép dịch bit trái `1 << num`, toán học chính là **2 lũy thừa `num` (`2^num`)**.
Muốn bật nhiều công tắc cùng lúc, ta **cộng** (hoặc OR bit `|`) các số đó lại với nhau!

Hãy nhìn vào bảng các con số có thật trong bài chấm tự động (`grade-lab-syscall`) để thấy rõ ngay:

| Số `mask` trong bài test | Tính ra nhị phân / lũy thừa 2 | Công tắc nào đang BẬT? | Kết quả khi chạy |
| :--- | :--- | :--- | :--- |
| **`2`** | `2^1 = 1 << 1` | Bit `1` (`SYS_fork`) | Chỉ in các lệnh `fork` |
| **`32`** | `2^5 = 1 << 5` | Bit `5` (`SYS_read`) | Chỉ in các lệnh `read` |
| **`2097152`** | `2^21 = 1 << 21` | Bit `21` (`SYS_close`) | Chỉ in các lệnh `close` |
| **`32896`** | `128 + 32768 = 2^7 + 2^15` | Bit `7` (`SYS_exec`) và Bit `15` (`SYS_open`) | Chỉ in `exec` và `open` |
| **`2147483647`** | `2^31 - 1` (31 số `1` liên tiếp: `0111...1111`) | TẤT CẢ các bit từ `0` đến `30` (bao trọn cả 22 syscall `1..22`) | In hết mọi syscall mà tiến trình gọi! |
| **`0`** | Tất cả 32 bit đều bằng `0` | Không công tắc nào bật | Tắt hoàn toàn việc trace |

### 3.3. Làm sao Kernel kiểm tra công tắc số `num` có đang BẬT không?
Trong code của nhóm (`kernel/syscall.c:169`), ta viết:
```c
if ((p->trace_mask >> num) & 1)
```
> **Giảng viên giảng từng phép toán (lấy ví dụ `trace_mask = 32`, `num = 5` là `read`):**
> - Số `32` ở dạng nhị phân là: `...0010 0000` (bit số `5` đang bằng `1`, tính từ phải qua: bit 0, 1, 2, 3, 4, **5**).
> - **Bước 1: `p->trace_mask >> 5`** (dịch sang phải 5 vị trí). Cái bit số `5` sẽ trượt thẳng về vị trí ngoài cùng bên phải (bit số `0`): `...0010 0000 >> 5` = `...0000 0001`.
> - **Bước 2: `... & 1`** (AND với `...0000 0001`). Phép `& 1` xóa sạch toàn bộ 31 bit bên trái, chỉ giữ lại đúng bit cuối cùng (bit số `0`).
>   - Nếu bit số `5` ban đầu là `1` → kết quả là `1` (Đúng → In log!).
>   - Nếu bit số `5` ban đầu là `0` → kết quả là `0` (Sai → Im lặng!).
>
> **Hỏi thêm:** *Nếu `trace_mask = 32` mà tiến trình gọi `open` (`num = 15`) thì sao?*  
> `32 >> 15` ra `0`, `0 & 1` ra `0` → Không in gì cả!

### 3.4. Bảng đầy đủ 22 System Call trong `xv6` (`kernel/syscall.h`)

| Số (`num`) | Tên Macro | Tên chuỗi in ra | Giá trị `1 << num` | Hàm xử lý trong Kernel |
| :-: | :--- | :--- | ---: | :--- |
| 1 | `SYS_fork` | `"fork"` | 2 | `sys_fork` (`sysproc.c`) |
| 2 | `SYS_exit` | `"exit"` | 4 | `sys_exit` (`sysproc.c`) |
| 3 | `SYS_wait` | `"wait"` | 8 | `sys_wait` (`sysproc.c`) |
| 4 | `SYS_pipe` | `"pipe"` | 16 | `sys_pipe` (`sysfile.c`) |
| 5 | `SYS_read` | `"read"` | 32 | `sys_read` (`sysfile.c`) |
| 6 | `SYS_kill` | `"kill"` | 64 | `sys_kill` (`sysproc.c`) |
| 7 | `SYS_exec` | `"exec"` | 128 | `sys_exec` (`sysfile.c`) |
| 8 | `SYS_fstat` | `"fstat"` | 256 | `sys_fstat` (`sysfile.c`) |
| 9 | `SYS_chdir` | `"chdir"` | 512 | `sys_chdir` (`sysfile.c`) |
| 10 | `SYS_dup` | `"dup"` | 1024 | `sys_dup` (`sysfile.c`) |
| 11 | `SYS_getpid` | `"getpid"` | 2048 | `sys_getpid` (`sysproc.c`) |
| 12 | `SYS_sbrk` | `"sbrk"` | 4096 | `sys_sbrk` (`sysproc.c`) |
| 13 | `SYS_sleep` | `"sleep"` | 8192 | `sys_sleep` (`sysproc.c`) |
| 14 | `SYS_uptime` | `"uptime"` | 16384 | `sys_uptime` (`sysproc.c`) |
| 15 | `SYS_open` | `"open"` | 32768 | `sys_open` (`sysfile.c`) |
| 16 | `SYS_write` | `"write"` | 65536 | `sys_write` (`sysfile.c`) |
| 17 | `SYS_mknod` | `"mknod"` | 131072 | `sys_mknod` (`sysfile.c`) |
| 18 | `SYS_unlink` | `"unlink"` | 262144 | `sys_unlink` (`sysfile.c`) |
| 19 | `SYS_link` | `"link"` | 524288 | `sys_link` (`sysfile.c`) |
| 20 | `SYS_mkdir` | `"mkdir"` | 1048576 | `sys_mkdir` (`sysfile.c`) |
| 21 | `SYS_close` | `"close"` | 2097152 | `sys_close` (`sysfile.c`) |
| **22** | **`SYS_trace`** | **`"trace"`** | **4194304** | **`sys_trace` (`sysproc.c`)** |

---

<a id="bai-4"></a>
## Bài 4: Chuyện gì xảy ra từng bước khi gõ `trace 32 grep hello README`?

Hãy xem sơ đồ toàn cảnh dưới đây rồi đọc lời giảng từng bước ở ngay bên dưới:

```mermaid
flowchart TD
    S1["Bước 1: Shell (PID 2) nhận lệnh<br>fork() tạo ra con PID 3, rồi con chạy exec('trace')"]
    S2["Bước 2: user/trace.c (U-Mode)<br>Đổi chuỗi '32' thành số 32 bằng atoi()<br>Gọi hàm trace(32) với a0 = 32"]
    S3["Bước 3: user/usys.S (U-Mode)<br>Nạp số hiệu 22 (SYS_trace) vào thanh ghi a7<br>Bấm chuông ecall để nhảy vào Kernel"]
    S4["Bước 4: Phần cứng + trampoline.S (uservec)<br>Chuyển U-Mode → S-Mode<br>Cất 31 thanh ghi User vào tủ TRAPFRAME<br>Đổi bản đồ bộ nhớ sang Kernel Page Table"]
    S5["Bước 5: kernel/trap.c (usertrap)<br>Thấy scause == 8 (đúng là System Call)<br>Tăng epc += 4 để lát quay về không lặp lại ecall<br>Gọi hàm điều phối syscall()"]
    S6["Bước 6: kernel/syscall.c (syscall)<br>Đọc a7 = 22 → tra bảng syscalls[22]<br>Gọi hàm sys_trace() trong kernel/sysproc.c"]
    S7["Bước 7: kernel/sysproc.c (sys_trace)<br>Dùng argint(0, mask) đọc số 32 từ trapframe.a0<br>Lưu vào hồ sơ tiến trình: trace_mask = 32<br>Trả về 0"]
    S8["Bước 8: Quay về syscall() → usertrapret() → sret<br>Ghi kết quả 0 vào trapframe.a0<br>Kiểm tra bit 22 của 32 bằng 0 nên không in<br>Khôi phục thanh ghi và trả về trace.c"]
    S9["Bước 9: trace.c gọi exec('grep', ['grep','hello','README'])<br>Kernel nạp code của grep đè lên bộ nhớ User<br>NHƯNG hồ sơ struct proc giữ nguyên → trace_mask vẫn = 32!"]
    S10["Bước 10: grep chạy và gọi read() để đọc README<br>Mỗi lần sys_read() xong, syscall() kiểm tra:<br>Bit 5 của 32 bằng 1 → IN RA MÀN HÌNH:<br>3: syscall read → 1023"]

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8 --> S9 --> S10
```

> **Giảng viên nhấn mạnh Bước 9 (Điểm cốt lõi ăn điểm 10):**  
> Nhiều bạn thắc mắc: *"Rõ ràng là chương trình `trace` gọi `trace(32)`, sau đó `exec` chạy chương trình `grep` hoàn toàn khác, tại sao `grep` lại vẫn bị trace?"*  
> **Câu trả lời siêu dễ hiểu:** Hãy coi tiến trình `PID 3` là **một người**, còn chương trình (`trace` hay `grep`) là **bộ quần áo** người đó mặc. Khi gọi `exec("grep", ...)`, Kernel chỉ **thay bộ quần áo mới** (đổi mã máy, biến toàn cục, stack ở User Space sang của `grep`), chứ **không hề tạo người mới** — người đó vẫn mang số căn cước `PID 3` và tờ hồ sơ `struct proc` trong Kernel vẫn giữ nguyên dòng chữ `trace_mask = 32`!

---

# TẦNG 2: SOI TỪNG DÒNG CODE CỦA ĐỒ ÁN 0 (8 FILE SỬA + `user/trace.c`)

<a id="bai-5"></a>
## Bài 5: Tổng quan 8 file trong `.patch` & Lưu ý sống còn về `user/trace.c`

Trong file nộp bài `24120070_24120089_24120122.patch`, nhóm chỉ sửa chính xác **8 file** sau:

| STT | File | Nằm ở đâu? | Vai trò một câu dễ nhớ |
| :-: | :--- | :---: | :--- |
| 1 | `kernel/syscall.h` | Dùng chung | Đặt "mã số dịch vụ" `SYS_trace = 22` |
| 2 | `user/user.h` | User Space | Khai báo hàm `int trace(int);` cho trình biên dịch User biết |
| 3 | `user/usys.pl` | User Space | Tự động sinh mã Assembly bấm chuông `ecall` cho `trace` |
| 4 | `Makefile` | Build | Báo cho `make` biết phải biên dịch `user/trace.c` bỏ vào ổ đĩa `fs.img` |
| 5 | `kernel/proc.h` | Kernel Space | Thêm dòng `int trace_mask;` vào hồ sơ tiến trình `struct proc` |
| 6 | `kernel/proc.c` | Kernel Space | Tạo mới thì set `0`, chết thì xóa `0`, đẻ con (`fork`) thì copy sang con |
| 7 | `kernel/sysproc.c` | Kernel Space | Viết hàm xử lý thật sự `sys_trace()` để lưu `mask` vào `struct proc` |
| 8 | `kernel/syscall.c` | Kernel Space | Đăng ký `sys_trace` vào bảng điều phối, thêm bảng tên, kiểm tra bitmask để in log |

> **CẢNH BÁO 2 ĐIỂM THẦY RẤT HAY VẶN KHI MỞ FILE `.patch` VÀ BÁO CÁO:**
> 1. **Thầy hỏi:** *"Ủa trong file `.patch` sao thầy không thấy `user/trace.c`? Tụi em không viết à?"*  
>    **Em trả lời chuẩn 10 điểm:** *"Dạ nhánh `origin/syscall` của MIT `xv6-labs-2024` đã có sẵn file `user/trace.c` rồi ạ. Tụi em đọc hiểu file đó và chỉ cần thêm `$U/_trace\` vào danh sách `UPROGS` trong `Makefile` để biên dịch và đóng gói vào `fs.img`."*
> 2. **Lưu ý giữa Báo cáo PDF và code thật `user/trace.c`:**  
>    Trong báo cáo viết vắn tắt là `exec(argv[2], &argv[2])`, còn code thật trong `user/trace.c` tạo một mảng mới `char *nargv[MAXARG]`, chép `argv[2..argc-1]` sang `nargv[0..argc-3]`, gán `nargv[argc-2] = 0`, rồi gọi `exec(nargv[0], nargv)`. Cả hai cách làm **kết quả y hệt nhau**, nhưng khi thầy mở `user/trace.c` lên thì em nhớ giải thích đúng theo biến `nargv` trong file nhé!

---

<a id="bai-6"></a>
## Bài 6: Giải phẫu từng dòng code ở phía User Space

### File 1: `kernel/syscall.h` (dòng 23)
```c
#define SYS_close  21
#define SYS_trace  22
```
> **Giảng viên giải thích:**
> - `#define` là chỉ thị tiền xử lý (macro) của C. Trước khi biên dịch, ở đâu có chữ `SYS_trace`, trình biên dịch sẽ thay thế bằng con số `22`.
> - Các system call có sẵn của `xv6` đã đánh số từ `1` (`SYS_fork`) đến `21` (`SYS_close`), nên ta đặt số tiếp theo là `22`.
> - **Ai dùng số `22` này?** Cả **2 bên** cùng nhìn vào một tờ bảng giá này để không bị lệch nhau: User (`user/usys.S`) nạp số `22` vào thanh ghi `a7`, còn Kernel (`kernel/syscall.c`) nhận số `22` từ `a7` để biết phải gọi `sys_trace()`.

---

### File 2: `user/user.h` (dòng 25)
```c
int uptime(void);
int trace(int);
```
> **Giảng viên giải thích:**
> - File `user/user.h` giống như "thực đơn" liệt kê tất cả các hàm và system call mà chương trình User (như `trace.c`, `grep.c`) được phép gọi.
> - Dòng `int trace(int);` nói với trình biên dịch C: *"Sẽ có một hàm tên là `trace`, nhận 1 tham số kiểu `int` (chính là `mask`) và trả về 1 số kiểu `int` (`0` nếu thành công, `-1` nếu lỗi)."*
> - **Nếu thiếu dòng này thì sao?** Khi biên dịch `user/trace.c` (có dòng gọi `trace(...)`), GCC sẽ báo lỗi ngay lập tức vì không biết hàm `trace` là ai (và `Makefile` bật cờ `-Werror` biến mọi cảnh báo thành lỗi cứng).

---

### File 3: `user/usys.pl` (dòng 39)
```perl
sub entry {
    my $name = shift;
    print ".global $name\n";
    print "${name}:\n";
    print " li a7, SYS_${name}\n";
    print " ecall\n";
    print " ret\n";
}
...
entry("trace");
```
> **Giảng viên giải thích:**
> - **Tại sao lại có file `.pl` (ngôn ngữ Perl) ở đây?** Vì cả 22 system call ở User Space đều làm đúng một khuôn mẫu giống hệt nhau bằng hợp ngữ (Assembly), chỉ khác mỗi cái tên. Thay vì ngồi gõ tay 22 lần rất dễ sai, tác giả `xv6` viết script Perl `usys.pl`. Khi bạn gõ `make`, `Makefile` sẽ chạy lệnh `perl user/usys.pl > user/usys.S` để tự động sinh ra file Assembly `user/usys.S`!
> - Khi ta thêm `entry("trace");`, nó tự động đẻ ra 5 dòng Assembly sau trong `user/usys.S`:
>   ```asm
>   .global trace
>   trace:
>    li a7, SYS_trace
>    ecall
>    ret
>   ```
> - **Giải thích từng dòng Assembly một:**
>   1. `.global trace`: Công khai cái tên `trace` ra ngoài để bộ liên kết (Linker) có thể nối lệnh gọi `trace(...)` trong `trace.c` nhảy đúng tới đây.
>   2. `trace:`: Nhãn đánh dấu địa chỉ bắt đầu của hàm `trace`. *(Chú ý: Trước khi nhảy tới đây, trình biên dịch của `trace.c` đã tự động bỏ số `32` vào thanh ghi `a0` theo chuẩn RISC-V rồi!)*
>   3. `li a7, SYS_trace`: `li` là *Load Immediate* — nạp hằng số `22` vào thanh ghi `a7` (ghi mã dịch vụ lên phiếu yêu cầu).
>   4. `ecall`: **Bấm chuông!** CPU lập tức nâng từ User Mode lên Kernel Mode và nhảy vào Kernel.
>   5. `ret`: Sau khi Kernel làm xong và trả bạn về đây (với kết quả `0` nằm sẵn trong `a0`), lệnh `ret` nhảy ngược về hàm `main()` của `trace.c`.

---

### File 4: `user/trace.c` (Toàn bộ 29 dòng — Có sẵn ở nhánh `syscall`)
```c
 1: #include "kernel/param.h"   // Lấy hằng số MAXARG = 32 (tối đa 32 đối số dòng lệnh)
 2: #include "kernel/types.h"   // Lấy các kiểu dữ liệu ngắn như uint, uchar
 3: #include "kernel/stat.h"    // Khai báo struct stat (file user.h cần dùng)
 4: #include "user/user.h"      // Lấy khai báo của trace(), atoi(), exec(), fprintf(), exit()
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
> **Giảng viên giảng chi tiết từng khúc (lấy ví dụ gõ `trace 32 grep hello README`):**
> - Lúc vào `main`, các tham số là: `argc = 5`, `argv[0] = "trace"`, `argv[1] = "32"`, `argv[2] = "grep"`, `argv[3] = "hello"`, `argv[4] = "README"`.
> - **Dòng 10 (`char *nargv[MAXARG];`):** Tạo mảng tối đa 32 con trỏ chuỗi để lát nữa chứa riêng câu lệnh cần chạy (`"grep"`, `"hello"`, `"README"`).
> - **Dòng 12–15:** Kiểm tra người dùng có gõ bậy không:
>   - `argc < 3`: Ít hơn 3 từ là thiếu lệnh (ví dụ chỉ gõ `trace 32` mà không có lệnh chạy sau đó).
>   - `argv[1][0] < '0' || argv[1][0] > '9'`: Ký tự đầu tiên của `mask` không phải chữ số từ `0` đến `9` (chặn người dùng gõ chữ cái hoặc số âm `-5`).
>   - Nếu sai → `fprintf(2, ...)` in hướng dẫn ra kênh lỗi chuẩn (`fd = 2` là `stderr`) rồi `exit(1)` báo thoát lỗi.
> - **Dòng 17–20:**
>   - `argv[1]` đang là chuỗi ký tự `"32"`, nên phải dùng hàm `atoi()` (viết ở `user/ulib.c:99`) để đổi chuỗi `"32"` thành số nguyên `32`.
>   - Gọi system call `trace(32)`. Nếu Kernel trả về số âm (`< 0`), báo lỗi và `exit(1)`.
> - **Dòng 22–25:** Vòng `for` chép từ `argv[2]` trở đi sang đầu mảng `nargv`:
>   - `i = 2`: `nargv[0] = "grep"`
>   - `i = 3`: `nargv[1] = "hello"`
>   - `i = 4`: `nargv[2] = "README"`
>   - Dòng 25: `nargv[3] = 0` (đặt `NULL` ở cuối mảng để `exec()` biết đâu là điểm dừng của danh sách đối số!).
> - **Dòng 26–28:**
>   - `exec(nargv[0], nargv)` tương đương `exec("grep", ["grep", "hello", "README", 0])`.
>   - **Lưu ý cực hay:** Nếu `exec` **thành công**, toàn bộ code của `trace.c` bị xóa sạch và thay bằng code của `grep` → **dòng 27 và 28 KHÔNG BAO GIỜ ĐƯỢC CHẠY!** Chỉ khi `exec` **thất bại** (ví dụ bạn gõ nhầm tên lệnh không tồn tại như `trace 32 greppp`), `exec` mới trả về `-1` và chương trình mới chạy xuống dòng 27 in `"trace: exec failed"`.

---

### File 5: `Makefile` (dòng 197)
```makefile
UPROGS=\
	$U/_cat\
	...
	$U/_zombie\
	$U/_trace\
```
> **Giảng viên giải thích:**
> - `$U` là biến viết tắt của thư mục `user`.
> - `UPROGS` là danh sách tất cả các chương trình người dùng mà `make` sẽ biên dịch và nhờ công cụ `mkfs/mkfs` đóng gói vào ổ đĩa ảo `fs.img` của `xv6`.
> - Dấu gạch dưới `_` ở `_trace` chỉ là quy ước đặt tên file tạm của `Makefile` (để không trùng với tên thư mục hay target khác); khi `mkfs` bỏ vào `fs.img`, nó tự cắt bỏ dấu `_` nên trong `xv6` bạn gõ lệnh `trace` là chạy được!
> - **Nếu quên thêm dòng này thì sao?** Bạn gõ `trace 32 ...` trong `xv6`, shell sẽ báo `exec trace failed` vì ổ đĩa `fs.img` không hề có chương trình `trace`!

---

<a id="bai-7"></a>
## Bài 7: Giải phẫu từng dòng code ở phía Kernel Space

### File 6: `kernel/proc.h` (dòng 107)
```c
struct proc {
  struct spinlock lock;
  ...
  // these are private to the process, so p->lock need not be held.
  uint64 kstack;               // Địa chỉ ngăn xếp Kernel riêng của tiến trình
  uint64 sz;                   // Kích thước bộ nhớ User (byte)
  pagetable_t pagetable;       // Bản đồ bộ nhớ (User Page Table)
  struct trapframe *trapframe; // Tủ cất 31 thanh ghi User khi vào Kernel
  struct context context;      // Lưu 14 thanh ghi khi chuyển luồng Kernel
  struct file *ofile[NOFILE];  // Danh sách tối đa 16 file đang mở (fd 0..15)
  struct inode *cwd;           // Thư mục hiện tại (Current Working Directory)
  char name[16];               // Tên tiến trình (để debug)
  int trace_mask;              // [MỚI THÊM] Bảng 32 công tắc theo dõi syscall
};
```
> **Giảng viên giải thích:**
> - `struct proc` chính là **PCB (Process Control Block)** — tờ "hồ sơ lý lịch" của mỗi tiến trình. `xv6` có một mảng cố định `struct proc proc[64]` (`NPROC = 64`), nghĩa là máy chạy tối đa 64 tiến trình cùng lúc.
> - **Tại sao phải thêm `int trace_mask` vào trong `struct proc` mà không khai báo một biến toàn cục `int trace_mask;` ở ngoài?**  
>   Vì nếu dùng biến toàn cục, cả 64 tiến trình đều nhìn chung một cái biến đó! Khi `PID 3` bật trace thì `sh` (`PID 2`) và tất cả tiến trình khác cũng bị in log loạn xạ lên — sai yêu cầu đề bài! Đặt vào `struct proc` giúp mỗi tiến trình có một bảng công tắc riêng biệt.
> - **Tại sao lại đặt ở cuối `struct proc` (dưới dòng chú thích `these are private to the process`)?**  
>   Vì `trace_mask` là tài sản riêng của tiến trình, chỉ có chính tiến trình đó khi đang chạy mới tự đọc/sửa nó, không có CPU hay tiến trình nào khác đụng vào, nên **không cần phải tốn công khóa `p->lock`** mỗi lần kiểm tra!

---

### File 7: `kernel/proc.c` (Sửa đúng 3 vị trí: `allocproc`, `freeproc`, `fork`)

#### Vị trí 1 — Trong `allocproc()` (dòng 149): Khi "khai sinh" một tiến trình mới
```c
found:
  p->pid = allocpid();
  p->state = USED;
  ...
  p->context.ra = (uint64)forkret;
  p->context.sp = p->kstack + PGSIZE;

  p->trace_mask = 0;   // [MỚI THÊM] Tắt hết 32 công tắc mặc định

  return p;
```
> **Giảng viên giải thích:**
> - Khi hệ điều hành cần tạo một tiến trình mới, nó gọi `allocproc()` để quét mảng `proc[64]` tìm một tờ hồ sơ đang trống (`state == UNUSED`).
> - Gán `p->trace_mask = 0;` để chắc chắn tiến trình mới sinh ra mặc định **không bị trace**, tránh trường hợp còn sót rác bộ nhớ cũ.

#### Vị trí 2 — Trong `freeproc()` (dòng 173): Khi "khai tử" và thu hồi hồ sơ tiến trình
```c
  p->chan = 0;
  p->killed = 0;
  p->xstate = 0;
  p->trace_mask = 0;   // [MỚI THÊM] Xóa sạch dấu vết trước khi cất hồ sơ vào kho
  p->state = UNUSED;
```
> **Giảng viên giải thích:**
> - Khi một tiến trình chết (`ZOMBIE`) và tiến trình cha gọi `wait()` để dọn dẹp nó, `freeproc()` sẽ trả RAM và xóa trắng toàn bộ thông tin trên tờ hồ sơ rồi đổi trạng thái về `UNUSED` để tái sử dụng cho tiến trình tương lai.
> - **Thầy hỏi:** *"Ủa trong `allocproc()` đã gán `= 0` rồi, sao trong `freeproc()` còn gán `= 0` nữa làm gì cho thừa?"*  
>   **Trả lời:** *"Dạ đây là nguyên tắc lập trình phòng thủ (defensive programming) theo đúng phong cách của tác giả `xv6` — giống như `p->pid`, `p->killed`, `p->xstate` đều được xóa sạch về `0` trong `freeproc()`, để đảm bảo tờ hồ sơ khi đã trả về trạng thái `UNUSED` là hoàn toàn sạch sẽ, không rò rỉ dữ liệu tiến trình cũ."*

#### Vị trí 3 — Trong `fork()` (dòng 309): Khi tiến trình cha "nhân bản" ra tiến trình con
```c
  // copy saved user registers.
  *(np->trapframe) = *(p->trapframe);

  // Cause fork to return 0 in the child.
  np->trapframe->a0 = 0;

  // copy trace mask
  np->trace_mask = p->trace_mask;   // [MỚI THÊM] Con kế thừa y hệt công tắc của cha
```
> **Giảng viên giải thích:**
> - Trong hàm `fork()`: biến `p` là con trỏ tới **tiến trình cha** (`myproc()`), biến `np` (*new proc*) là con trỏ tới **tiến trình con** vừa được `allocproc()` tạo ra (nên `np->trace_mask` đang là `0`).
> - Đề bài yêu cầu: *"enable tracing for the process that calls it and any children that it subsequently forks"* (theo dõi cả tiến trình gọi nó lẫn mọi con cháu nó đẻ ra).
> - Nhờ dòng `np->trace_mask = p->trace_mask;`, con nhận y hệt `trace_mask` của cha; rồi nếu con lại `fork()` ra cháu, cháu lại nhận y hệt từ con — kế thừa xuyên suốt mọi thế hệ!
> - **Nếu quên dòng này thì sao?** Bài test `trace 2 usertests forkforkfork` sẽ **FAIL ngay lập tức**, vì tiến trình con sinh ra có `trace_mask = 0` nên các lệnh `fork()` của tiến trình con không được in ra!

---

### File 8: `kernel/sysproc.c` (dòng 95–102)
```c
uint64
sys_trace(void)
{
  int mask;
  argint(0, &mask);
  myproc()->trace_mask = mask;
  return 0;
}
```
> **Giảng viên giảng từng dòng một:**
> 1. **Tại sao đặt ở `kernel/sysproc.c` mà không phải `kernel/sysfile.c`?**  
>    Trong `xv6`, các hàm xử lý syscall chia làm 2 file: `sysfile.c` lo việc file/thư mục (`open`, `read`, `write`, `exec`...), còn `sysproc.c` lo việc quản lý tiến trình (`fork`, `exit`, `wait`, `kill`, `getpid`...). `trace` sửa thuộc tính của tiến trình (`struct proc`) nên đặt trong `sysproc.c` là đúng chỗ nhất.
> 2. **Tại sao kiểu trả về là `uint64` và tham số là `(void)`?**  
>    Vì tất cả 22 hàm `sys_*` đều được nhét vào chung một mảng con trỏ hàm `syscalls[]` có cùng khuôn mẫu `(void) → uint64`. Tham số từ User không truyền qua ngoặc đơn C, mà nằm trong thanh ghi CPU (`trapframe->a0`).
> 3. **`argint(0, &mask);`** (định nghĩa tại `kernel/syscall.c:57`):  
>    Số `0` nghĩa là *"lấy tham số thứ nhất (tính từ 0)"*. Bên trong `argint(0, &mask)` sẽ gọi `argraw(0)` để đọc giá trị trong `myproc()->trapframe->a0` (chính là số `32` mà User đặt vào `a0` trước khi `ecall`) rồi bỏ vào biến cục bộ `mask`.
> 4. **`myproc()->trace_mask = mask;`**  
>    `myproc()` (định nghĩa tại `kernel/proc.c:83`) trả về con trỏ `struct proc *` của tiến trình đang chạy trên lõi CPU này. Ta lưu `mask` vào hồ sơ của nó.
> 5. **`return 0;`**  
>    Báo hiệu bật trace thành công! Giá trị `0` này được trả về cho hàm `syscall()`, và `syscall()` sẽ ghi số `0` vào `p->trapframe->a0` để trả về cho User Space.

---

### File 9: `kernel/syscall.c` (3 chỗ sửa: dòng 104, 130, 133–156, 169–171)

```c
// Chỗ 1: Báo cho file này biết có hàm sys_trace nằm ở file khác (sysproc.c)
extern uint64 sys_trace(void);

// Bảng điều phối (Dispatch Table): số hiệu -> con trỏ hàm xử lý
static uint64 (*syscalls[])(void) = {
  ...
  [SYS_close]   sys_close,
  [SYS_trace]   sys_trace,   // Ô số 22 trỏ tới hàm sys_trace
};

// Chỗ 2: Bảng tra cứu tên chuỗi để in ra màn hình
static char *syscall_names[] = {
  [SYS_fork]    "fork",
  [SYS_exit]    "exit",
  ...
  [SYS_close]   "close",
  [SYS_trace]   "trace",     // Ô số 22 là chuỗi "trace"
};

// Chỗ 3: Bộ điều phối trung tâm xử lý MỌI system call
void
syscall(void)
{
  int num;
  struct proc *p = myproc();

  num = p->trapframe->a7;
  if(num > 0 && num < NELEM(syscalls) && syscalls[num]) {
    // Gọi hàm xử lý syscall và lưu kết quả trả về vào ô a0
    p->trapframe->a0 = syscalls[num]();

    // [MỚI THÊM] Nếu công tắc số 'num' đang bật thì in log!
    if((p->trace_mask >> num) & 1) {
      printf("%d: syscall %s -> %d\n", p->pid, syscall_names[num], (int)p->trapframe->a0);
    }
  } else {
    printf("%d %s: unknown sys call %d\n", p->pid, p->name, num);
    p->trapframe->a0 = -1;
  }
}
```

> **Giảng viên phân tích 5 điểm "ăn tiền" nhất trong hàm `syscall()` này:**
> 1. **Ý nghĩa của `extern` và `static`:**
>    - `extern uint64 sys_trace(void);`: Hàm `sys_trace` viết ở `sysproc.c`, nên ở `syscall.c` phải ghi `extern` để báo trình biên dịch *"hàm này ở file khác, lát nữa Linker sẽ nối lại"*.
>    - `static` trước `syscalls[]` và `syscall_names[]`: Khóa phạm vi 2 mảng này chỉ dùng nội bộ trong file `syscall.c`, tránh đụng tên với file khác.
> 2. **Cú pháp `[SYS_trace] sys_trace` là gì?**  
>    Gọi là **Designated Initializer** của chuẩn C99. Thay vì đếm thứ tự bằng mắt rất dễ lệch, ta ghi thẳng chỉ số `[22] = sys_trace`. Nhờ vậy `syscalls[22]` luôn chắc chắn là `sys_trace`, và `syscall_names[22]` luôn chắc chắn là `"trace"`.
> 3. **Dòng `if(num > 0 && num < NELEM(syscalls) && syscalls[num])` dùng để làm gì?**  
>    - `NELEM(x)` là macro định nghĩa ở `kernel/defs.h:189` (`sizeof(x)/sizeof((x)[0])`), tính ra tổng số phần tử mảng là `23` (chỉ số từ `0` đến `22`).
>    - Dòng kiểm tra này giống như **bảo vệ chặn cửa**: nếu một chương trình độc hại cố tình nhét số `0`, `-5`, hay `999` vào thanh ghi `a7` rồi gọi `ecall`, bảo vệ sẽ chặn lại ngay, nhảy xuống nhánh `else` in `unknown sys call` và trả về `-1`, tuyệt đối không bị truy cập vượt mảng gây sập Kernel!
> 4. **Tại sao bắt buộc phải đặt `if((p->trace_mask >> num) & 1)` SAU dòng `p->trapframe->a0 = syscalls[num]()`?**  
>    - Vì phải chạy xong `syscalls[num]()` thì mới có **giá trị trả về** lưu trong `p->trapframe->a0` để in ra! Nếu đặt lên trước, `a0` lúc đó đang chứa đối số đầu vào chứ không phải kết quả trả về!
>    - Ngoài ra, riêng với chính lệnh `trace(2147483647)`, phải chạy xong `sys_trace()` thì `p->trace_mask` mới đổi từ `0` thành `2147483647`, lúc đó dòng `if` phía sau mới bắt được bit 22 và in `3: syscall trace -> 0`!
> 5. **Tại sao phải ép kiểu `(int)p->trapframe->a0` trong `printf`?**  
>    - Kiểu của `p->trapframe->a0` là `uint64` (số nguyên **không dấu** 64-bit).
>    - Trong `printf`, ta dùng `%d` (định dạng in số nguyên **có dấu** 32-bit `int`).
>    - Nếu không ép kiểu `(int)`: Thứ nhất, GCC bật cờ `-Wall -Werror` sẽ **báo lỗi biên dịch ngay** không cho chạy. Thứ hai, khi syscall lỗi trả về `-1`, ở dạng 64-bit không dấu nó là `18446744073709551615`; ép sang `(int)` sẽ cắt lấy 32 bit thấp và hiểu theo số bù 2 có dấu, in ra đúng `-1`!

---

<a id="bai-8"></a>
## Bài 8: Giải mã từng dòng output thực tế (Những câu thầy cực thích hỏi!)

Khi bạn chạy lệnh `$ trace 2147483647 grep hello README`, màn hình in ra chính xác 8 dòng này:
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

Thầy chỉ thẳng tay vào từng con số và hỏi: **"Giải thích cho thầy TẠI SAO ra đúng con số này?"** — Đây là đáp án 10/10 cho từng dòng:

1. **Tại sao PID là `3`?**
   - `PID 1` là tiến trình đầu tiên `/init` (do Kernel tự tạo lúc khởi động).
   - `PID 2` là chương trình Shell `sh` (do `init` tạo bằng `fork()`).
   - `PID 3` là tiến trình con đầu tiên do `sh` tạo ra bằng `fork()` để chạy lệnh `trace ...` của bạn!
2. **Tại sao có dòng `3: syscall trace -> 0`?**
   - Số `2147483647` bật cả 31 bit thấp (bao gồm luôn bit `22` của `SYS_trace`). Do dòng kiểm tra in log nằm **sau** khi `sys_trace()` chạy xong, nên ngay khi `trace` vừa tự bật công tắc số 22 cho mình, nó in ra chính mình với kết quả `0`!
3. **Tại sao `3: syscall exec -> 3` (trả về số `3` chứ không phải `0`)?**
   - Hãy mở `kernel/exec.c` dòng `131`:
     ```c
     return argc; // this ends up in a0, the first argument to main(argc, argv)
     ```
   - Khi `exec()` thành công, nó không quay về `trace.c` nữa mà nhảy thẳng vào hàm `main(int argc, char *argv[])` của `grep`. Theo quy ước RISC-V, `main` nhận `argc` ở thanh ghi `a0` và `argv` ở thanh ghi `a1`. Kernel rất thông minh: nó gán `a1 = sp` (địa chỉ mảng `argv`), rồi cho `exec()` `return argc` để hàm `syscall()` tự động chép `argc` vào `a0`!
   - Ta truyền 3 chuỗi `["grep", "hello", "README"]` → `argc = 3` → **`syscall exec -> 3`**!
4. **Tại sao `3: syscall open -> 3`?**
   - Trong Unix và `xv6`, mọi tiến trình luôn có sẵn 3 cửa vào/ra (file descriptor) mở từ trước: `0` là bàn phím (`stdin`), `1` là màn hình (`stdout`), `2` là màn hình báo lỗi (`stderr`).
   - Khi `grep` gọi `open("README", O_RDONLY)`, Kernel tìm số cửa trống nhỏ nhất chưa ai dùng → chính là số **`3`**!
5. **Tại sao `read` lại trả về `1023`, rồi `966`, rồi `70`, rồi `0` (sao không phải `1024`)?**
   - Mở `user/grep.c` dòng `8` và `18`:
     ```c
     char buf[1024];
     ...
     while((n = read(fd, buf+m, sizeof(buf)-m-1)) > 0)
     ```
   - `grep` có một cái giỏ chứa tối đa `1024` byte, nhưng lúc nào cũng **chừa 1 byte cuối cùng** để gắn ký tự kết thúc chuỗi `'\0'` (nên phải trừ `1`). File `README` dài đúng `2059` byte:
     - **Lần 1 (`m = 0`):** Yêu cầu đọc `1024 - 0 - 1 = 1023` byte → đọc đủ **`1023`** byte. Sau khi xử lý hết các dòng hoàn chỉnh có dấu xuống dòng `'\n'`, còn lẻ ra **57 byte** của dòng cuối chưa cắt xong; `grep` dời 57 byte đó về đầu giỏ (`m = 57`).
     - **Lần 2 (`m = 57`):** Chỗ trống còn lại trong giỏ là `1024 - 57 - 1 = 966` byte → đọc đủ **`966`** byte (tổng đã đọc `1023 + 966 = 1989` byte).
     - **Lần 3:** Trong file `README` chỉ còn đúng `2059 - 1989 = 70` byte cuối cùng → đọc được **`70`** byte.
     - **Lần 4:** Đã đọc chạm đáy file (EOF) → `read` trả về **`0`**, kết thúc vòng lặp `while`!
6. **Tại sao `3: syscall close -> 0`?**
   - `grep` đọc xong gọi `close(3)` để đóng file `README`, thành công trả về `0`.
7. **CÂU HỎI BẪY KINH ĐIỂN: Trong `2147483647` có bật bit `2` (`SYS_exit`), tại sao KHÔNG BAO GIỜ thấy dòng `3: syscall exit -> 0`?!**
   - Mở `kernel/sysproc.c` dòng `10–16`:
     ```c
     uint64 sys_exit(void) {
       int n;
       argint(0, &n);
       exit(n);
       return 0; // not reached (KHÔNG BAO GIỜ CHẠY TỚI ĐÂY!)
     }
     ```
   - Hàm `exit(n)` biến tiến trình thành `ZOMBIE` rồi gọi `sched()` để trả CPU cho bộ lập lịch và **rời khỏi cuộc chơi vĩnh viễn** — nó không bao giờ `return` quay ngược lại hàm `syscall()` nữa! Vì vậy đoạn `if((p->trace_mask >> num) & 1) printf(...)` nằm sau `syscalls[num]()` không bao giờ có cơ hội chạy với `exit`!

---

# TẦNG 3: MỞ NẮP CA-PÔ HỆ ĐIỀU HÀNH `xv6-riscv` (ĐỂ TINH THÔNG OS)

> Phần này giúp bạn hiểu trọn vẹn **bộ máy bên trong của cả môn Hệ Điều Hành**. Mọi thứ phức tạp đều được mổ xẻ thành ngôn ngữ đời thường!

<a id="bai-9"></a>
## Bài 9: Từ lúc bật máy (`0x80000000`) tới dấu nhắc shell — Tại sao PID của `trace` luôn là `3`?

Khi bạn gõ `make qemu`, CPU ảo RISC-V vừa bật nguồn lên chưa có hệ điều hành gì cả. Nó chạy qua đúng **4 chặng**:

```mermaid
flowchart TD
    B1["Chặng 1: kernel/entry.S (0x80000000 - Machine Mode)<br>Mỗi lõi CPU tự lấy 1 stack riêng 4KB từ stack0<br>Gọi hàm C start()"]
    B2["Chặng 2: kernel/start.c (Machine Mode → Supervisor Mode)<br>Ủy quyền mọi lỗi và ngắt (gồm ecall!) xuống S-Mode<br>Lưu số thứ tự lõi CPU (hartid) vào thanh ghi tp<br>Chạy lệnh mret để hạ xuống S-Mode và nhảy vào main()"]
    B3["Chặng 3: kernel/main.c (Supervisor Mode)<br>Khởi tạo RAM (kinit), Bộ nhớ ảo (kvminit), Bảng 64 tiến trình (procinit)<br>Tạo tiến trình User đầu tiên (userinit → PID 1)<br>Chạy vòng lặp lập lịch vô tận scheduler()"]
    B4["Chặng 4: PID 1 (init) → PID 2 (sh) → PID 3 (trace)<br>init mở console thành fd 0, 1, 2 rồi fork() ra sh (PID 2)<br>sh chờ bạn gõ lệnh, rồi fork() ra PID 3 chạy trace"]

    B1 --> B2 --> B3 --> B4
```

> **Giảng viên giải thích 3 chi tiết "đỉnh cao" trong chuỗi boot này:**
> 1. **3 Mức đặc quyền của RISC-V:** Ngoài User Mode (khách hàng) và Supervisor Mode (nhân viên ngân hàng = Kernel), RISC-V còn có **Machine Mode (M-Mode — Giám đốc ngân hàng)** ở trên cùng. `xv6` chỉ dùng M-Mode đúng vài mili-giây lúc bật máy (`entry.S` và `start.c`) để bàn giao quyền lực xuống cho S-Mode rồi không dùng nữa.
> 2. **Dòng `w_medeleg(0xffff);` trong `kernel/start.c:31` có ý nghĩa gì?**  
>    `medeleg` nghĩa là *Machine Exception Delegation* (ủy quyền xử lý ngoại lệ). Nếu không có dòng này, khi User bấm chuông `ecall`, chuông sẽ kêu lên tận phòng Giám đốc (M-Mode) chứ không kêu ở quầy nhân viên (S-Mode) — thế là toàn bộ cơ chế System Call của `xv6` tê liệt!
> 3. **Dòng `w_tp(r_mhartid());` trong `kernel/start.c:44-45` có ý nghĩa gì?**  
>    Máy tính có nhiều lõi CPU (lõi 0, lõi 1, lõi 2...). Ở M-Mode mới đọc được số thứ tự lõi (`mhartid`), xuống S-Mode thì phần cứng cấm đọc! Nên `start.c` chép sẵn số thứ tự lõi vào thanh ghi đa dụng `tp`. Nhờ vậy, về sau khi Kernel gọi `cpuid()` (`kernel/proc.c:65`) để biết *"tôi đang chạy trên lõi số mấy?"*, nó chỉ cần đọc thanh ghi `tp`!

---

<a id="bai-10"></a>
## Bài 10: Bộ nhớ ảo Sv39, Page Table & Tại sao phải có `TRAMPOLINE` và `TRAPFRAME`?

### 10.1. Tại sao cần Bộ nhớ ảo (Virtual Memory) & Page Table?
Tưởng tượng có 2 chương trình `grep` và `sh` cùng chạy một lúc, cả hai đều muốn dùng địa chỉ bộ nhớ `0x00001000`. Nếu cả hai cùng ghi thẳng vào RAM vật lý ở `0x00001000`, chúng sẽ **đè nát dữ liệu của nhau**!

Giải pháp của hệ điều hành là **Bộ nhớ ảo (Paging)**:
- Mỗi tiến trình được phát một **cuốn sổ dịch địa chỉ riêng** gọi là **Page Table** (`p->pagetable`).
- Chương trình chỉ nhìn thấy **địa chỉ ảo (VA)**; mỗi khi truy cập bộ nhớ, phần cứng CPU (MMU) tự tra cuốn sổ Page Table để đổi sang **địa chỉ vật lý (PA)** thật trong thanh RAM.
- Nhờ 2 cuốn sổ khác nhau, địa chỉ ảo `0x1000` của `grep` trỏ ra ô RAM A, còn địa chỉ ảo `0x1000` của `sh` trỏ ra ô RAM B — **cách ly 100% không bao giờ đụng nhau!**
- **Thanh ghi `satp`:** Chính là **cái tay của CPU đang cầm cuốn sổ nào**. Muốn chuyển từ User sang Kernel, CPU phải đổi `satp` từ cuốn sổ của User sang cuốn sổ của Kernel (`kernel_pagetable`).

### 10.2. Cách RISC-V Sv39 chia địa chỉ ảo (Hiểu trong 30 giây!)
`xv6` dùng chế độ **Sv39** (dùng 39 bit địa chỉ ảo, chia bộ nhớ thành từng trang **4KB = 4096 byte** = `PGSIZE`):
- Cuốn sổ Page Table không viết thành một danh sách khổng lồ (sẽ tốn hàng GB RAM!), mà chia thành **cây mục lục 3 tầng** (giống mục lục sách: Chương `L2` → Mục `L1` → Trang `L0` → Dòng `Offset`):
  - `L2` (9 bit): Chọn 1 trong 512 mục ở bảng cấp 2.
  - `L1` (9 bit): Chọn 1 trong 512 mục ở bảng cấp 1.
  - `L0` (9 bit): Chọn 1 trong 512 mục ở bảng cấp 0 → ra được một mục **PTE** (64-bit) chứa địa chỉ trang RAM vật lý + các lá cờ quyền hạn!
  - `Offset` (12 bit): Vị trí chính xác từng byte trong trang 4096 byte đó (`2^12 = 4096`).
- **5 lá cờ quyền hạn trong mỗi mục PTE (`kernel/riscv.h:360-364`):**
  - `PTE_V` (Valid): Trang này có tồn tại không? (Nếu `0` → Page Fault!).
  - `PTE_R`, `PTE_W`, `PTE_X`: Cho phép Đọc (Read), Ghi (Write), Chạy mã máy (Execute).
  - **`PTE_U` (User):** Cực quan trọng! Nếu `PTE_U = 1` thì User Mode được đụng vào; nếu `PTE_U = 0` thì **chỉ Kernel (S-Mode) mới được đụng vào**, User cố đụng là bị CPU bắn lỗi Page Fault và giết ngay!

### 10.3. Bản đồ bộ nhớ User & Bí mật của `TRAMPOLINE` và `TRAPFRAME`

Nhìn vào bản đồ không gian địa chỉ ảo của **mỗi tiến trình User** (`kernel/memlayout.h`):
```text
Đỉnh cao nhất (MAXVA = 2^38)
+---------------------------------------------------------+  <-- TRAMPOLINE (MAXVA - 4096)
| Trang TRAMPOLINE: chứa code trampoline.S (uservec,      |
| userret). Quyền: R, X (KHÔNG có PTE_U!)                 |
+---------------------------------------------------------+  <-- TRAPFRAME (TRAMPOLINE - 4096)
| Trang TRAPFRAME: "tủ giữ đồ" lưu 31 thanh ghi của User  |
| Quyền: R, W (KHÔNG có PTE_U!)                           |
+---------------------------------------------------------+
|          ... vùng trống chưa cấp phát ...               |
+---------------------------------------------------------+  <-- p->sz
| User Heap (vùng nhớ động, mở rộng bởi sbrk / malloc)    |
+---------------------------------------------------------+
| User Stack (4KB - chứa biến cục bộ của chương trình)    |
+---------------------------------------------------------+
| Guard Page (trang canh gác: PTE_U = 0 để chặn tràn stack)|
+---------------------------------------------------------+
| Mã máy (Text) + Dữ liệu (Data/BSS) của chương trình     |
+---------------------------------------------------------+  <-- Địa chỉ 0x0
```

> **Giảng viên giải đáp 2 câu hỏi "hack não" nhất về sơ đồ này:**
> 1. **Tại sao trang `TRAMPOLINE` lại phải nằm ở CÙNG MỘT ĐỊA CHỈ ẢO (`MAXVA - 4096`) trên cả bản đồ của User lẫn bản đồ của Kernel?**  
>    Hãy tưởng tượng bạn đang đi trên một **cây cầu** nối nhà A (User) sang nhà B (Kernel). Ngay lúc CPU chạy lệnh đổi bản đồ (`csrw satp, t1` trong `trampoline.S:92`), con trỏ lệnh `PC` vẫn đang bước tiếp sang câu lệnh kế tiếp trên chính cây cầu đó! Nếu tọa độ cây cầu trên bản đồ A và bản đồ B khác nhau, bước chân tiếp theo của CPU sẽ hụt xuống vực (crash ngay lập tức)! Đặt nó ở cùng một địa chỉ `TRAMPOLINE` ở cả 2 bản đồ giúp việc đổi `satp` diễn ra mượt mà không gãy mạch!
> 2. **Tại sao cả `TRAMPOLINE` lẫn `TRAPFRAME` nằm trong bản đồ của User mà lại KHÔNG có cờ `PTE_U`?**  
>    - Không có `PTE_U` để khi chương trình đang chạy ở **User Mode**, nó tuyệt đối không thể tự mở tủ `TRAPFRAME` ra sửa gian lận hay tự nhảy vào `TRAMPOLINE`.
>    - Thế lúc `ecall` xảy ra thì sao Kernel lại đọc/ghi được chúng dù đang cầm bản đồ User? Vì phần cứng đã **nâng CPU lên S-Mode NGAY KHI BẤM `ecall`** trước khi chạy dòng đầu tiên của `uservec`! Ở S-Mode, CPU được phép truy cập các trang `PTE_U = 0` một cách hợp pháp!

---

<a id="bai-11"></a>
## Bài 11: Chuyến đi khứ hồi qua `trampoline.S` và `trap.c`

Bây giờ bạn sẽ hiểu **từng bước một** chuyện gì xảy ra giữa lúc `usys.S` bấm `ecall` cho đến khi vào tới hàm `syscall()` của mình!

### 11.1. Tủ giữ đồ `struct trapframe` (288 byte ở `kernel/proc.h:43-80`)
Trong tủ `trapframe` có 2 ngăn:
- **Ngăn 1 (Offset `0` đến `32` — "Giấy chỉ đường cho nhân viên"):** Kernel ghi sẵn 5 thông tin quan trọng trước khi trả về User để lần sau khi User bấm `ecall` thì `uservec` biết đường vào nhà:
  - Offset `0`: `kernel_satp` (bản đồ bộ nhớ của Kernel)
  - Offset `8`: `kernel_sp` (ngăn xếp Kernel riêng của tiến trình này)
  - Offset `16`: `kernel_trap` (địa chỉ hàm C `usertrap()`)
  - Offset `24`: `epc` (kẹp sách đánh dấu dòng code đang chạy dở ở User)
  - Offset `32`: `kernel_hartid` (số thứ tự lõi CPU để nạp lại vào `tp`)
- **Ngăn 2 (Offset `40` đến `280` — "31 ngăn cất đồ cá nhân của User"):** Lưu trọn vẹn 31 thanh ghi đa dụng của User (`ra`, `sp`, ..., **`a0` ở offset `112`**, ..., **`a7` ở offset `168`**, ..., `t6`).

### 11.2. Chiều đi vào Kernel: `uservec` (`trampoline.S`) → `usertrap()` (`trap.c`)

Hãy theo dõi từng bước nhân viên `uservec` tiếp đón khách hàng ngay sau `ecall`:

1. **Cất tạm `a0` lên khay phụ `sscratch` (`csrw sscratch, a0`):**
   > *Tại sao phải làm trò này?* Vì muốn cất 31 thanh ghi vào tủ `TRAPFRAME`, nhân viên cần dùng 1 thanh ghi làm tay cầm giữ địa chỉ tủ (`li a0, TRAPFRAME`). Nhưng thanh ghi `a0` lại đang chứa đối số `mask = 32` của khách! Nếu ghi đè luôn lên `a0` thì mất số `32`! Nên cất tạm `a0` lên khay phụ `sscratch`, dùng `a0` để cất 30 thanh ghi kia vào tủ trước, rồi cuối cùng mới lấy từ `sscratch` cất nốt vào ngăn `112(a0)` (`trapframe->a0`).
2. **Đổi sang công cụ làm việc của Kernel:**
   - Nạp `sp` = `kernel_sp` (dùng ngăn xếp Kernel an toàn, không dùng ngăn xếp của User nữa).
   - Nạp `tp` = `kernel_hartid` (khôi phục ID lõi CPU).
   - Nạp `t0` = `usertrap`, `t1` = `kernel_satp`.
3. **Đổi bản đồ bộ nhớ & Xóa bộ nhớ đệm TLB:**
   ```asm
   sfence.vma zero, zero    # Chờ mọi lệnh lưu thanh ghi ở trên xong hẳn trên bản đồ cũ
   csrw satp, t1            # Đổi sang Kernel Page Table!
   sfence.vma zero, zero    # Xóa sạch bộ nhớ đệm dịch địa chỉ cũ (TLB) để khỏi dịch nhầm!
   jr t0                    # Nhảy thẳng vào hàm C usertrap()
   ```
   > **Giảng viên giải thích TLB & `sfence.vma`:** TLB giống như **tờ giấy nháp** CPU ghi nhớ nhanh kết quả tra bản đồ gần nhất cho đỡ chậm. Khi vừa đổi sang bản đồ mới (`csrw satp`), tờ giấy nháp vẫn còn ghi địa chỉ của bản đồ cũ! Lệnh `sfence.vma zero, zero` chính là hành động **xé bỏ tờ giấy nháp cũ** để CPU tra lại đúng trên bản đồ mới!
4. **Bên trong `usertrap()` (`kernel/trap.c:37-84`):**
   - `if((r_sstatus() & SSTATUS_SPP) != 0) panic(...)`: Kiểm tra xem trap có đúng đến từ U-Mode không (`SPP == 0`).
   - `w_stvec((uint64)kernelvec);`: Đổi địa chỉ đón bẫy sang `kernelvec` (vì từ giờ ta đang đứng trong Kernel rồi, nếu có ngắt đồng hồ hay ổ đĩa thì phải vào `kernelvec` chứ không được vào `uservec`!).
   - `p->trapframe->epc = r_sepc();`: Cất kẹp sách `sepc` vào tủ ngay lập tức.
   - `if(r_scause() == 8)`: Kiểm tra nguyên nhân bẫy — số `8` đúng là **System Call từ User Mode**!
     - **`p->trapframe->epc += 4;`**: **Dịch kẹp sách xuống dòng tiếp theo!** (Vì lệnh `ecall` dài 4 byte; không cộng 4 thì lát quay về sẽ bấm chuông `ecall` lặp vô tận!).
     - **`intr_on();`**: Bật lại ngắt (vì đã đọc xong `sepc` và `scause` an toàn rồi, bật ngắt để các syscall chạy lâu như đọc đĩa không làm đơ đồng hồ hệ thống).
     - **`syscall();`**: Gọi bộ điều phối xử lý `sys_trace()` và in log!
   - Xong xuôi, gọi **`usertrapret()`** để đưa khách hàng về.

### 11.3. Chiều quay về User: `usertrapret()` (`trap.c`) → `userret` (`trampoline.S`) → `sret`
1. `intr_off();` — Tắt ngắt tạm thời vì ta sắp đổi `stvec` về lại `uservec`. (Nếu đang ở trong Kernel mà ngắt xảy ra rồi nhảy nhầm vào `uservec` thì hệ thống sẽ vỡ ngay!).
2. `w_stvec(trampoline_uservec);` — Đặt lại chuông đón khách ở `uservec` cho lần syscall sau.
3. Điền lại ngăn 1 của tủ `trapframe`: `kernel_satp`, `kernel_sp`, `kernel_trap`, và **`kernel_hartid = r_tp()`** *(cập nhật lại ID lõi CPU phòng trường hợp tiến trình vừa bị lập lịch chuyển sang lõi CPU khác!)*.
4. Chỉnh thanh ghi `sstatus`: đặt `SPP = 0` (báo cho `sret` hạ xuống U-Mode) và `SPIE = 1` (báo cho `sret` tự bật lại ngắt khi về U-Mode).
5. `w_sepc(p->trapframe->epc);` — Cắm lại kẹp sách vào lệnh kế tiếp `ecall` (là lệnh `ret` trong `usys.S`, hoặc `main` của `grep` nếu vừa `exec()`).
6. Nhảy vào `userret(satp)` trong `trampoline.S`:
   - Đổi `satp` về bản đồ User (`sfence.vma` → `csrw satp, a0` → `sfence.vma`).
   - Mở tủ `TRAPFRAME`, trả lại 30 thanh ghi cũ cho khách, cuối cùng trả **`a0` (đã chứa giá trị trả về `0`!)**.
   - Chạy **`sret`**: CPU hạ về U-Mode và nhảy về dòng code của khách hàng!

---

<a id="bai-12"></a>
## Bài 12: Vòng đời tiến trình, `swtch.S` & Bí mật `forkret()` (Tại sao con không in `fork -> 0`?)

### 12.1. 6 trạng thái sống của một tiến trình (`kernel/proc.h:82`)

```mermaid
flowchart LR
    UNUSED["UNUSED<br>(Hồ sơ trống)"] -->|"allocproc()"| USED["USED<br>(Đang khởi tạo)"]
    USED -->|"fork() xong"| RUNNABLE["RUNNABLE<br>(Sẵn sàng chờ CPU)"]
    RUNNABLE -->|"scheduler() chọn"| RUNNING["RUNNING<br>(Đang chạy trên CPU)"]
    RUNNING -->|"Hết lượt (yield)"| RUNNABLE
    RUNNING -->|"Chờ I/O / wait (sleep)"| SLEEPING["SLEEPING<br>(Đang ngủ)"]
    SLEEPING -->|"Có dữ liệu (wakeup)"| RUNNABLE
    RUNNING -->|"exit()"| ZOMBIE["ZOMBIE<br>(Đã chết, chờ cha thu gom)"]
    ZOMBIE -->|"Cha gọi wait() → freeproc()"| UNUSED
```

### 12.2. Tại sao mỗi tiến trình có TẬN 2 chỗ lưu thanh ghi: `trapframe` và `context` (`swtch.S`)?
Đây là câu hỏi phân biệt rõ sinh viên học thuộc lòng và sinh viên hiểu sâu OS:

| Điểm so sánh | `struct trapframe` (trong `trampoline.S`) | `struct context` (trong `swtch.S`) |
| :--- | :--- | :--- |
| **Chuyển giữa ai với ai?** | **User Mode ↔ Kernel Mode** | **Luồng Kernel của Tiến trình ↔ Bộ lập lịch `scheduler()`** (cả hai đều ở Kernel Mode!) |
| **Lưu bao nhiêu thanh ghi?** | **Tất cả 31 thanh ghi** (`ra, sp, t0..t6, a0..a7, s0..s11...`) | **Chỉ 14 thanh ghi** (`ra, sp, s0..s11`) |
| **Tại sao khác nhau?** | Khi đang chạy User, ngắt đồng hồ có thể cắt ngang bất ngờ lúc User đang dùng dở `t0..t6, a0..a7`, nên phải cứu sống **toàn bộ 31 thanh ghi**. | `swtch()` được gọi như một **hàm C bình thường**. Theo luật RISC-V (ABI), các thanh ghi tạm (`t0..t6, a0..a7`) là *caller-saved* (trình biên dịch tự cất nếu cần trước khi gọi hàm), nên hàm `swtch()` chỉ cần giữ đúng 14 thanh ghi *callee-saved* (`ra, sp, s0..s11`) là đủ! |

### 12.3. Bí mật `forkret()`: Tại sao trong `trace 2 usertests forkforkfork`, tiến trình CON không in `4: syscall fork -> 0`?

Hãy xem chuyện gì xảy ra khi **tiến trình cha (PID 3)** gọi `fork()` sinh ra **tiến trình con (PID 4)**:
1. **Tiến trình cha (PID 3)** đi vào `syscall()` → gọi `sys_fork()` → `fork()`.
2. Bên trong `fork()` (`kernel/proc.c:283-331`):
   - `allocproc()` tạo ra tiến trình con `np` (PID 4) và **cài sẵn địa chỉ nhảy đầu tiên** của con là hàm **`forkret`**: `np->context.ra = (uint64)forkret;` (`proc.c:146`).
   - Copy toàn bộ bộ nhớ và `trapframe` của cha sang con, rồi sửa riêng ô kết quả của con thành `0`: `np->trapframe->a0 = 0;`.
   - Copy công tắc trace: `np->trace_mask = p->trace_mask;` (con cũng có `trace_mask = 2`).
   - Đặt `np->state = RUNNABLE;` rồi hàm `fork()` trả về **`4`** (PID của con) cho **cha**.
3. **Ở tiến trình cha (PID 3):** `fork()` quay về hàm `syscall()` → gán `p->trapframe->a0 = 4` → kiểm tra `(2 >> 1) & 1 == 1` → **Cha in ra `3: syscall fork -> 4`!**
4. **Ở tiến trình con (PID 4):** Lần đầu tiên `scheduler()` chọn PID 4 chạy, hàm `swtch()` nạp `ra = forkret` và chạy lệnh `ret` → nhảy thẳng vào hàm **`forkret()`** (`kernel/proc.c:530`):
   ```c
   void forkret(void) {
     release(&myproc()->lock);
     ...
     usertrapret();   // Nhảy thẳng về User Space luôn!
   }
   ```
   - Nhìn đường đi của con lúc mới chào đời: **`scheduler()` → `swtch()` → `forkret()` → `usertrapret()` → `sret` → User Space (với `a0 = 0`)**.
   - Con **KHÔNG HỀ ĐI QUA HÀM `syscall()`** trong lần `fork()` sinh ra chính nó! Vì vậy con **không in `4: syscall fork -> 0`**.
   - Nhưng ngay sau đó, khi PID 4 tự chạy lệnh `fork()` tiếp theo để đẻ ra PID 5, lúc đó PID 4 sẽ tự bấm `ecall` → đi qua `syscall()` → và in ra `4: syscall fork -> 5` bình thường!

---

<a id="bai-13"></a>
## Bài 13: Truyền dữ liệu User ↔ Kernel & Đồng bộ đa lõi (Spinlock)

### 13.1. Tại sao Kernel không được đọc trực tiếp con trỏ từ User?
Nếu User gọi `open(path, O_RDONLY)` và truyền con trỏ `path = 0x1000`:
- Kernel đang cầm **Kernel Page Table**, còn địa chỉ `0x1000` là địa chỉ trên **User Page Table**! Nếu Kernel đọc thẳng `*path` sẽ đọc nhầm rác hoặc sập Kernel!
- Hơn nữa, kẻ gian có thể truyền `path = 0x80000000` (địa chỉ bí mật của Kernel) để lừa Kernel in ra!

Do đó `xv6` bắt buộc dùng các hàm trung gian an toàn:
- **`argint(n, &val)`** (`kernel/syscall.c:57`): Dùng khi tham số là số nguyên 32-bit nằm ngay trong thanh ghi `a0..a5` (như **`sys_trace()`** đọc `mask` bằng `argint(0, &mask)`).
- **`argaddr(n, &addr)`** (`kernel/syscall.c:66`): Đọc một con trỏ 64-bit từ thanh ghi `a0..a5`.
- **`copyin()` / `copyout()` / `copyinstr()`** (`kernel/vm.c:387-487`): Tự tra sổ User Page Table bằng `walkaddr()`, kiểm tra nghiêm ngặt xem trang đó có tồn tại (`PTE_V`) và có thuộc về User (`PTE_U`) không (riêng `copyout` còn kiểm tra quyền ghi `PTE_W` để cấm ghi đè code User!), rồi mới copy an toàn.
- *Tại sao `sys_trace()` không cần dùng `copyin`/`copyout`?* Vì tham số `mask` chỉ là một số nguyên `int` nằm sẵn trong thanh ghi `a0`, không phải con trỏ tới vùng nhớ User!

### 13.2. Spinlock (Khóa quay) & Tại sao `trace_mask` không cần khóa?
Máy tính có nhiều lõi CPU chạy song song. Nếu 2 lõi CPU cùng sửa chung một biến (ví dụ `nextpid` hay bảng tiến trình `proc[]`), dữ liệu sẽ bị sai lệch (Race Condition).

`xv6` giải quyết bằng **Spinlock** (`kernel/spinlock.c`) — giống như **một chiếc chìa khóa phòng duy nhất**:
- **`acquire(&lk)` (Lấy khóa):**
  1. Gọi `push_off()` để **tắt ngắt** trên lõi CPU này. *(Tại sao? Để tránh **tự khóa chết mình (Self-Deadlock)**: đang cầm chìa khóa mà bị ngắt cắt ngang, rồi hàm xử lý ngắt lại đòi đúng chiếc chìa khóa đó → đứng đợi chính mình tới vô tận!)*
  2. Chạy vòng lặp `while(__sync_lock_test_and_set(&lk->locked, 1) != 0);` — dịch ra lệnh phần cứng RISC-V **`amoswap.w.aq`** (đọc và đặt khóa thành `1` trong đúng **1 bước không thể bị xen ngang**). Ai lấy được `0` thì vào phòng; ai thấy `1` thì đứng quay (spin) chờ ở cửa.
  3. Gọi `__sync_synchronize()` (lệnh **`fence`**) để cấm CPU tự ý đảo thứ tự thực hiện lệnh đọc/ghi trước và sau khi lấy khóa.
- **`release(&lk)` (Trả khóa):** Gọi `__sync_synchronize()`, thả `lk->locked = 0` nguyên tử, rồi gọi `pop_off()` để khôi phục trạng thái ngắt ban đầu.
- **Tại sao dùng cặp `push_off()` / `pop_off()` thay vì `intr_off()` / `intr_on()` thẳng?**  
  Vì một hàm có thể lấy **2 khóa lồng nhau** (lấy khóa A → lấy khóa B → trả khóa B → trả khóa A). `push_off()` đếm số tầng lồng nhau vào biến `mycpu()->noff`; `pop_off()` chỉ bật lại ngắt khi đã trả hết khóa (`noff == 0`) và trước đó ngắt vốn đang bật (`intena == 1`)!

> **Chứng minh 10 điểm: Tại sao đọc/ghi `p->trace_mask` KHÔNG cần `acquire(&p->lock)`?**
> 1. Khi tiến trình đang chạy trong `sys_trace()` hoặc `syscall()`, một tiến trình tại một thời điểm chỉ chạy trên **duy nhất 1 lõi CPU**, và không tiến trình nào khác đụng tới `trace_mask` của nó.
> 2. Lúc tạo mới (`allocproc`) và lúc xóa (`freeproc`), khóa `p->lock` vốn **đang được giữ sẵn** trước khi gán `p->trace_mask = 0`.
> 3. Lúc nhân bản (`fork`), tiến trình cha `p` đang chạy (không ai sửa `p->trace_mask`), còn tiến trình con `np` mới tạo đang có trạng thái `USED` (bộ lập lịch chưa thấy nó) và `np->lock` đang được giữ sẵn cho tới khi dòng `np->trace_mask = p->trace_mask;` chạy xong.  
> ⇒ **An toàn tuyệt đối trên hệ thống đa lõi, không hề có Race Condition!**

> **Còn lúc in log bằng `printf` trong `syscall()` thì sao? 2 lõi CPU cùng in có bị trộn chữ vào nhau không?**  
> **Không!** Hàm `printf` của Kernel (`kernel/printf.c:71-72`) tự động lấy khóa `acquire(&pr.lock)` trước khi in cả chuỗi `"%d: syscall %s -> %d\n"` và `release(&pr.lock)` khi in xong. Nên từng dòng log luôn nguyên vẹn, không bị chữ của PID 3 xen vào giữa chữ của PID 4!

---

# TẦNG 4: TỪ ĐIỂN TRA CỨU NHANH & 35 CÂU HỎI VẤN ĐÁP THỰC CHIẾN

<a id="bai-14"></a>
## Bài 14: Từ điển tra cứu nhanh (Biến này, Hàm này, Macro này ở đâu ra?)

### 14.1. Bảng Biến, Kiểu dữ liệu & Trường Struct

| Tên | Kiểu dữ liệu | Khai báo tại (File : Dòng) | Giải thích ngắn gọn dễ nhớ |
| :--- | :--- | :--- | :--- |
| `uint64` | `unsigned long` (8 byte) | `kernel/types.h:8` | Số nguyên không dấu 64-bit, đúng độ rộng thanh ghi RISC-V |
| `proc[NPROC]` | `struct proc[64]` | `kernel/proc.c:11` | Bảng chứa tối đa 64 hồ sơ tiến trình của toàn máy |
| `cpus[NCPU]` | `struct cpu[8]` | `kernel/proc.c:9` | Mảng lưu tiến trình đang chạy (`c->proc`) trên từng lõi CPU |
| `p->trace_mask` | `int` (4 byte) | `kernel/proc.h:107` | Bảng 32 công tắc bit lưu các syscall đang theo dõi |
| `p->pid` | `int` | `kernel/proc.h:93` | Số căn cước (Process ID) của tiến trình |
| `p->name` | `char[16]` | `kernel/proc.h:106` | Tên chương trình đang chạy (dùng để debug) |
| `p->state` | `enum procstate` | `kernel/proc.h:89` | 1 trong 6 trạng thái sống: `UNUSED` đến `ZOMBIE` |
| `p->trapframe` | `struct trapframe *` | `kernel/proc.h:102` | Trỏ tới trang tủ giữ 31 thanh ghi User khi vào Kernel |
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

### 14.2. Bảng Hàm & Macro cốt lõi

| Tên Hàm / Macro | Định nghĩa tại (File : Dòng) | Làm việc gì? | Ai gọi nó? |
| :--- | :--- | :--- | :--- |
| `SYS_trace` (`22`) | `kernel/syscall.h:23` | Mã số định danh của system call `trace` | `user/usys.S`, `kernel/syscall.c` |
| `NELEM(x)` | `kernel/defs.h:189` | Đếm số phần tử của mảng tĩnh (`sizeof(x)/sizeof(x[0])` = `23`) | `syscall()` (`syscall.c:165`) |
| `NPROC` (`64`), `MAXARG` (`32`), `NOFILE` (`16`) | `kernel/param.h:1,3,8` | Giới hạn số tiến trình, đối số `exec`, số file mở | `proc.c`, `trace.c`, `exec.c` |
| `trace(int)` | `user/user.h:25` + `user/usys.S` | Stub Assembly nạp `a7 = 22`, gọi `ecall`, rồi `ret` | `user/trace.c:17` |
| `atoi(const char *)` | `user/ulib.c:99` | Đổi chuỗi số (như `"32"`) thành số nguyên `int` (`32`) | `user/trace.c:17` |
| `uservec` / `userret` | `kernel/trampoline.S:22,101` | Cất/trả 31 thanh ghi User, đổi `satp`, xóa TLB (`sfence.vma`) | Phần cứng / `usertrapret()` |
| `usertrap()` / `usertrapret()` | `kernel/trap.c:37,90` | Đón trap từ User (`scause==8`, `epc+=4`, gọi `syscall()`), chuẩn bị về User | `uservec` / `usertrap()`, `forkret()` |
| `syscall()` | `kernel/syscall.c:159` | Đọc `a7`, gọi `syscalls[num]()`, lưu `a0`, kiểm tra `trace_mask` để `printf` | `usertrap()` (`trap.c:67`) |
| `sys_trace()` | `kernel/sysproc.c:96` | Đọc `mask` qua `argint(0, &mask)`, gán `myproc()->trace_mask = mask`, trả `0` | `syscall()` qua `syscalls[22]()` |
| `argint()` / `argraw()` | `kernel/syscall.c:57,34` | Lấy tham số thứ `n` (`0..5`) từ `myproc()->trapframe->a0..a5` | `sys_trace()` và các `sys_*` |
| `myproc()` / `mycpu()` / `cpuid()` | `kernel/proc.c:83,74,65` | Tắt ngắt (`push_off`), đọc `tp` lấy lõi CPU → lấy `c->proc`, rồi `pop_off` | Toàn bộ Kernel |
| `allocproc()` / `freeproc()` | `kernel/proc.c:110,158` | Cấp phát & thu hồi hồ sơ tiến trình, đặt `trace_mask = 0` | `fork()`, `userinit()`, `wait()` |
| `fork()` | `kernel/proc.c:283` | Nhân bản tiến trình, đặt `np->trapframe->a0 = 0`, copy `trace_mask` | `sys_fork()` |
| `exec()` | `kernel/exec.c:23` | Nạp chương trình ELF mới, giữ nguyên `struct proc`, trả về `argc` | `sys_exec()` |
| `forkret()` | `kernel/proc.c:530` | Cửa xuất phát của con `fork()`: nhả `p->lock`, gọi thẳng `usertrapret()` | `swtch()` (từ `scheduler()`) |
| `acquire()` / `release()` | `kernel/spinlock.c:22,47` | Lấy/trả khóa quay bằng `amoswap`, kèm `push_off`/`pop_off` và `fence` | Toàn bộ Kernel |

---

<a id="bai-15"></a>
## Bài 15: Ngân hàng 35 Câu hỏi Vấn đáp (Từ Cơ bản đến Câu hỏi Bẫy khó nhất)

### Nhóm 1: Kiến trúc & Cơ chế System Call (Câu 1 – 12)

**Câu 1: System Call là gì? Khác gì lời gọi hàm (Function Call) bình thường?**
> - **Function Call:** Chạy hoàn toàn trong cùng không gian User Mode (như `atoi()`), chỉ cần lệnh nhảy `call` trên User Stack.
> - **System Call:** Là cánh cửa duy nhất cho phép User Mode nhờ Kernel (S-Mode) làm hộ việc đặc quyền (đọc file, tạo tiến trình, sửa `struct proc`). Bắt buộc phải chạy lệnh phần cứng `ecall` để nâng quyền, đổi bảng phân trang và nhảy vào điểm đón an toàn của Kernel.

**Câu 2: Lệnh `ecall` làm những việc gì ở mức phần cứng?**
> Làm nguyên tử 4 việc: (1) Lưu địa chỉ lệnh `ecall` vào `sepc`; (2) Lưu mode cũ (User = 0) vào `sstatus.SPP`, cất cờ ngắt vào `SPIE` rồi tắt ngắt (`SIE = 0`); (3) Ghi nguyên nhân `scause = 8` (ecall từ U-Mode); (4) Nâng quyền lên S-Mode và nhảy tới địa chỉ trong `stvec` (`uservec`).

**Câu 3: Tại sao phải có `p->trapframe->epc += 4` trong `usertrap()`?**
> Vì `sepc` đang cắm ngay tại lệnh `ecall` (mỗi lệnh RISC-V dài 4 byte). Nếu không cộng 4, khi `sret` quay về User Space, CPU sẽ chạy lại đúng lệnh `ecall` cũ và lặp vô tận. Cộng 4 để nhảy sang lệnh kế tiếp là `ret` trong `user/usys.S`.

**Câu 4: Tại sao `TRAMPOLINE` phải map ở cùng một địa chỉ ảo trong cả User Page Table và Kernel Page Table?**
> Vì `uservec` chạy lệnh đổi bảng phân trang (`csrw satp, t1`) ngay khi đang đứng trên trang `TRAMPOLINE`. Nếu trang này nằm ở 2 địa chỉ ảo khác nhau giữa 2 bảng phân trang, ngay lệnh kế tiếp sau `csrw satp`, CPU sẽ đọc nhầm địa chỉ và crash (Page Fault).

**Câu 5: Tại sao `TRAMPOLINE` và `TRAPFRAME` trong User Page Table không bật cờ `PTE_U`?**
> Để cấm chương trình User tự ý đọc/sửa `trapframe` hay nhảy vào `trampoline` khi đang ở U-Mode. Khi `ecall` xảy ra, phần cứng đã nâng CPU lên S-Mode trước khi chạy `uservec`, nên Kernel hoàn toàn truy cập được chúng một cách an toàn.

**Câu 6: Tại sao trong `trampoline.S` phải dùng thanh ghi `sscratch` để lưu `a0`?**
> Vì `uservec` cần mượn thanh ghi `a0` để nạp địa chỉ `TRAPFRAME` làm địa chỉ gốc lưu 30 thanh ghi khác. Nếu ghi đè `a0` ngay sẽ mất đối số đầu tiên của User (như `mask = 32`). Nên nó cất tạm `a0` vào `sscratch`, lưu xong 30 thanh ghi kia rồi mới lấy từ `sscratch` lưu vào `trapframe->a0` (offset 112).

**Câu 7: Lệnh `sfence.vma zero, zero` làm gì? Tại sao lại có 2 lệnh kẹp trước và sau `csrw satp`?**
> `sfence.vma` xóa sạch bộ nhớ đệm dịch địa chỉ TLB. Lệnh trước `csrw satp` đảm bảo mọi lệnh đọc/ghi trước đó hoàn tất trên bảng phân trang cũ; lệnh sau `csrw satp` xóa sạch bản dịch cũ còn sót trong TLB để tránh CPU dùng nhầm ánh xạ của bảng phân trang trước.

**Câu 8: Tại sao `user/usys.pl` lại tồn tại? Sao không viết thẳng hàm `trace` bằng C?**
> Ngôn ngữ C chuẩn không có lệnh nạp trực tiếp hằng số vào thanh ghi `a7` và gọi lệnh phần cứng `ecall`. `usys.pl` là script Perl tự động sinh ra 22 đoạn stub Assembly giống hệt nhau trong `user/usys.S` lúc chạy `make`, tránh viết tay lặp lại dễ sai sót.

**Câu 9: Trong `user/usys.S`, hàm `trace:` chỉ có `li a7, SYS_trace; ecall; ret` — không thấy nạp `mask` vào `a0`, vậy `mask` ở đâu ra?**
> Theo chuẩn gọi hàm RISC-V (Calling Convention), khi trình biên dịch dịch lời gọi `trace(atoi(argv[1]))` trong `user/trace.c`, nó đã tự động nạp tham số đầu tiên vào thanh ghi `a0` trước khi nhảy vào `trace:` trong `usys.S`.

**Câu 10: Tại sao hàm `sys_trace()` lại có dạng `uint64 sys_trace(void)` không nhận tham số gì?**
> Vì cả 22 hàm xử lý syscall đều được gọi thông qua cùng một mảng con trỏ hàm `static uint64 (*syscalls[])(void)`, nên phải chung một kiểu khuôn mẫu. Tham số từ User đã nằm sẵn trong `p->trapframe->a0..a5`, nên `sys_trace()` tự lấy ra bằng `argint(0, &mask)`.

**Câu 11: Tại sao `sys_trace()` dùng `argint()` mà không cần dùng `copyin()` hay `copyout()`?**
> Vì `mask` là một số nguyên `int` đơn giản, truyền trực tiếp qua thanh ghi CPU `a0`, không phải con trỏ trỏ vào bộ nhớ User. Chỉ các syscall nhận con trỏ chuỗi hoặc struct (như `open`, `exec`, `fstat`) mới cần `copyin`/`copyout` để copy dữ liệu an toàn qua User Page Table.

**Câu 12: Phân biệt `struct trapframe` và `struct context`?**
> `trapframe` lưu **31 thanh ghi** khi chuyển **User Mode ↔ Kernel Mode** (vì ngắt có thể cắt ngang bất ngờ). `context` (dùng trong `swtch.S`) chỉ lưu **14 thanh ghi callee-saved** (`ra, sp, s0..s11`) khi chuyển **Kernel Thread ↔ Scheduler** qua lời gọi hàm C tường minh.

---

### Nhóm 2: Soi Code từng dòng trong Đồ án 0 (Câu 13 – 24)

**Câu 13: Nhóm đã sửa bao nhiêu file? Tại sao `user/trace.c` không có trong file `.patch`?**
> Nhóm sửa đúng **8 file**: `kernel/syscall.h`, `user/user.h`, `user/usys.pl`, `Makefile`, `kernel/proc.h`, `kernel/proc.c`, `kernel/sysproc.c`, `kernel/syscall.c`. File `user/trace.c` không có trong `.patch` vì nhánh `origin/syscall` của `xv6-labs-2024` đã cung cấp sẵn file này; nhóm chỉ cần thêm `$U/_trace\` vào `UPROGS` trong `Makefile`.

**Câu 14: Tại sao lại thêm `int trace_mask` vào `struct proc` mà không dùng biến toàn cục?**
> Vì đề bài yêu cầu tính năng trace chỉ tác động lên tiến trình gọi nó và các tiến trình con của nó, không ảnh hưởng các tiến trình khác. Mỗi tiến trình có riêng một `struct proc`, nên lưu vào đây đảm bảo hoàn toàn độc lập.

**Câu 15: Tại sao phải gán `p->trace_mask = 0` trong cả `allocproc()` lẫn `freeproc()`?**
> `allocproc()` đảm bảo mọi tiến trình mới tạo mặc định không bị trace. `freeproc()` dọn sạch trạng thái cũ trước khi trả ô nhớ về `UNUSED` (lập trình phòng thủ giống cách `xv6` xóa `pid`, `killed`, `xstate`).

**Câu 16: Tại sao phải thêm `np->trace_mask = p->trace_mask` trong `fork()`? Quên thì sao?**
> `fork()` gọi `allocproc()` để tạo tiến trình con `np`, mà `allocproc()` vừa gán `np->trace_mask = 0`. Nếu không chép từ cha `p` sang con `np`, tiến trình con sẽ không được trace và bài test `trace 2 usertests forkforkfork` sẽ fail.

**Câu 17: Tại sao không cần sửa gì trong `kernel/exec.c` mà sau khi `trace.c` gọi `exec("grep", ...)` thì `trace_mask` vẫn còn nguyên?**
> Vì `exec()` chỉ thay thế bộ nhớ User (`pagetable`, `sz`, `epc`, `sp`) và `name`, còn `struct proc` và PID vẫn là chính tiến trình đó nên `p->trace_mask` được giữ nguyên tự nhiên.

**Câu 18: Giải thích câu lệnh `if((p->trace_mask >> num) & 1)`?**
> Dịch phải `trace_mask` đi `num` bit để đưa bit đại diện cho syscall `num` về vị trí bit `0` (ngoài cùng bên phải), sau đó AND với `1` để chỉ giữ lại đúng bit đó. Nếu kết quả bằng `1` thì syscall này đang được bật trace → in log; bằng `0` thì bỏ qua.

**Câu 19: Tại sao trong `kernel/syscall.c:170` phải ép kiểu `(int)p->trapframe->a0`?**
> Trường `a0` có kiểu `uint64` (64-bit không dấu), còn định dạng in là `%d` (`int` 32-bit có dấu). Không ép kiểu thì GCC với `-Wall -Werror` sẽ báo lỗi không biên dịch được; đồng thời ép sang `(int)` giúp in đúng số âm `-1` khi syscall thất bại (như `fork -> -1`).

**Câu 20: `NELEM(syscalls)` là gì, khai báo ở đâu, giá trị bằng mấy?**
> Khai báo ở `kernel/defs.h:189`: `#define NELEM(x) (sizeof(x)/sizeof((x)[0]))`. Vì `SYS_trace = 22`, mảng có 23 phần tử (`0..22`) nên `NELEM(syscalls)` bằng `23`. Dùng để chặn truy cập vượt mảng nếu `a7` chứa số hiệu không hợp lệ.

**Câu 21: Tại sao `myproc()` phải gọi `push_off()` rồi mới `pop_off()`?**
> `push_off()` tắt ngắt tạm thời để ngăn timer interrupt chuyển tiến trình sang lõi CPU khác giữa lúc đang đọc `cpuid()` và truy cập `cpus[id].proc`, tránh đọc nhầm tiến trình của lõi CPU khác.

**Câu 22: Tại sao truy cập `p->trace_mask` không cần gọi `acquire(&p->lock)`?**
> Vì `trace_mask` thuộc nhóm dữ liệu riêng tư của tiến trình (`kernel/proc.h:98`). Khi chạy `sys_trace()` hoặc `syscall()`, chỉ duy nhất tiến trình đó trên 1 CPU tự đọc/ghi `trace_mask`. Còn lúc `allocproc()`, `freeproc()`, `fork()`, khóa `p->lock` (hoặc `np->lock`) vốn đang được giữ sẵn trước khi tiến trình con chuyển sang `RUNNABLE`.

**Câu 23: Kernel `printf` trong `syscall.c` có giống User `printf` trong `trace.c` không? 2 lõi CPU cùng in log có bị trộn chữ không?**
> Hoàn toàn khác nhau: User `printf` (`user/printf.c`) gọi syscall `write(1, ...)`, còn Kernel `printf` (`kernel/printf.c`) ghi thẳng ra UART0. Không bị trộn chữ trong cùng 1 dòng vì Kernel `printf` giữ spinlock `pr.lock` xuyên suốt cả lần in.

**Câu 24: File `.patch` dùng để làm gì và tại sao phải `make clean` trước khi nén nộp bài?**
> File `.patch` (sinh từ `git diff`) chỉ lưu đúng những dòng thêm/xóa so với mã nguồn gốc, giúp giảng viên kiểm tra nhanh và chấm tự động bằng `git apply`. Lệnh `make clean` xóa hết file biên dịch tạm (`.o`, `.asm`, `usys.S`, `kernel`, `fs.img`) để file nộp gọn nhẹ và biên dịch lại sạch từ đầu khi chấm.

---

### Nhóm 3: Câu hỏi Bẫy, Phân tích sâu & "Giả sử sửa code thì sao?" (Câu 25 – 35)

**Câu 25 (BẪY #1): Tại sao `trace 2147483647 grep hello README` bật bit `SYS_exit` nhưng KHÔNG in `syscall exit`?**
> Vì `sys_exit()` gọi `exit(n)` → chuyển tiến trình sang `ZOMBIE` → gọi `sched()` rời CPU vĩnh viễn, **không bao giờ `return` về hàm `syscall()`**. Do dòng `printf` nằm sau `syscalls[num]()`, nên nó không bao giờ được chạy với `exit`.

**Câu 26 (BẪY #2): Tại sao trong `trace 2 usertests forkforkfork`, tiến trình con có kế thừa `trace_mask = 2` nhưng KHÔNG in `4: syscall fork -> 0`?**
> Vì lần chạy đầu tiên của tiến trình con đi theo đường `scheduler() → swtch() → forkret() → usertrapret() → sret` (nhận `a0 = 0` và về thẳng User Space), **bỏ qua hoàn toàn hàm `syscall()`**. Con chỉ in log từ các syscall do chính nó tự bấm `ecall` sau đó.

**Câu 27 (BẪY #3): Tại sao `syscall exec -> 3` thay vì `-> 0`?**
> Trong `kernel/exec.c:131`, `exec()` trả về `argc` (= `3` cho `["grep", "hello", "README"]`) để `syscall()` lưu vào `p->trapframe->a0` làm tham số đầu tiên `argc` cho hàm `main(argc, argv)` của `grep`.

**Câu 28 (BẪY #4): Tại sao `syscall open -> 3`?**
> Vì tiến trình `init` (`user/init.c:19-24`) đã mở `console` cho `fd 0, 1, 2` (stdin, stdout, stderr) và truyền thừa qua `sh` → `trace` → `grep`. Nên số `fd` trống nhỏ nhất tiếp theo là `3`.

**Câu 29 (BẪY #5): Tại sao `grep hello README` gọi `read` trả về chính xác `1023`, `966`, `70`, `0`?**
> `user/grep.c:8,18` có `char buf[1024]` và đọc `sizeof(buf) - m - 1` (chừa 1 byte cho `'\0'`). Lần 1 (`m=0`) đọc `1023` byte, còn dư `57` byte dòng dở dang dời lên đầu `buf` (`m=57`); lần 2 đọc `1024 - 57 - 1 = 966` byte; lần 3 đọc nốt `70` byte cuối của file `README` (`2059` byte); lần 4 chạm cuối file trả `0`.

**Câu 30 (GIẢ SỬ #1): Nếu đưa `if((p->trace_mask >> num) & 1) printf(...)` lên TRƯỚC `p->trapframe->a0 = syscalls[num]()` thì chuyện gì xảy ra?**
> Sai nặng 3 chỗ: (1) In nhầm đối số `a0` thay vì giá trị trả về; (2) `trace(2147483647)` không tự in được chính nó vì lúc đó `trace_mask` vẫn còn bằng `0`; (3) `exit` lại bị in ra trước khi thoát.

**Câu 31 (GIẢ SỬ #2): Nếu tiến trình gọi `trace(32)`, lát sau lại gọi `trace(128)`, rồi gọi `trace(0)` thì sao?**
> Vì `sys_trace()` dùng phép gán đè `myproc()->trace_mask = mask;`, nên sau `trace(128)` chỉ còn trace `exec` (bỏ `read`), và sau `trace(0)` thì tắt hoàn toàn việc trace.

**Câu 32 (GIẢ SỬ #3): Nếu tiến trình tự nạp `a7 = 99` hoặc `a7 = 0` rồi gọi `ecall` thì Kernel có bị sập (panic) không?**
> Không! Dòng `if(num > 0 && num < NELEM(syscalls) && syscalls[num])` chặn lại ngay, nhảy vào `else` in `unknown sys call` và đặt `a0 = -1`.

**Câu 33 (GIẢ SỬ #4): Tại sao không thể tách làm 2 lệnh riêng `$ trace 32` rồi mới gõ `$ grep hello README`?**
> Vì khi gõ `$ trace 32` riêng, Shell (`PID 2`) `fork()` ra `PID 3`, `PID 3` đặt `trace_mask = 32` cho chính nó rồi thoát chết luôn; Shell (`PID 2`) vẫn có `trace_mask = 0`. Lệnh `$ grep ...` tiếp theo chạy trên một `PID 4` mới sinh từ Shell nên `trace_mask = 0`, không bị trace! Phải gọi `trace()` rồi `exec()` trên **cùng một tiến trình `PID 3`**.

**Câu 34 (MỞ RỘNG #1): Nếu thầy muốn in thêm ĐỐI SỐ ĐẦU TIÊN của syscall (ví dụ `3: syscall read(3) -> 1023`), phải sửa ở đâu?**
> **Cẩn thận bẫy:** Dòng `p->trapframe->a0 = syscalls[num]();` sẽ **ghi đè mất** đối số đầu tiên trong `a0`! Vì vậy bắt buộc phải lưu lại `uint64 arg0 = p->trapframe->a0;` **TRƯỚC** khi gọi `syscalls[num]()`, rồi sau khi chạy xong mới in cả `arg0` và `(int)p->trapframe->a0`.

**Câu 35 (MỞ RỘNG #2): Nếu thầy muốn in cả `syscall exit` khi bit `SYS_exit` bật thì sửa ở đâu?**
> Vì `sys_exit()` không bao giờ return về `syscall()`, ta phải kiểm tra `if((p->trace_mask >> SYS_exit) & 1)` và gọi `printf("%d: syscall exit -> %d\n", p->pid, n);` ngay trong `sys_exit()` trước khi gọi `exit(n)` (hoặc xử lý trường hợp `num == SYS_exit` ngay trước khi gọi `syscalls[num]()`).

---

## TÓM TẮT 60 GIÂY TRƯỚC KHI VÀO PHÒNG VẤN ĐÁP

1. **8 file đã sửa:** `syscall.h`, `user.h`, `usys.pl`, `Makefile`, `proc.h`, `proc.c` (`allocproc`, `freeproc`, `fork`), `sysproc.c` (`sys_trace`), `syscall.c` (`syscalls[]`, `syscall_names[]`, `syscall()`). *(File `user/trace.c` có sẵn ở nhánh `syscall`.)*
2. **Luồng 10 bước:** `trace.c` → `usys.S` (`a7 = 22`, `ecall`) → `trampoline.S` (`uservec`: cất 31 reg, đổi `satp`) → `trap.c` (`usertrap`: `scause == 8`, `epc += 4`) → `syscall.c` → `sysproc.c` (`argint(0, &mask)`, `myproc()->trace_mask = mask`) → `syscall.c` (`(p->trace_mask >> num) & 1`, `(int)p->trapframe->a0`) → `usertrapret` → `userret` (`sret`).
3. **5 câu bẫy tủ:**
   - `exec -> 3` vì `exec()` trả về `argc` để làm tham số đầu cho `main(argc, argv)`.
   - `open -> 3` vì `fd 0, 1, 2` đã mở sẵn cho `console`.
   - `read -> 1023, 966, 70, 0` vì `buf[1024]` chừa 1 byte cho `'\0'` và `57` byte dư dòng.
   - `exit` không bao giờ in vì gọi `sched()` không return về `syscall()`.
   - Tiến trình con không in `fork -> 0` vì đi qua `forkret() → usertrapret()`, bỏ qua `syscall()`.
