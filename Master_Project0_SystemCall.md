# ĐẠI CẨM NANG TINH THÔNG HỆ ĐIỀU HÀNH & MASTER 100% ĐỒ ÁN 0: SYSTEM CALL TRACING (`xv6-riscv`)

> **Mục tiêu:** Đây không chỉ là tài liệu học thuộc để qua môn, mà là một bản giải phẫu toàn diện hệ điều hành **xv6-riscv** xoay quanh **Đồ án 0 (System Call `trace`)** — từ lúc CPU RISC-V vừa bật nguồn ở địa chỉ vật lý `0x80000000`, qua bộ nhớ ảo Sv39, cơ chế Trap/Trampoline, chuyển ngữ cảnh `swtch`, đồng bộ đa lõi Spinlock, đến từng thanh ghi, từng biến, từng dòng code trong `.patch`. Đọc hiểu trọn vẹn tài liệu này, bạn không chỉ đạt **10/10 vấn đáp Đồ án 0** mà còn nắm vững nền tảng cốt lõi của cả môn Hệ Điều Hành.
>
> **Nhóm thực hiện:** Nhóm 4 (`24120070` – Vương Hữu Khang, `24120089` – Tạ Quang Mạnh, `24120122` – Phan Hữu Trọng Phúc)  
> **Mã nguồn chuẩn:** `xv6-labs-2024` (nhánh `origin/syscall`, kiến trúc `rv64g`, chạy trên QEMU `virt`).

---

## MỤC LỤC TỔNG THỂ

- **PHẦN I: BỨC TRANH TOÀN CẢNH `xv6-riscv` — TỪ BẬT NGUỒN TỚI DẤU NHẮC `$`**
  1. [Chuỗi khởi động từ phần cứng tới Kernel (`entry.S` $\rightarrow$ `start.c` $\rightarrow$ `main.c`)](#1-chuỗi-khởi-động-từ-phần-cứng-tới-kernel)
  2. [Từ Kernel tới Tiến trình User đầu tiên & Shell (`init` PID 1 $\rightarrow$ `sh` PID 2 $\rightarrow$ `trace` PID 3)](#2-từ-kernel-tới-tiến-trình-user-đầu-tiên--shell)
- **PHẦN II: KIẾN TRÚC PHẦN CỨNG RISC-V 64-BIT & BỘ NHỚ ẢO Sv39**
  3. [3 Mức đặc quyền, 32 Thanh ghi ABI & Toàn bộ CSRs quan trọng](#3-3-mức-đặc-quyền-32-thanh-ghi-abi--toàn-bộ-csrs-quan-trọng)
  4. [Bộ nhớ ảo Sv39 (3-Level Page Table, PTE, `satp`, TLB & `sfence.vma`)](#4-bộ-nhớ-ảo-sv39-3-level-page-table-pte-satp-tlb--sfencevma)
  5. [Bản đồ Bộ nhớ Kernel vs User & Giải phẫu 288 byte `struct trapframe`](#5-bản-đồ-bộ-nhớ-kernel-vs-user--giải-phẫu-288-byte-struct-trapframe)
- **PHẦN III: TRÁI TIM KERNEL — TRAP, CONTEXT SWITCH & ĐỒNG BỘ HÓA (SMP)**
  6. [Giải phẫu từng lệnh `trampoline.S` (`uservec`, `userret`) & `trap.c` (`usertrap`, `usertrapret`)](#6-giải-phẫu-từng-lệnh-trampolines--trapc)
  7. [Vòng đời Tiến trình, Lập lịch (`scheduler`), `swtch.S` & Bí mật của `forkret()`](#7-vòng-đời-tiến-trình-lập-lịch-swtchs--bí-mật-của-forkret)
  8. [Truyền dữ liệu qua ranh giới User/Kernel (`argint`, `copyin`, `copyout`, `copyinstr`)](#8-truyền-dữ-liệu-qua-ranh-giới-userkernel)
  9. [Đồng bộ hóa đa lõi (Spinlock, `amoswap`, `push_off`/`pop_off`, Lock Ordering & Kernel `printf`)](#9-đồng-bộ-hóa-đa-lõi-spinlock-locking-rules--kernel-printf)
- **PHẦN IV: CHUYÊN SÂU ĐỒ ÁN 0 — SYSTEM CALL TRACING (`trace`)**
  10. [Phạm vi 8 file trong `.patch`, sự thật về `user/trace.c` & đối chiếu Báo cáo PDF](#10-phạm-vi-8-file-trong-patch-sự-thật-về-usertracec--đối-chiếu-báo-cáo-pdf)
  11. [Toán học Bitmask, Bảng 22 System Call & Giải mã toàn bộ Test Case](#11-toán-học-bitmask-bảng-22-system-call--giải-mã-toàn-bộ-test-case)
  12. [Trace End-to-End từng bước cho 3 kịch bản kinh điển (`32`, `2147483647`, `forkforkfork`)](#12-trace-end-to-end-từng-bước-cho-3-kịch-bản-kinh-điển)
  13. [Giải phẫu TỪNG DÒNG CODE của cả 9 file (8 file sửa + `user/trace.c`)](#13-giải-phẫu-từng-dòng-code-của-cả-9-file)
  14. [Quy trình Build, Compile, Link (`Makefile`, `usys.pl`, `kernel.ld`, `mkfs`) & Git Patch](#14-quy-trình-build-compile-link--git-patch)
- **PHẦN V: TỪ ĐIỂN BÁCH KHOA (MỌI BIẾN, STRUCT, HÀM, MACRO TỚI TỪ ĐÂU?)**
  15. [Bảng tra cứu toàn bộ Biến, Kiểu dữ liệu & Trường Struct](#15-bảng-tra-cứu-toàn-bộ-biến-kiểu-dữ-liệu--trường-struct)
  16. [Bảng tra cứu toàn bộ Hàm & Macro](#16-bảng-tra-cứu-toàn-bộ-hàm--macro)
- **PHẦN VI: NGÂN HÀNG 45 CÂU HỎI VẤN ĐÁP (TỪ CƠ BẢN ĐẾN CÂU HỎI BẪY & MỞ RỘNG)**
  17. [45 Câu hỏi Vấn đáp có đáp án chuẩn 10/10 & Checklist 90 giây](#17-ngân-hàng-45-câu-hỏi-vấn-đáp-chuẩn-1010)

---

# PHẦN I: BỨC TRANH TOÀN CẢNH `xv6-riscv` — TỪ BẬT NGUỒN TỚI DẤU NHẮC `$`

Để hiểu sâu System Call, bạn phải nhìn thấy hệ điều hành như một **cỗ máy hoàn chỉnh**, biết tiến trình `trace` đến từ đâu, tại sao PID lại là `3`, tại sao `fd = 0, 1, 2` đã mở sẵn, và tại sao `ecall` lại nhảy được vào `uservec`.

## 1. Chuỗi khởi động từ phần cứng tới Kernel

```mermaid
flowchart LR
    A["QEMU Boot ROM<br/>(0x00001000)<br/>M-Mode"] --> B["kernel/entry.S<br/>_entry (0x80000000)<br/>Cấp stack0 cho từng hart"]
    B --> C["kernel/start.c<br/>start() trong M-Mode<br/>Ủy quyền trap sang S-Mode<br/>PMP + timerinit + tp=hartid<br/>mret -> main()"]
    C --> D["kernel/main.c<br/>main() trong S-Mode<br/>kinit -> kvminit -> procinit<br/>trapinit -> userinit()"]
    D --> E["kernel/proc.c<br/>scheduler()<br/>Vòng lặp vô tận chọn<br/>tiến trình RUNNABLE"]
```

### Bước 1 — `kernel/entry.S` (Chạy tại địa chỉ vật lý `0x80000000`, Machine Mode)
* Linker script `kernel/kernel.ld:10` cố định địa chỉ tải kernel là `. = 0x80000000;` với điểm vào `ENTRY(_entry)`.
* QEMU nạp `kernel/kernel` vào `0x80000000` và cho mọi lõi CPU (RISC-V gọi lõi là **hart** — hardware thread) nhảy tới `_entry` ở chế độ đặc quyền cao nhất: **Machine Mode (M-Mode)**, lúc này **chưa bật phân trang** (paging off).
* Để chạy được code C (`start()`), mỗi lõi cần một stack riêng. `entry.S:12-17` tính:
  $$\text{sp} = \text{stack0} + (\text{mhartid} + 1) \times 4096$$
  (vì stack mọc từ địa chỉ cao xuống thấp; `stack0` là mảng toàn cục `char stack0[4096 * NCPU]` khai báo ở `kernel/start.c:11`). Sau đó nhảy `call start`.

### Bước 2 — `kernel/start.c:start()` (Chuẩn bị hạ quyền M-Mode $\rightarrow$ S-Mode)
xv6 chỉ dùng M-Mode đúng một lần lúc boot để cấu hình phần cứng tối thiểu, sau đó chạy toàn bộ Kernel ở **Supervisor Mode (S-Mode)**:
1. **Đặt chế độ đích cho `mret`:** Xóa trường `MSTATUS_MPP` và gán `MSTATUS_MPP_S` (`start.c:18-21`), ghi địa chỉ hàm `main` vào `mepc` (`w_mepc((uint64)main)`).
2. **Tắt phân trang tạm thời:** `w_satp(0)` (`start.c:28`).
3. **Ủy quyền toàn bộ Trap cho S-Mode (Cực kỳ quan trọng cho System Call!):**
   * `w_medeleg(0xffff);` (`start.c:31`): Ủy quyền tất cả **Exceptions** (bao gồm `ecall` từ U-Mode, mã `8`!) cho S-Mode xử lý thay vì M-Mode. **Nếu không có dòng này, `ecall` sẽ bẫy vào M-Mode thay vì `uservec` của S-Mode!**
   * `w_mideleg(0xffff);` (`start.c:32`): Ủy quyền tất cả **Interrupts** (timer, ngoại vi, phần mềm) cho S-Mode.
   * `w_sie(r_sie() | SIE_SEIE | SIE_STIE | SIE_SSIE);` (`start.c:33`): Bật 3 loại ngắt ở S-Mode.
4. **Cấu hình PMP (Physical Memory Protection):** `w_pmpaddr0(0x3fffffffffffffull); w_pmpcfg0(0xf);` (`start.c:37-38`) — mở quyền R/W/X toàn bộ bộ nhớ vật lý cho S-Mode (yêu cầu bắt buộc của chuẩn RISC-V mới).
5. **Bật ngắt đồng hồ (`timerinit()`):** Bật mở rộng `Sstc` (`menvcfg` bit 63) và đặt `stimecmp = r_time() + 1000000` (~0.1 giây).
6. **Lưu `hartid` vào thanh ghi `tp`:** `int id = r_mhartid(); w_tp(id);` (`start.c:44-45`). Vì S-Mode không đọc được CSR `mhartid` (chỉ M-Mode đọc được!), xv6 quy ước cất `hartid` vào thanh ghi đa dụng `tp`. Nhờ vậy, về sau hàm `cpuid()` (`kernel/proc.c:65`) chỉ cần đọc `r_tp()` là biết mình đang chạy trên lõi CPU số mấy!
7. **Thực thi `mret`:** CPU hạ từ M-Mode xuống S-Mode và nhảy tới `main()`.

### Bước 3 — `kernel/main.c:main()` (Khởi tạo các phân hệ của Kernel)
Lõi CPU 0 (`cpuid() == 0`) khởi tạo toàn bộ hệ điều hành theo thứ tự chặt chẽ:
* `consoleinit()`, `printfinit()`: Khởi tạo UART0 và khóa `pr.lock` cho `printf`.
* `kinit()`: Cắt toàn bộ RAM trống từ `end` tới `PHYSTOP` (`0x88000000`, tổng 128 MB) thành các trang vật lý 4KB (`PGSIZE = 4096`) đưa vào danh sách liên kết `freelist` (`kalloc()` / `kfree()`).
* `kvminit()` & `kvminithart()`: Dựng bảng phân trang Kernel (`kernel_pagetable`) rồi ghi vào thanh ghi `satp` để **bật Virtual Memory (Sv39)**.
* `procinit()`: Khởi tạo khóa `pid_lock`, `wait_lock`, khóa `p->lock` cho cả 64 slot trong bảng `proc[NPROC]`, đặt `p->state = UNUSED`, gán địa chỉ ảo `p->kstack = KSTACK(i)`.
* `trapinit()` & `trapinithart()`: Khởi tạo `tickslock`, đặt `stvec = kernelvec`.
* `plicinit()`, `binit()`, `iinit()`, `fileinit()`, `virtio_disk_init()`: Khởi tạo bộ điều khiển ngắt ngoài (PLIC), buffer cache đĩa, bảng inode, bảng file và ổ đĩa ảo `virtio`.
* **`userinit()`**: Tạo tiến trình người dùng đầu tiên (**PID 1**).
* Đặt `started = 1` (kèm `__sync_synchronize()`) để đánh thức các lõi CPU khác (`hart 1, 2...`), sau đó **tất cả các lõi** gọi **`scheduler()`** và bắt đầu vòng lặp lập lịch vô tận.

---

## 2. Từ Kernel tới Tiến trình User đầu tiên & Shell

Hiểu chuỗi này bạn sẽ trả lời vanh vách vì sao trong mọi test case, PID của `trace` luôn là **`3`** và file descriptor của `open("README")` luôn là **`3`**:

1. **PID 1 — `initcode` $\rightarrow$ `/init` (`kernel/proc.c:236` & `user/init.c`):**
   * `userinit()` gọi `allocproc()` $\rightarrow$ `allocpid()` trả về **`pid = 1`**.
   * Nạp 52 byte mã máy `initcode[]` (biên dịch từ `user/initcode.S`) vào trang ảo `0x0`, đặt `epc = 0`, `sp = PGSIZE`, `state = RUNNABLE`.
   * Khi `scheduler()` chọn PID 1 chạy lần đầu: `swtch()` nhảy vào `forkret()` (`proc.c:530`), chạy `fsinit(ROOTDEV)` (mount hệ thống file `fs.img`), rồi gọi `usertrapret()` $\rightarrow$ `sret` vào User Space tại địa chỉ `0x0`.
   * `initcode` gọi syscall `exec("/init", ["/init", 0])` $\rightarrow$ PID 1 biến hình thành chương trình **`user/init.c`**.
   * `user/init.c:19-24` thực hiện:
     * `open("console", O_RDWR)` $\rightarrow$ chiếm **`fd = 0`** (`stdin`).
     * `dup(0)` $\rightarrow$ chiếm **`fd = 1`** (`stdout`).
     * `dup(0)` $\rightarrow$ chiếm **`fd = 2`** (`stderr`).
   * Sau đó `init.c:28` gọi `fork()` để sinh tiến trình con (**PID 2**) và `wait(0)` chờ nó.
2. **PID 2 — `sh` (`user/sh.c`):**
   * Tiến trình con (PID 2) kế thừa 3 file descriptor `0, 1, 2` (đều trỏ tới `console`), gọi `exec("sh", ["sh", 0])`.
   * Shell in dấu nhắc `$ ` (`sh.c:137`), đọc dòng lệnh người dùng gõ: `trace 32 grep hello README`.
   * Tại `sh.c:168-170`:
     ```c
     if(fork1() == 0)
       runcmd(parsecmd(buf));
     wait(0);
     ```
   * Shell (`PID 2`) gọi `fork()` sinh ra **PID 3**, còn Shell thì ngủ trong `wait(0)` chờ PID 3 chạy xong.
3. **PID 3 — `trace` $\rightarrow$ `grep`:**
   * PID 3 chạy `runcmd()` (`sh.c:79`) $\rightarrow$ gọi `exec("trace", ["trace", "32", "grep", "hello", "README", 0])`.
   * PID 3 lúc này kế thừa sẵn `fd 0, 1, 2` (stdin, stdout, stderr) và có `trace_mask = 0` (kế thừa từ `sh`).
   * Chương trình `trace` gọi `trace(32)` (cài `trace_mask = 32` cho PID 3), rồi gọi `exec("grep", ["grep", "hello", "README", 0])` $\rightarrow$ **vẫn là PID 3**, vẫn giữ nguyên `fd 0, 1, 2` và **`trace_mask = 32`**!
   * Khi `grep` gọi `open("README", O_RDONLY)`, bảng `p->ofile[NOFILE]` đã dùng slot `0, 1, 2` nên slot trống nhỏ nhất cấp phát ra chính là **`fd = 3`**!

> **CÂU HỎI HAY:** *Tại sao lệnh `cd` trong `user/sh.c:161-167` lại chạy trực tiếp trong Shell (cha) mà KHÔNG `fork()` con như `trace` hay `grep`?*  
> **Trả lời:** Vì thư mục hiện hành `p->cwd` nằm riêng trong `struct proc` của từng tiến trình. Nếu `sh` `fork()` con rồi con gọi `chdir()`, thì chỉ `cwd` của con thay đổi, khi con thoát `cwd` của Shell (cha) vẫn không đổi! Tương tự, `trace` phải gọi `trace(mask)` trên chính tiến trình sẽ `exec()` lệnh đích (hoặc trên cha trước khi `fork()`).

---

# PHẦN II: KIẾN TRÚC PHẦN CỨNG RISC-V 64-BIT & BỘ NHỚ ẢO Sv39

## 3. 3 Mức đặc quyền, 32 Thanh ghi ABI & Toàn bộ CSRs quan trọng

### 3.1. Ba mức đặc quyền (Privilege Levels) của RISC-V
| Mức | Tên | Mã hóa | Ai chạy ở đây trong xv6? | Quyền hạn |
| :-: | :--- | :-: | :--- | :--- |
| **3** | **M-Mode** (Machine) | `11` | Boot code (`entry.S`, `start.c`) | Toàn quyền phần cứng cao nhất, cấu hình PMP, ủy quyền trap |
| **1** | **S-Mode** (Supervisor) | `01` | Toàn bộ **xv6 Kernel** (`main`, `trap`, `syscall`, `proc`, `vm`, `fs`...) | Đọc/ghi `satp`, `stvec`, `sepc`, `scause`, `sstatus`, chạy `sret`, truy cập trang không có `PTE_U` |
| **0** | **U-Mode** (User) | `00` | Mọi chương trình User (`init`, `sh`, `trace`, `grep`...) | Chỉ truy cập trang có `PTE_U = 1`, KHÔNG được đụng CSRs hay thiết bị; muốn nhờ Kernel phải gọi `ecall` |

### 3.2. Bảng 32 thanh ghi đa dụng RISC-V (Calling Convention) & Ý nghĩa trong OS

| Thanh ghi | Tên ABI | Vai trò | Ai bảo toàn? | Ý nghĩa cực quan trọng trong xv6 |
| :--- | :--- | :--- | :---: | :--- |
| `x0` | `zero` | Hằng số cứng `0` | — | Ghi vào bị bỏ qua, đọc luôn ra `0` |
| `x1` | `ra` | Return Address | Caller | `swtch()` lưu/khôi phục để nhảy tới `forkret` hoặc quay về `sched` |
| `x2` | `sp` | Stack Pointer | **Callee** | Phải căn lề 16-byte; `uservec` đổi từ User `sp` sang `kernel_sp` |
| `x3` | `gp` | Global Pointer | — | Lưu trong `trapframe` |
| `x4` | `tp` | Thread Pointer | — | **Trong Kernel: giữ `hartid` (ID lõi CPU) cho `cpuid()`!** |
| `x5–x7` | `t0–t2` | Temporaries | Caller | `uservec` dùng `t0, t1` làm thanh ghi nháp nạp `usertrap` & `kernel_satp` |
| `x8–x9` | `s0–s1` | Saved registers (`s0` = `fp`) | **Callee** | `swtch()` lưu/khôi phục khi chuyển tiến trình |
| `x10–x11` | **`a0–a1`** | Args 0–1 / Return values | Caller | **`a0` truyền `mask` vào `sys_trace` & nhận giá trị trả về!** |
| `x12–x15` | **`a2–a5`** | Args 2–5 | Caller | `argraw(0..5)` đọc tối đa 6 đối số syscall từ `a0..a5` |
| `x16` | `a6` | Arg 6 | Caller | Lưu trong `trapframe` |
| `x17` | **`a7`** | Arg 7 / **Syscall Number** | Caller | **`usys.S` nạp `SYS_trace = 22` vào `a7`; `syscall()` đọc `trapframe->a7`!** |
| `x18–x27` | `s2–s11` | Saved registers | **Callee** | `swtch()` lưu/khôi phục |
| `x28–x31` | `t3–t6` | Temporaries | Caller | Lưu trong `trapframe` |

### 3.3. Toàn bộ các thanh ghi CSR (Control and Status Registers) S-Mode (`kernel/riscv.h`)
* **`satp`** (Supervisor Address Translation and Protection):
  * Bit `63..60` (MODE): `8` (`SATP_SV39 = 8L << 60`) kích hoạt chế độ phân trang 3 cấp Sv39; `0` là tắt phân trang.
  * Bit `59..44` (ASID): xv6 để bằng `0`.
  * Bit `43..0` (PPN): Địa chỉ vật lý của bảng trang gốc (root page table) dịch phải 12 bit (`((uint64)pagetable) >> 12`).
  * Macro tạo giá trị: `#define MAKE_SATP(pagetable) (SATP_SV39 | (((uint64)pagetable) >> 12))` (`riscv.h:227`).
* **`stvec`** (Supervisor Trap Vector Base Address): Địa chỉ CPU nhảy tới khi có trap.
  * Đang ở U-Mode: `stvec = TRAMPOLINE + (uservec - trampoline)` (`trap.c:100-101`).
  * Đang ở S-Mode: `stvec = (uint64)kernelvec` (`trap.c:46`).
* **`sepc`** (Supervisor Exception Program Counter): Khi trap xảy ra, phần cứng lưu PC của lệnh gây trap (`ecall`) vào đây. Khi `sret` chạy, phần cứng gán `PC = sepc`.
* **`scause`** (Supervisor Trap Cause): Bit 63 = `1` là **Interrupt** (bất đồng bộ từ phần cứng: timer `0x8000000000000005`, PLIC ngoài `0x8000000000000009`), bit 63 = `0` là **Exception** (đồng bộ do lệnh hiện tại gây ra: **`8` = Environment call from U-mode**, `12/13/15` = Page Fault).
* **`stval`** (Supervisor Trap Value): Chứa thông tin phụ khi lỗi (ví dụ địa chỉ ảo gây Page Fault).
* **`sstatus`** (Supervisor Status):
  * `SSTATUS_SPP` (`1L << 8`): Lưu mức đặc quyền trước trap (`0` = U-Mode, `1` = S-Mode). `sret` dùng bit này để quyết định quay về mode nào.
  * `SSTATUS_SPIE` (`1L << 5`): Lưu trạng thái bật/tắt ngắt trước trap. Khi `sret` chạy, phần cứng copy `SPIE` $\rightarrow$ `SIE`.
  * `SSTATUS_SIE` (`1L << 1`): Bật (`1`) / tắt (`0`) ngắt thiết bị trong S-Mode (`intr_on()` / `intr_off()`).
* **`sscratch`**: Thanh ghi 64-bit tự do của S-Mode, `uservec` dùng để cất tạm `a0` của User.

---

## 4. Bộ nhớ ảo Sv39 (3-Level Page Table, PTE, `satp`, TLB & `sfence.vma`)

Tại sao bộ nhớ ảo lại là nền tảng của bảo mật System Call? Vì nhờ **Sv39**, mỗi tiến trình sống trong "hộp cát" (sandbox) địa chỉ ảo riêng biệt của nó.

### 4.1. Cấu trúc địa chỉ ảo 64-bit trong RISC-V Sv39 (`kernel/vm.c:89-94`, `kernel/riscv.h:354-382`)
Trong Sv39, phần cứng chỉ dùng **39 bit thấp** (`0..38`), còn xv6 giới hạn ở **38 bit** (`MAXVA = 1L << 38` = 256 GB, `riscv.h:382`) để tránh phải xử lý sign-extension cho bit 38:

```text
63           39 38       30 29       21 20       12 11         0
+--------------+-----------+-----------+-----------+------------+
|  Phải = 0    |   L2 (9b) |   L1 (9b) |   L0 (9b) | Offset(12b)|
+--------------+-----------+-----------+-----------+------------+
               |<-512 mục->|<-512 mục->|<-512 mục->|<- 4096 B ->|
```

* Mỗi trang bảng phân trang (Page Table Page) có kích thước 4096 byte (`PGSIZE`), chứa đúng **$4096 / 8 = 512$ mục PTE** (64-bit mỗi mục).
* Macro `PX(level, va)` (`riscv.h:376`) trích đúng 9 bit chỉ số ở tầng `level` (`2`, `1`, `0`).
* Hàm `walk(pagetable, va, alloc)` (`kernel/vm.c:96-118`) đi từ tầng 2 $\rightarrow$ tầng 1 $\rightarrow$ tầng 0, trả về con trỏ tới `pte_t` lá.

### 4.2. Cấu trúc 64-bit của một Page Table Entry (PTE)
```text
63      54 53                                10 9   8 7 6 5 4 3 2 1 0
+---------+------------------------------------+-----+-+-+-+-+-+-+-+-+
| Reserved|            PPN (44 bit)            | RSW |D|A|G|U|X|W|R|V|
+---------+------------------------------------+-----+-+-+-+-+-+-+-+-+
```
* `PTE_V` (bit 0): Valid — mục này có hợp lệ không. Nếu `0` $\rightarrow$ Page Fault!
* `PTE_R` (bit 1), `PTE_W` (bit 2), `PTE_X` (bit 3): Quyền Đọc, Ghi, Thực thi. (Nếu `R=W=X=0` nhưng `V=1`, đây là PTE trỏ sang bảng trang cấp dưới; nếu có ít nhất 1 bit R/W/X = 1, đây là PTE lá trỏ tới trang vật lý chứa dữ liệu).
* **`PTE_U` (bit 4): User-accessible!**
  * Nếu `PTE_U = 1`: U-Mode được phép truy cập.
  * Nếu `PTE_U = 0`: Chỉ S-Mode mới được truy cập; nếu U-Mode cố đọc/ghi/chạy $\rightarrow$ phần cứng bắn **Page Fault**, kernel giết tiến trình!
  * Đây là lý do **Stack Guard Page** (`exec.c:86` gọi `uvmclear` xóa `PTE_U`), trang **`TRAMPOLINE`** và trang **`TRAPFRAME`** đều có `PTE_U = 0`!
* Chuyển đổi giữa địa chỉ vật lý 56-bit (bội 4096, 12 bit thấp = 0) và PTE:
  * `PA2PTE(pa) = (((uint64)pa) >> 12) << 10`
  * `PTE2PA(pte) = ((pte) >> 10) << 12`

### 4.3. TLB (Translation Lookaside Buffer) & Lệnh `sfence.vma zero, zero`
* Dịch 3 cấp Page Table mỗi lần đọc bộ nhớ rất chậm, nên CPU có bộ nhớ đệm phần cứng **TLB** lưu các cặp `(VA -> PA)` gần nhất.
* Khi kernel thay đổi bảng phân trang (đổi thanh ghi `satp` giữa Kernel và User trong `trampoline.S`), TLB vẫn giữ các ánh xạ cũ (stale entries) của bảng phân trang trước!
* Vì vậy phải chạy **`sfence.vma zero, zero`** để **xóa sạch toàn bộ TLB** và chờ các thao tác bộ nhớ trước hoàn tất. (Trong `trampoline.S:89-95` và `108-110`, có **hai** lệnh `sfence.vma` kẹp trước và sau `csrw satp`: lệnh trước đảm bảo mọi lệnh `sd`/`ld` trước đó hoàn tất trên bảng phân trang cũ; lệnh sau xóa sạch TLB để các lệnh sau đó dùng bảng phân trang mới!).

---

## 5. Bản đồ Bộ nhớ Kernel vs User & Giải phẫu 288 byte `struct trapframe`

### 5.1. So sánh Bản đồ Bộ nhớ ảo Kernel (`kvmmake`, `kernel/vm.c:22-60`) vs User (`kernel/memlayout.h`)

| Vùng địa chỉ ảo | Trong **Kernel Page Table** (`kernel_pagetable`) | Trong **User Page Table** (`p->pagetable`) |
| :--- | :--- | :--- |
| `TRAMPOLINE` (`MAXVA - 4096`) | Map tới trang vật lý `trampoline` (`PTE_R\|PTE_X`) | **Map y hệt** tới `trampoline` (`PTE_R\|PTE_X`, **không `PTE_U`**) |
| `TRAPFRAME` (`TRAMPOLINE - 4096`) | *(Không map đặc biệt; kernel truy cập `p->trapframe` qua direct-map RAM ở dưới!)* | Map tới trang vật lý `p->trapframe` riêng của tiến trình (`PTE_R\|PTE_W`, **không `PTE_U`**) |
| `KSTACK(0..63)` dưới `TRAMPOLINE` | Mỗi tiến trình có 1 trang stack + 1 trang guard không map (`KSTACK(p) = TRAMPOLINE - (p+1)*2*PGSIZE`) | Không map |
| `0x80000000 .. PHYSTOP` (128 MB RAM) | **Direct-map** (`VA == PA`): Text (`R\|X`), Data+RAM trống (`R\|W`) | Không map (cách ly tuyệt đối!) |
| `0x0C000000` (PLIC), `0x10000000` (UART0), `0x10001000` (VIRTIO0) | **Direct-map** MMIO thiết bị (`PTE_R\|PTE_W`) | Không map (User không chạm được phần cứng!) |
| `0x00000000 .. p->sz` | Không map | Text (`R\|X\|U`), Data (`R\|W\|U`), Guard Page (`PTE_U=0`), User Stack 4KB (`R\|W\|U`), Heap (`R\|W\|U`) |

> **ĐIỂM TINH TẾ CỦA `kernel/kernel.ld:14-18`:**
> ```ld
> . = ALIGN(0x1000);
> _trampoline = .;
> *(trampsec)
> . = ALIGN(0x1000);
> ASSERT(. - _trampoline == 0x1000, "error: trampoline larger than one page");
> ```
> Linker ép section `trampsec` (chứa `trampoline.S`) phải căn lề đúng 4096 byte và **khẳng định không được vượt quá 1 trang 4KB**, để Kernel có thể map gọn gàng đúng 1 trang `TRAMPOLINE` ở đỉnh bộ nhớ!

### 5.2. Giải phẫu chi tiết 288 byte `struct trapframe` (`kernel/proc.h:43-80`)
Mỗi tiến trình được `allocproc()` cấp riêng 1 trang 4KB (`kalloc()`) cho `p->trapframe`. Trong đó dùng 36 trường $\times$ 8 byte = **288 byte đầu**, mỗi offset phải **khớp chính xác từng byte** với code Assembly trong `kernel/trampoline.S`:

| Offset (byte) | Trường trong `struct trapframe` | Ý nghĩa & Ai ghi / Ai đọc? |
| :-: | :--- | :--- |
| `0` | `kernel_satp` | `usertrapret()` ghi `r_satp()` (Kernel Page Table); `uservec` đọc (`ld t1, 0(a0)`) để đổi `satp` |
| `8` | `kernel_sp` | `usertrapret()` ghi `p->kstack + PGSIZE` (đỉnh Kernel Stack); `uservec` nạp vào `sp` (`ld sp, 8(a0)`) |
| `16` | `kernel_trap` | `usertrapret()` ghi `(uint64)usertrap`; `uservec` nạp vào `t0` rồi `jr t0` nhảy vào C |
| `24` | `epc` | `usertrap()` lưu `r_sepc()`, cộng `+4` cho syscall; `usertrapret()` ghi lại vào `w_sepc(epc)` |
| `32` | `kernel_hartid` | `usertrapret()` ghi `r_tp()` (ID lõi CPU); `uservec` khôi phục vào `tp` để `cpuid()` hoạt động đúng! |
| `40..104` | `ra, sp, gp, tp, t0..t2, s0, s1` | 9 thanh ghi User lưu bởi `uservec`, khôi phục bởi `userret` |
| **`112`** | **`a0`** | **Đối số 0 (`mask`) của User $\rightarrow$ `argraw(0)` đọc $\rightarrow$ `syscall()` ghi giá trị trả về vào đây!** |
| `120..160` | `a1, a2, a3, a4, a5, a6` | Các đối số 1..6 của User (`argraw(1..5)` đọc) |
| **`168`** | **`a7`** | **Số hiệu System Call (`SYS_trace = 22`), `syscall()` đọc `num = p->trapframe->a7`!** |
| `176..280` | `s2..s11, t3..t6` | 14 thanh ghi còn lại của User (tổng cộng 31 thanh ghi `x1..x31`, trừ `x0` luôn bằng 0) |

---

# PHẦN III: TRÁI TIM KERNEL — TRAP, CONTEXT SWITCH & ĐỒNG BỘ HÓA (SMP)

## 6. Giải phẫu từng lệnh `trampoline.S` & `trap.c`

Đây là đoạn code "huyền thoại" nhất của `xv6-riscv`, kết nối phần cứng RISC-V với ngôn ngữ C:

### 6.1. Chiều đi vào Kernel: `ecall` $\rightarrow$ `uservec` (`trampoline.S:22-98`) $\rightarrow$ `usertrap` (`trap.c:37-84`)
1. **Ngay khi `ecall` vừa kích hoạt (Phần cứng làm nguyên tử):**
   * CPU đang ở **S-Mode**, ngắt đã tắt (`SIE = 0`), `sepc = PC(ecall)`, `scause = 8`, `sstatus.SPP = 0`, `PC = TRAMPOLINE + (uservec - trampoline)`.
   * **CỰC KỲ LƯU Ý:** CPU lúc này vẫn đang dùng **User Page Table** (`satp` chưa đổi), `sp` vẫn là **User Stack**, 31 thanh ghi đa dụng vẫn chứa nguyên giá trị của User!
2. **Bên trong `uservec` (`kernel/trampoline.S`):**
   * `csrw sscratch, a0` (dòng 32): Cất tạm `a0` (đang chứa `mask`!) vào thanh ghi CSR `sscratch`.
   * `li a0, TRAPFRAME` (dòng 37): Nạp địa chỉ ảo `TRAPFRAME` (`0x3fffffe000`) vào `a0`. (Vì đang ở S-Mode, CPU được quyền ghi vào trang `TRAPFRAME` dù không có `PTE_U`).
   * `sd ra, 40(a0)` ... `sd t6, 280(a0)` (dòng 40–69): Lưu 30 thanh ghi User vào đúng offset trong `p->trapframe`.
   * `csrr t0, sscratch` $\rightarrow$ `sd t0, 112(a0)` (dòng 72–73): Lấy lại `a0` gốc của User từ `sscratch` và lưu vào `p->trapframe->a0`!
   * `ld sp, 8(a0)` (dòng 76): Chuyển sang **Kernel Stack** riêng của tiến trình `p` (`p->kstack + PGSIZE`).
   * `ld tp, 32(a0)` (dòng 79): Khôi phục **`hartid`** vào `tp` (vì lúc ở User Space, User có thể đã ghi đè `tp`).
   * `ld t0, 16(a0)` (dòng 82): Nạp địa chỉ hàm C `usertrap` vào `t0`.
   * `ld t1, 0(a0)` (dòng 85): Nạp `kernel_satp` vào `t1`.
   * `sfence.vma zero, zero` $\rightarrow$ `csrw satp, t1` $\rightarrow$ `sfence.vma zero, zero` (dòng 89–95): **Đổi sang Kernel Page Table** và xóa sạch TLB! (Nhờ `TRAMPOLINE` nằm cùng địa chỉ ảo ở cả 2 Page Table nên lệnh `sfence.vma` và `jr t0` chạy trơn tru không bị page fault).
   * `jr t0` (dòng 98): Nhảy vào hàm C **`usertrap()`** (không dùng `call` vì `usertrap()` sẽ không `ret` về `uservec`, mà thoát qua `usertrapret()`).
3. **Bên trong `usertrap()` (`kernel/trap.c:37-84`):**
   * Dòng 41–42: `if((r_sstatus() & SSTATUS_SPP) != 0) panic(...)` — chắc chắn trap đến từ U-Mode (`SPP == 0`).
   * Dòng 46: `w_stvec((uint64)kernelvec);` — từ giờ đang ở trong Kernel nên nếu có ngắt (timer, disk, UART) thì nhảy vào `kernelvec` chứ không phải `uservec`!
   * Dòng 48: `struct proc *p = myproc();` — lấy PCB tiến trình hiện tại.
   * Dòng 51: `p->trapframe->epc = r_sepc();` — lưu `sepc` ngay lập tức (vì lát nữa bật ngắt hoặc chuyển tiến trình có thể ghi đè thanh ghi phần cứng `sepc`).
   * Dòng 53: `if(r_scause() == 8)` — đúng là **System Call** (`ecall` từ U-Mode):
     * Dòng 56–57: Nếu tiến trình đã bị `kill()` (`killed(p)`), gọi `exit(-1)` ngay.
     * Dòng 61: **`p->trapframe->epc += 4;`** — tiến qua lệnh `ecall` (4 byte) để khi trả về sẽ chạy `ret` trong `usys.S`.
     * Dòng 65: **`intr_on();`** — bật lại ngắt (sau khi đã đọc xong `sepc`, `scause`, `sstatus`) để các syscall chạy lâu (như `read` đĩa hoặc `sleep`) vẫn nhận được ngắt thiết bị/timer!
     * Dòng 67: **`syscall();`** — gọi bộ điều phối trong `kernel/syscall.c`!
   * Dòng 76–77: Kiểm tra lại `if(killed(p)) exit(-1);` (phòng khi tiến trình bị kill trong lúc đang thực thi syscall).
   * Dòng 83: Gọi **`usertrapret();`** để chuẩn bị quay về User Space.

### 6.2. Chiều quay về User Space: `usertrapret()` (`trap.c:90-130`) $\rightarrow$ `userret` (`trampoline.S:101-151`) $\rightarrow$ `sret`
1. **Bên trong `usertrapret()` (`kernel/trap.c:90-130`):**
   * `intr_off();` (dòng 97): Tắt ngắt vì sắp đổi `stvec` sang `uservec` (nếu ngắt xảy ra trong Kernel mà `stvec` trỏ tới `uservec` thì hệ thống sẽ vỡ ngay!).
   * `w_stvec(TRAMPOLINE + (uservec - trampoline));` (dòng 100–101): Trỏ `stvec` về lại `uservec` để đón trap tiếp theo từ User.
   * Dòng 105–108: Cập nhật 4 trường `kernel_satp`, `kernel_sp`, `kernel_trap`, `kernel_hartid` vào `p->trapframe` (lưu ý `kernel_hartid` có thể thay đổi nếu tiến trình vừa bị lập lịch chuyển sang lõi CPU khác!).
   * Dòng 114–117: Sửa `sstatus`: xóa `SSTATUS_SPP` (`= 0`, để `sret` hạ về U-Mode) và bật `SSTATUS_SPIE` (`= 1`, để `sret` bật lại ngắt ở U-Mode).
   * Dòng 120: `w_sepc(p->trapframe->epc);` — nạp địa chỉ lệnh `ret` (hoặc `main` nếu vừa `exec()`) vào `sepc`.
   * Dòng 123–129: Tính `satp = MAKE_SATP(p->pagetable)` rồi gọi `((void (*)(uint64))trampoline_userret)(satp);` (theo ABI, `satp` được truyền trong thanh ghi `a0`).
2. **Bên trong `userret` (`kernel/trampoline.S:101-151`):**
   * `sfence.vma zero, zero` $\rightarrow$ `csrw satp, a0` $\rightarrow$ `sfence.vma zero, zero` (dòng 108–110): **Đổi sang User Page Table** và xóa TLB.
   * `li a0, TRAPFRAME` (dòng 112): Nạp địa chỉ `TRAPFRAME`.
   * Dòng 115–144: Khôi phục 30 thanh ghi User (`ra..t6`, trừ `a0`).
   * `ld a0, 112(a0)` (dòng 147): Khôi phục cuối cùng chính thanh ghi **`a0`** (lúc này đã chứa **giá trị trả về** của syscall!).
   * **`sret`** (dòng 151): Phần cứng nguyên tử hạ S-Mode $\rightarrow$ U-Mode (theo `SPP = 0`), bật ngắt (`SIE = SPIE`), và nhảy `PC = sepc` (chạy lệnh `ret` trong `usys.S`, quay về `main()` của `user/trace.c`!).

---

## 7. Vòng đời Tiến trình, Lập lịch, `swtch.S` & Bí mật của `forkret()`

### 7.1. Máy trạng thái 6 trạng thái của `struct proc` (`enum procstate`, `kernel/proc.h:82`)

```mermaid
stateDiagram-v2
    [*] --> UNUSED : procinit()
    UNUSED --> USED : allocproc() [fork / userinit]
    USED --> RUNNABLE : fork() / userinit() hoàn tất
    RUNNABLE --> RUNNING : scheduler() chọn & swtch()
    RUNNING --> RUNNABLE : yield() [timer interrupt]
    RUNNING --> SLEEPING : sleep(chan, lk) [wait / read / sleep]
    SLEEPING --> RUNNABLE : wakeup(chan) / kill()
    RUNNING --> ZOMBIE : exit(status)
    ZOMBIE --> UNUSED : parent gọi wait() -> freeproc()
```

### 7.2. So sánh `struct trapframe` vs `struct context` (Câu hỏi phân biệt trình độ OS!)
Giảng viên cực kỳ thích hỏi: *"Tại sao mỗi tiến trình cần TẬN HAI cấu trúc lưu thanh ghi là `trapframe` và `context`? Tại sao `trapframe` lưu 31 thanh ghi còn `context` (`swtch.S`) chỉ lưu 14 thanh ghi?"*

| Tiêu chí | `struct trapframe` (`trampoline.S`) | `struct context` (`swtch.S`) |
| :--- | :--- | :--- |
| **Chuyển đổi giữa** | **User Space (U-Mode) $\leftrightarrow$ Kernel Space (S-Mode)** | **Kernel Thread của Tiến trình $\leftrightarrow$ Scheduler Thread của CPU** (cả 2 đều ở S-Mode!) |
| **Thời điểm xảy ra** | Bất kỳ lúc nào (ngắt bất đồng bộ hoặc `ecall`), trình biên dịch User không hề biết trước | Chỉ xảy ra tại lời gọi hàm C tường minh `swtch(&old, &new)` |
| **Số thanh ghi lưu** | **31 thanh ghi** (`ra, sp, gp, tp, t0..t6, a0..a7, s0..s11`) + `epc` + metadata | **Chỉ 14 thanh ghi callee-saved** (`ra, sp, s0..s11`) |
| **Tại sao khác nhau?** | Nếu là timer interrupt cắt ngang User, User đang dùng dở `t0..t6, a0..a7` nên bắt buộc phải bảo toàn **tất cả 31 thanh ghi** | Vì `swtch()` được gọi như một hàm C bình thường; theo RISC-V ABI, trình biên dịch của hàm gọi (`sched`/`scheduler`) đã tự biết các thanh ghi caller-saved (`t0..t6, a0..a7`) không được bảo toàn qua lời gọi hàm rồi! |

### 7.3. Giải phẫu `kernel/swtch.S` & Bí mật của `forkret()`
Xem toàn bộ `kernel/swtch.S:9-40`:
```asm
swtch:
        sd ra, 0(a0)       # Lưu 14 thanh ghi callee-saved của luồng cũ vào *old (a0)
        sd sp, 8(a0)
        sd s0..s11, ...
        ld ra, 0(a1)       # Nạp 14 thanh ghi callee-saved của luồng mới từ *new (a1)
        ld sp, 8(a1)       # Đổi sang Kernel Stack của luồng mới!
        ld s0..s11, ...
        ret                # Nhảy PC = ra (của luồng mới!)
```
**Bí mật kinh điển giải thích vì sao con của `fork()` KHÔNG in `syscall fork -> 0`:**
1. Khi `fork()` gọi `allocproc()` (`kernel/proc.c:145-147`):
   ```c
   memset(&p->context, 0, sizeof(p->context));
   p->context.ra = (uint64)forkret;
   p->context.sp = p->kstack + PGSIZE;
   ```
2. Tiến trình con `np` được đặt `np->trapframe->a0 = 0`, `np->trace_mask = p->trace_mask`, và `np->state = RUNNABLE`.
3. Lần đầu tiên `scheduler()` (`kernel/proc.c:470-472`) chọn `np`:
   * `scheduler()` đang giữ `np->lock`, đặt `np->state = RUNNING`, `c->proc = np`, rồi gọi `swtch(&c->context, &np->context)`.
   * `swtch` nạp `ra = forkret` và `sp = np->kstack + PGSIZE`, rồi chạy lệnh `ret` $\Rightarrow$ **nhảy thẳng vào hàm `forkret()`** (`kernel/proc.c:530`)!
4. Trong `forkret()` (`kernel/proc.c:530-549`):
   * `release(&myproc()->lock);` — nhả khóa `np->lock` mà `scheduler()` vừa giữ!
   * Gọi thẳng **`usertrapret();`** $\rightarrow$ `userret` $\rightarrow$ `sret` về User Space với `a0 = 0`!
5. **Kết luận đắt giá:** Tiến trình con khi mới sinh ra chạy theo đường:
   $$\text{scheduler()} \xrightarrow{\text{swtch}} \text{forkret()} \longrightarrow \text{usertrapret()} \longrightarrow \text{userret} \xrightarrow{\text{sret}} \text{User Space (nhận } a0 = 0\text{)}$$
   Nó **hoàn toàn không chạy qua hàm `syscall()`** trong lần `fork()` đẻ ra chính nó! Do đó, chỉ tiến trình **cha** in `<parent_pid>: syscall fork -> <child_pid>`, còn tiến trình **con** không in `<child_pid>: syscall fork -> 0`. Chỉ từ syscall kế tiếp do chính con tự gọi (ví dụ con tự gọi `fork()` tiếp), con mới đi vào `uservec -> usertrap -> syscall` và in log với `trace_mask` đã kế thừa!

---

## 8. Truyền dữ liệu qua ranh giới User/Kernel

Một trong những quy tắc vàng của hệ điều hành hiện đại: **Kernel KHÔNG BAO GIỜ được dereference (giải tham chiếu) trực tiếp con trỏ từ User Space!**
* **Lý do 1 (Kỹ thuật):** Khi đang ở trong Kernel, CPU đang dùng `kernel_pagetable`, còn con trỏ của User là địa chỉ ảo trong `p->pagetable` (hai bảng phân trang hoàn toàn khác nhau!).
* **Lý do 2 (Bảo mật):** Một chương trình User độc hại có thể truyền con trỏ trỏ vào bộ nhớ Kernel (ví dụ `0x80000000`) hoặc con trỏ chưa cấp phát (`0x99999999`). Nếu Kernel đọc/ghi trực tiếp sẽ làm lộ bí mật Kernel hoặc gây Kernel Panic!

Vì vậy, xv6 cung cấp 2 lớp hàm truyền dữ liệu an toàn trong `kernel/syscall.c` và `kernel/vm.c`:

| Lớp | Hàm | Cách hoạt động | Ví dụ sử dụng |
| :--- | :--- | :--- | :--- |
| **1. Đọc từ thanh ghi** (`kernel/syscall.c`) | `argraw(int n)` (`:34`) | `switch(n)` trả về `myproc()->trapframe->a0..a5` | Được gọi nội bộ bởi `argint`, `argaddr` |
| | **`argint(int n, int *ip)`** (`:57`) | `*ip = argraw(n);` (lấy tham số 32-bit trực tiếp từ thanh ghi) | **`sys_trace()` (`argint(0, &mask)`)**, `sys_exit()`, `sys_kill()`, `sys_sleep()` |
| | `argaddr(int n, uint64 *ip)` (`:66`) | `*ip = argraw(n);` (lấy địa chỉ ảo 64-bit; chưa kiểm tra hợp lệ vì `copyin`/`copyout` sẽ kiểm tra) | `sys_wait()`, `sys_exec()` (`argaddr(1, &uargv)`) |
| **2. Copy qua Page Table** (`kernel/vm.c`) | `copyin(pagetable, dst, srcva, len)` (`:425`) | Duyệt từng trang User bằng `walkaddr()` (kiểm tra `va < MAXVA`, `PTE_V`, **`PTE_U`**), lấy địa chỉ vật lý `pa0`, dùng `memmove` (truy cập qua direct-map Kernel) copy từ User $\rightarrow$ Kernel | `fetchaddr()` (`syscall.c:12`) dùng trong `sys_exec()` |
| | `copyinstr(pagetable, dst, srcva, max)` (`:451`) | Tương tự `copyin`, nhưng dừng khi gặp `'\0'` hoặc đủ `max` byte | `fetchstr()` $\leftarrow$ `argstr()` dùng trong `sys_open()`, `sys_exec()` |
| | `copyout(pagetable, dstva, src, len)` (`:387`) | Kiểm tra thêm **`(*pte & PTE_W) != 0`** (cấm ghi đè trang code read-only của User!), rồi copy từ Kernel $\rightarrow$ User | `exec()` đẩy `argv[]` lên User Stack, `wait()` ghi exit status, `fileread()` |

> **Liên hệ trực tiếp với `sys_trace`:** Tham số duy nhất của `trace(int mask)` là một số nguyên 32-bit truyền ngay trong thanh ghi `a0` (không phải con trỏ tới buffer User), và giá trị trả về là `0` trả ngay qua thanh ghi `a0`. Do đó `sys_trace()` **chỉ cần `argint(0, &mask)`** và hoàn toàn không cần gọi `copyin`/`copyout` (khác với `sys_sysinfo` hay `sys_fstat` nhận con trỏ `struct*` thì bắt buộc phải dùng `argaddr` + `copyout`).

---

## 9. Đồng bộ hóa đa lõi (Spinlock, Locking Rules & Kernel `printf`)

Vì QEMU có thể chạy xv6 trên nhiều lõi CPU đồng thời (SMP — Symmetric Multiprocessing), mọi cấu trúc dữ liệu dùng chung đều có nguy cơ **Race Condition** nếu không có cơ chế đồng bộ.

### 9.1. Giải phẫu `kernel/spinlock.c` (Cơ chế khóa quay phần cứng)
1. **`acquire(struct spinlock *lk)` (`spinlock.c:22-43`):**
   * `push_off();` — **Tắt ngắt trước khi lấy khóa!**
     * *Tại sao?* Chống **Self-Deadlock** trên cùng 1 CPU! Giả sử CPU 0 đang giữ `tickslock`, một ngắt timer nhảy vào chính CPU 0 và `clockintr()` lại cố `acquire(&tickslock)` $\rightarrow$ CPU 0 quay vô tận chờ chính mình nhả khóa $\rightarrow$ treo cứng toàn máy!
   * `if(holding(lk)) panic("acquire");` — Chống tự lấy lại khóa chính mình đang giữ (non-reentrant lock).
   * `while(__sync_lock_test_and_set(&lk->locked, 1) != 0);` — GCC dịch thành lệnh nguyên tử RISC-V **`amoswap.w.aq`** (Atomic Memory Swap): đọc giá trị cũ của `lk->locked` và ghi `1` trong **1 thao tác phần cứng không thể bị xen ngang**. Nếu giá trị cũ là `0` $\rightarrow$ chiếm khóa thành công; nếu là `1` $\rightarrow$ tiếp tục quay (spin) chờ lõi khác nhả!
   * `__sync_synchronize();` — Phát lệnh **`fence`** (Memory Barrier), cấm trình biên dịch và CPU đảo thứ tự (out-of-order execution) các lệnh đọc/ghi trong vùng critical section lên trước thời điểm lấy khóa.
   * `lk->cpu = mycpu();` — Ghi nhận lõi nào đang giữ khóa.
2. **`release(struct spinlock *lk)` (`spinlock.c:47-72`):**
   * Kiểm tra `holding(lk)`, xóa `lk->cpu = 0`, gọi `__sync_synchronize()` (`fence`), gọi `__sync_lock_release(&lk->locked)` (`amoswap.w zero, zero, (s1)`), cuối cùng gọi `pop_off()`.
3. **Tại sao dùng `push_off()` / `pop_off()` thay vì `intr_off()` / `intr_on()` trực tiếp?** (`spinlock.c:89-110`):
   * Vì một hàm có thể giữ **2 khóa lồng nhau** (`acquire(A); acquire(B); release(B); release(A);`). Nếu `release(B)` gọi thẳng `intr_on()`, ngắt sẽ bị bật lại trong khi vẫn đang giữ khóa `A`!
   * `push_off()` tăng biến đếm độ sâu `mycpu()->noff` (và chỉ lưu trạng thái ngắt ban đầu `intena` khi `noff == 0`). `pop_off()` giảm `noff` và **chỉ gọi `intr_on()` khi `noff == 0 && intena == 1`**!

### 9.2. Quy tắc Lock của `struct proc` — Chứng minh `trace_mask` KHÔNG cần giữ `p->lock`
Trong `kernel/proc.h:85-108`, các trường của `struct proc` chia làm **3 vùng khóa rõ ràng**:
1. **Phải giữ `p->lock`:** `state`, `chan`, `killed`, `xstate`, `pid` (vì tiến trình khác hoặc `scheduler()` trên CPU khác có thể đọc/sửa đồng thời, ví dụ `kill()` hoặc `wakeup()`).
2. **Phải giữ `wait_lock` (và phải lấy `wait_lock` TRƯỚC mọi `p->lock` để chống deadlock!):** `parent` (vì `exit()`/`reparent()` và `wait()` của cha cùng chạm vào quan hệ cha-con).
3. **Riêng tư của tiến trình — KHÔNG cần giữ `p->lock`:** `kstack`, `sz`, `pagetable`, `trapframe`, `context`, `ofile[]`, `cwd`, `name`, và **`trace_mask`**!
   * **Chứng minh tính an toàn cho `trace_mask`:**
     * Trong `sys_trace()` và `syscall()`: Tiến trình `p` đang ở trạng thái `RUNNING` trên duy nhất 1 CPU. Không có tiến trình hay ngắt nào khác đọc hoặc ghi `p->trace_mask`.
     * Trong `allocproc()`: `p->lock` đang được giữ sẵn từ vòng `for` tìm slot `UNUSED` (dòng 115) trước khi gán `p->trace_mask = 0` (dòng 149).
     * Trong `freeproc()`: Yêu cầu bắt buộc của hàm là `// p->lock must be held` (dòng 156) trước khi reset `p->trace_mask = 0` (dòng 173).
     * Trong `fork()`: `p` là tiến trình cha đang chạy (không ai sửa `p->trace_mask`); `np` mới tạo đang có `np->state == USED` (scheduler chưa thấy) và `np->lock` vẫn đang được giữ từ `allocproc()` cho tới dòng 321 — sau khi dòng 309 `np->trace_mask = p->trace_mask;` đã chạy xong!
   * $\Rightarrow$ **Hoàn toàn không có bất kỳ data race nào** trên hệ thống đa lõi!

### 9.3. Kernel `printf` (`kernel/printf.c`) — Tại sao log trace không bị trộn ký tự?
* Xem `kernel/printf.c:21-24` và `:70-72, 156-157`:
  ```c
  static struct {
    struct spinlock lock;
    int locking;
  } pr;
  ```
* Mỗi lần `syscall()` gọi `printf("%d: syscall %s -> %d\n", ...)`, Kernel `printf` lấy khóa `acquire(&pr.lock)`, đẩy toàn bộ từng ký tự ra UART0 qua `consputc()` (`uartputc_sync`), rồi mới `release(&pr.lock)`.
* Nhờ đó, dù 2 lõi CPU cùng in trace song song (ví dụ trong `forkforkfork`), từng dòng log vẫn **nguyên vẹn không bị xé lẻ từng chữ cái** (nhưng thứ tự giữa dòng của PID này và PID kia có thể xen kẽ nhau theo lịch chạy thực tế của các lõi CPU).
* Lưu ý khi `panic()` xảy ra (`printf.c:165`), kernel tắt `pr.locking = 0` để tránh deadlock nếu `panic` bị gọi khi chính `pr.lock` đang bị giữ!

---

# PHẦN IV: CHUYÊN SÂU ĐỒ ÁN 0 — SYSTEM CALL TRACING (`trace`)

## 10. Phạm vi 8 file trong `.patch`, sự thật về `user/trace.c` & đối chiếu Báo cáo PDF

### 10.1. Bảng tóm tắt 8 file thay đổi trong `24120070_24120089_24120122.patch` (155 dòng diff)

| STT | File | Không gian | Thay đổi chính xác | Lý do kiến trúc |
| :-: | :--- | :---: | :--- | :--- |
| 1 | `kernel/syscall.h` | Chung | `#define SYS_trace 22` | Định danh số hiệu syscall duy nhất cho cả User (`usys.S`) và Kernel (`syscall.c`) |
| 2 | `user/user.h` | User | `int trace(int);` | Khai báo prototype để compiler biên dịch được lời gọi `trace(...)` ở User Space |
| 3 | `user/usys.pl` | User Build | `entry("trace");` | Sinh tự động assembly stub (`li a7, SYS_trace; ecall; ret`) vào `user/usys.S` |
| 4 | `kernel/proc.h` | Kernel | `int trace_mask;` trong `struct proc` | Lưu cấu hình trace riêng biệt cho từng tiến trình (PCB) |
| 5 | `kernel/proc.c` | Kernel | `allocproc`: `= 0`<br/>`freeproc`: `= 0`<br/>`fork`: `np->trace_mask = p->trace_mask` | Quản lý trọn vòng đời `trace_mask`: khởi tạo sạch $\rightarrow$ kế thừa cho con/cháu $\rightarrow$ dọn sạch khi chết |
| 6 | `kernel/sysproc.c` | Kernel | `uint64 sys_trace(void)` | Hàm nghiệp vụ xử lý syscall `trace`: đọc `a0` qua `argint(0, &mask)` và lưu vào `myproc()->trace_mask` |
| 7 | `kernel/syscall.c` | Kernel | `extern sys_trace`, `[SYS_trace] sys_trace`, `syscall_names[]`, `if((p->trace_mask >> num) & 1) printf(...)` | Đăng ký vào bảng điều phối, ánh xạ tên syscall, kiểm tra bitmask và in log sau khi syscall thực thi |
| 8 | `Makefile` | Build | Thêm `$U/_trace\` vào `UPROGS` | Biên dịch `user/trace.c` $\rightarrow$ `user/_trace` và đóng gói vào ảnh đĩa `fs.img` |

### 10.2. Hai điểm CỰC QUAN TRỌNG phải nhớ để không bị giảng viên bắt bẻ
1. **Tại sao `user/trace.c` không có trong `.patch`?**  
   Vì nhánh khởi đầu `origin/syscall` của `xv6-labs-2024` (commit `d5b09ff4`) đã tạo sẵn `user/trace.c`. Nhóm không sửa nội dung `user/trace.c`, chỉ cần thêm `$U/_trace\` vào `Makefile` để build nó thành lệnh `trace` trong xv6.
2. **Đối chiếu Báo cáo PDF vs Code thật `user/trace.c`:**  
   Trong báo cáo ghi tóm tắt `exec(argv[2], &argv[2])`, còn trong code thật `user/trace.c:10,22-26`, chương trình khai báo `char *nargv[MAXARG]`, copy `argv[2..argc-1]` sang `nargv[0..argc-3]`, kết thúc bằng `nargv[argc-2] = 0`, rồi gọi `exec(nargv[0], nargv)`. Hai cách hoàn toàn tương đương về hành vi, nhưng bạn phải nắm chắc code thật dùng `nargv`!

---

## 11. Toán học Bitmask, Bảng 22 System Call & Giải mã toàn bộ Test Case

### 11.1. Bảng đầy đủ 22 System Call (`kernel/syscall.h`)

| `num` | Macro (`syscall.h`) | Chuỗi (`syscall_names`) | Hàm xử lý (`syscalls[]`) | File hiện thực | Bitmask (`1 << num`) | Giá trị thập phân |
| :-: | :--- | :--- | :--- | :--- | :--- | ---: |
| 1 | `SYS_fork` | `"fork"` | `sys_fork` | `kernel/sysproc.c` | `1 << 1` | `2` |
| 2 | `SYS_exit` | `"exit"` | `sys_exit` | `kernel/sysproc.c` | `1 << 2` | `4` |
| 3 | `SYS_wait` | `"wait"` | `sys_wait` | `kernel/sysproc.c` | `1 << 3` | `8` |
| 4 | `SYS_pipe` | `"pipe"` | `sys_pipe` | `kernel/sysfile.c` | `1 << 4` | `16` |
| 5 | `SYS_read` | `"read"` | `sys_read` | `kernel/sysfile.c` | `1 << 5` | `32` |
| 6 | `SYS_kill` | `"kill"` | `sys_kill` | `kernel/sysproc.c` | `1 << 6` | `64` |
| 7 | `SYS_exec` | `"exec"` | `sys_exec` | `kernel/sysfile.c` | `1 << 7` | `128` |
| 8 | `SYS_fstat` | `"fstat"` | `sys_fstat` | `kernel/sysfile.c` | `1 << 8` | `256` |
| 9 | `SYS_chdir` | `"chdir"` | `sys_chdir` | `kernel/sysfile.c` | `1 << 9` | `512` |
| 10 | `SYS_dup` | `"dup"` | `sys_dup` | `kernel/sysfile.c` | `1 << 10` | `1024` |
| 11 | `SYS_getpid` | `"getpid"` | `sys_getpid` | `kernel/sysproc.c` | `1 << 11` | `2048` |
| 12 | `SYS_sbrk` | `"sbrk"` | `sys_sbrk` | `kernel/sysproc.c` | `1 << 12` | `4096` |
| 13 | `SYS_sleep` | `"sleep"` | `sys_sleep` | `kernel/sysproc.c` | `1 << 13` | `8192` |
| 14 | `SYS_uptime` | `"uptime"` | `sys_uptime` | `kernel/sysproc.c` | `1 << 14` | `16384` |
| 15 | `SYS_open` | `"open"` | `sys_open` | `kernel/sysfile.c` | `1 << 15` | `32768` |
| 16 | `SYS_write` | `"write"` | `sys_write` | `kernel/sysfile.c` | `1 << 16` | `65536` |
| 17 | `SYS_mknod` | `"mknod"` | `sys_mknod` | `kernel/sysfile.c` | `1 << 17` | `131072` |
| 18 | `SYS_unlink` | `"unlink"` | `sys_unlink` | `kernel/sysfile.c` | `1 << 18` | `262144` |
| 19 | `SYS_link` | `"link"` | `sys_link` | `kernel/sysfile.c` | `1 << 19` | `524288` |
| 20 | `SYS_mkdir` | `"mkdir"` | `sys_mkdir` | `kernel/sysfile.c` | `1 << 20` | `1048576` |
| 21 | `SYS_close` | `"close"` | `sys_close` | `kernel/sysfile.c` | `1 << 21` | `2097152` |
| **22** | **`SYS_trace`** | **`"trace"`** | **`sys_trace`** | **`kernel/sysproc.c`** | **`1 << 22`** | **`4194304`** |

### 11.2. Giải mã từng con số trong 6 test case của `grade-lab-syscall`
1. `trace 32 grep hello README`: $32 = 2^5 = 1 \ll \text{SYS\_read}$. Kiểm tra in đúng 4 dòng `read` (dòng cuối `-> 0`).
2. `trace 2097152 grep hello README`: $2097152 = 2^{21} = 1 \ll \text{SYS\_close}$. Kiểm tra in `close -> 0` và **không** in `read`.
3. `trace 32896 grep hello README`: $32896 = 128 + 32768 = (1 \ll 7) \mid (1 \ll 15) = (1 \ll \text{SYS\_exec}) \mid (1 \ll \text{SYS\_open})$. Kiểm tra bật đồng thời nhiều bit: in `exec -> 3`, `open -> 3`, không in `read`.
4. `trace 2147483647 grep hello README`: $2147483647 = 2^{31} - 1 = \text{0x7FFFFFFF}$ (31 bit thấp `0..30` đều bằng 1, bit dấu 31 bằng 0). Kiểm tra in đủ: `trace -> 0`, `exec -> 3`, `open -> 3`, 4 lần `read`, `close -> 0`.
5. `grep hello README`: Không gọi `trace`, nên `trace_mask == 0` $\rightarrow$ không in bất kỳ dòng `syscall` nào.
6. `trace 2 usertests forkforkfork`: $2 = 2^1 = 1 \ll \text{SYS\_fork}$. Kiểm tra:
   * Kế thừa `trace_mask` từ cha sang con (`3: syscall fork -> 4`, `5: syscall fork -> ...`, `6: syscall fork -> ...`).
   * In đúng số âm `-1` khi đầy bảng tiến trình `NPROC = 64` (`<pid>: syscall fork -> -1`).
   * Kết thúc in `OK`.

### 11.3. Phân tích sâu phép toán Bitwise: `(p->trace_mask >> num) & 1` vs `p->trace_mask & (1 << num)`
* **Độ phức tạp:** Cả hai đều là 2 lệnh CPU RISC-V (`sraw` + `andi` hoặc `sllw` + `and`), tốn $O(1)$ và 4 byte RAM (`sizeof(int)`) cho mỗi tiến trình.
* **Tại sao `(p->trace_mask >> num) & 1` an toàn trong bài này?**
  * `num` đã được chặn bởi `num > 0 && num < NELEM(syscalls)` (tức $1 \le \text{num} \le 22 < 32$), nên không bao giờ bị Undefined Behavior do dịch $\ge 32$ bit.
  * Kể cả nếu `p->trace_mask` là số âm (bit 31 = 1, ví dụ user viết chương trình C gọi `trace(-1)`), phép dịch phải có dấu (arithmetic right shift) chèn bit `1` vào bên trái, nhưng bit ở vị trí `num` vẫn trượt chính xác xuống vị trí bit `0`, rồi `& 1` cắt bỏ toàn bộ 31 bit bên trái $\rightarrow$ vẫn cho kết quả chính xác tuyệt đối `0` hoặc `1`!
* **Điểm yếu tiềm ẩn nếu mở rộng vượt quá 31 syscall:** Kiểu `int` chỉ có 32 bit (bit 0 không dùng, bit 1..30 cho 30 syscall nếu tránh bit dấu 31). Nếu hệ điều hành có hơn 31 syscall (ví dụ Linux có > 400 syscall), ta phải đổi `trace_mask` sang `uint64` (64 bit) hoặc mảng bit `uint64 trace_mask[N]`.

---

## 12. Trace End-to-End từng bước cho 3 kịch bản kinh điển

### 12.1. Biểu đồ tuần tự đầy đủ (Sequence Diagram) cho `trace 32 grep hello README`

```mermaid
sequenceDiagram
    participant SH as Shell (PID 2)
    participant U as User Space (PID 3: trace -> grep)
    participant USYS as user/usys.S
    participant TRAMP as kernel/trampoline.S
    participant TRAP as kernel/trap.c
    participant SYS as kernel/syscall.c & sysproc.c
    participant PROC as struct proc (PID 3)

    SH->>PROC: fork() -> allocproc() [PID 3, trace_mask = 0]
    SH->>U: exec("trace", ["trace","32","grep","hello","README"])
    U->>U: main(): atoi("32") = 32
    U->>USYS: call trace(32) [a0 = 32]
    USYS->>TRAMP: li a7, 22; ecall [U-Mode -> S-Mode, sepc=PC(ecall), scause=8]
    TRAMP->>TRAMP: uservec: cất 31 thanh ghi vào TRAPFRAME, đổi satp -> Kernel
    TRAMP->>TRAP: jr usertrap
    TRAP->>TRAP: stvec=kernelvec; epc += 4; intr_on()
    TRAP->>SYS: syscall() -> đọc a7 (=22) -> gọi syscalls[22]() = sys_trace()
    SYS->>PROC: argint(0, &mask) đọc a0 (=32) -> p->trace_mask = 32; return 0
    SYS->>SYS: p->trapframe->a0 = 0; check (32>>22)&1 == 0 (không in)
    TRAP->>TRAMP: usertrapret() -> userret(user_satp) -> khôi phục 31 reg (a0=0) -> sret
    TRAMP->>USYS: chạy lệnh ret -> trả 0 về trace.c
    U->>SYS: exec("grep", ["grep","hello","README",0]) [a7 = 7]
    SYS->>PROC: exec() đổi pagetable/sz/epc/sp; GIỮ NGUYÊN trace_mask = 32; trả argc = 3
    U->>SYS: grep gọi open("README", O_RDONLY) [a7 = 15] -> trả fd = 3
    loop Đọc từng khối từ README
        U->>SYS: grep gọi read(3, buf+m, 1024-m-1) [a7 = 5]
        SYS->>SYS: p->trapframe->a0 = n (1023, 966, 70, 0)
        SYS->>SYS: check (32>>5)&1 == 1 -> printf("3: syscall read -> %d\n", n)
    end
    U->>SYS: close(3) -> 0; exit(0) -> sched() (không return!)
```

### 12.2. Giải mã từng dòng output của `trace 2147483647 grep hello README`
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
* **`3:`**: PID 3 (PID 1 là `init`, PID 2 là `sh`, PID 3 là tiến trình con của `sh`).
* **`syscall trace -> 0`**: Trong `syscall()`, `syscalls[22]()` chạy **trước** (gán `p->trace_mask = 2147483647` và trả về `0`), sau đó mới kiểm tra `(p->trace_mask >> 22) & 1` $\rightarrow$ bit 22 vừa được bật nên `trace` tự in chính nó!
* **`syscall exec -> 3`**: Xem `kernel/exec.c:131`: `return argc; // this ends up in a0, the first argument to main(argc, argv)`. Chương trình `grep` nhận 3 đối số `["grep", "hello", "README"]` nên `argc = 3`. Kernel trả về `argc` để `syscall()` đặt `a0 = 3` (và `exec.c:115` đã đặt `a1 = sp` trỏ tới mảng `argv`), sẵn sàng vào `main(int argc, char *argv[])` của `grep`!
* **`syscall open -> 3`**: Các fd `0` (stdin), `1` (stdout), `2` (stderr) đã được `init.c` mở cho `console` và truyền qua `fork`/`exec`. Nên `fdalloc()` cấp fd nhỏ nhất còn trống là `3`.
* **`syscall read -> 1023`, `966`, `70`, `0`**: Xem `user/grep.c:8,18`:
  ```c
  char buf[1024];
  ...
  while((n = read(fd, buf+m, sizeof(buf)-m-1)) > 0)
  ```
  * Lần 1 (`m = 0`): Yêu cầu đọc `1024 - 0 - 1 = 1023` byte (chừa 1 byte cho `'\0'`). File `README` dài 2059 byte $\rightarrow$ đọc được **`1023`** byte. Sau khi duyệt các dòng kết thúc `'\n'`, còn dư 57 byte của dòng chưa trọn vẹn, `memmove` đẩy 57 byte này về đầu `buf` $\rightarrow$ `m = 57`.
  * Lần 2 (`m = 57`): Yêu cầu đọc `1024 - 57 - 1 = 966` byte $\rightarrow$ đọc được **`966`** byte. Tổng đã đọc $1023 + 966 = 1989$ byte.
  * Lần 3: Trong file chỉ còn $2059 - 1989 = 70$ byte $\rightarrow$ trả về **`70`** byte.
  * Lần 4: Hết file (EOF) $\rightarrow$ trả về **`0`**, thoát vòng `while`.
* **`syscall close -> 0`**: `grep.c:60` đóng `fd = 3`, thành công trả về `0`.
* **KHÔNG CÓ `syscall exit -> ...`**: Vì `sys_exit()` gọi `exit(0)` $\rightarrow$ `sched()` $\rightarrow$ **không bao giờ return** về `syscall()`!

### 12.3. Giải mã `trace 2 usertests forkforkfork`
* `2 = 1 << 1` (`SYS_fork`).
* `usertests` (PID 3) tạo 2 tiến trình con (PID 4, 5), các con lại tiếp tục `fork()` liên tục 200 lần.
* Nhờ `np->trace_mask = p->trace_mask;` trong `fork()` (`kernel/proc.c:309`), toàn bộ cây tiến trình con/cháu đều có `trace_mask = 2`.
* Khi hệ thống đạt trần `NPROC = 64` tiến trình đang sống cùng lúc, `allocproc()` không tìm thấy ô `UNUSED` nào nên trả về `0` $\rightarrow$ `fork()` trả về `-1` $\rightarrow$ `p->trapframe->a0 = (uint64)-1 = 0xFFFFFFFFFFFFFFFF`.
* Nhờ ép kiểu `(int)p->trapframe->a0`, `printf` in ra đúng `<pid>: syscall fork -> -1`.
* Tiến trình con mới sinh đi qua `forkret() -> usertrapret()` chứ không đi qua `syscall()`, nên không bao giờ có dòng `syscall fork -> 0`.

---

## 13. Giải phẫu TỪNG DÒNG CODE của cả 9 file

### 13.1. `kernel/syscall.h` (dòng 23)
```c
#define SYS_close  21
#define SYS_trace  22
```
* Hằng số định danh syscall số `22`. Được `#include` bởi cả `kernel/syscall.c` và `user/usys.S` (do `usys.pl` sinh ra).

### 13.2. `user/user.h` (dòng 25)
```c
int uptime(void);
int trace(int);
```
* Khai báo nguyên mẫu hàm cho User Space. Nếu thiếu, biên dịch `user/trace.c` lỗi `implicit declaration of function 'trace'`.

### 13.3. `user/usys.pl` (dòng 39) & kết quả trong `user/usys.S`
```perl
entry("trace");
```
Sinh ra đúng 5 dòng hợp ngữ trong `user/usys.S`:
```asm
.global trace
trace:
 li a7, SYS_trace
 ecall
 ret
```
* `.global trace`: Xuất ký hiệu toàn cục để linker nối `call trace` từ `trace.o`.
* `a0` đã chứa sẵn đối số `mask` theo RISC-V ABI trước khi nhảy vào `trace:`.
* `li a7, SYS_trace`: Nạp `22` vào `a7`.
* `ecall`: Chuyển U-Mode $\rightarrow$ S-Mode, nhảy vào `uservec`.
* `ret`: Khi `sret` trả về lệnh ngay sau `ecall`, `ret` quay về `main()` của `trace.c` với kết quả trong `a0`.

### 13.4. `user/trace.c` (29 dòng — Có sẵn từ nhánh `origin/syscall`)
```c
 1: #include "kernel/param.h"   // Lấy MAXARG = 32
 2: #include "kernel/types.h"   // Lấy uint, uchar...
 3: #include "kernel/stat.h"    // Khai báo struct stat
 4: #include "user/user.h"      // Khai báo trace(), atoi(), fprintf(), exec(), printf(), exit()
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
* **Dòng 12:** Kiểm tra tối thiểu 3 tham số (`trace`, `mask`, `cmd`) và ký tự đầu của `mask` phải là chữ số `'0'..'9'` (chặn chuỗi chữ hoặc số âm). Nếu sai, in lỗi ra `stderr` (`fd = 2`) và thoát mã lỗi `1`.
* **Dòng 17:** `atoi(argv[1])` (`user/ulib.c:99`) đổi chuỗi số sang `int`, gọi `trace(mask)`. Nếu thất bại (`< 0`), báo lỗi và `exit(1)`.
* **Dòng 22–25:** Cắt bỏ `argv[0]` và `argv[1]`, chép `argv[2..argc-1]` sang `nargv[0..argc-3]`, đặt `nargv[argc-2] = 0` (`NULL` kết thúc mảng chuỗi).
* **Dòng 26–28:** Gọi `exec(nargv[0], nargv)`. Thành công thì không bao giờ chạy tới dòng 27; thất bại mới in `"trace: exec failed\n"`.

### 13.5. `kernel/proc.h` (dòng 107)
```c
  // these are private to the process, so p->lock need not be held.
  ...
  char name[16];               // Process name (debugging)
  int trace_mask;              // Trace mask for tracing system calls
};
```
* Đặt trong `struct proc` để mỗi tiến trình độc lập; đặt trong vùng private nên không cần giữ `p->lock` khi tiến trình tự đọc/ghi.

### 13.6. `kernel/proc.c` (dòng 149, 173, 309)
* **`allocproc()` (dòng 149):** `p->trace_mask = 0;` — đảm bảo tiến trình mới cấp phát mặc định không bị trace.
* **`freeproc()` (dòng 173):** `p->trace_mask = 0;` — dọn sạch vết tiến trình cũ trước khi trả slot về `UNUSED`.
* **`fork()` (dòng 309):** `np->trace_mask = p->trace_mask;` — sao chép mặt nạ trace từ cha sang con (đặt sau `allocproc()` và trước khi `release(&np->lock)` / `np->state = RUNNABLE`).

### 13.7. `kernel/sysproc.c` (dòng 95–102)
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
* `argint(0, &mask)` đọc thanh ghi `a0` từ `myproc()->trapframe->a0`.
* Gán vào `myproc()->trace_mask`. Trả về `0` (sẽ được `syscall()` gán vào `p->trapframe->a0`).

### 13.8. `kernel/syscall.c` (dòng 104, 130, 133–156, 169–171)
```c
extern uint64 sys_trace(void);

static uint64 (*syscalls[])(void) = {
  ...
  [SYS_trace]   sys_trace,
};

static char *syscall_names[] = {
  [SYS_fork]    "fork",
  ...
  [SYS_trace]   "trace",
};

void
syscall(void)
{
  int num;
  struct proc *p = myproc();

  num = p->trapframe->a7;
  if(num > 0 && num < NELEM(syscalls) && syscalls[num]) {
    p->trapframe->a0 = syscalls[num]();
    if((p->trace_mask >> num) & 1) {
      printf("%d: syscall %s -> %d\n", p->pid, syscall_names[num], (int)p->trapframe->a0);
    }
  } else {
    printf("%d %s: unknown sys call %d\n", p->pid, p->name, num);
    p->trapframe->a0 = -1;
  }
}
```
* **`extern uint64 sys_trace(void);`**: Thông báo với compiler rằng hàm `sys_trace` được định nghĩa ở compilation unit khác (`kernel/sysproc.c`), Linker sẽ nối địa chỉ lúc liên kết `kernel/kernel`.
* **`syscalls[]` & `syscall_names[]`**: Cả hai đều dùng `static` (nội bộ file `syscall.c`) và C99 designated initializers `[SYS_xxx]` đảm bảo index khớp tuyệt đối.
* **Kiểm tra biên `num > 0 && num < NELEM(syscalls) && syscalls[num]`**: `NELEM(syscalls) = 23` (chỉ số `0..22`), chặn `num <= 0` và `num >= 23`.
* **Thứ tự:** Gọi `syscalls[num]()` và gán kết quả vào `p->trapframe->a0` **TRƯỚC**, rồi mới kiểm tra `(p->trace_mask >> num) & 1` và `printf` **SAU**.
* **Ép kiểu `(int)p->trapframe->a0`:** Tránh lỗi biên dịch `-Werror=format` (`uint64` vs `%d`) và in đúng số âm `-1` khi syscall thất bại.

### 13.9. `Makefile` (dòng 197)
```makefile
UPROGS=\
	...
	$U/_zombie\
	$U/_trace\
```

---

## 14. Quy trình Build, Compile, Link & Git Patch

```mermaid
flowchart LR
    A["user/usys.pl"] -->|"perl"| B["user/usys.S"]
    B -->|"riscv64-gcc -c"| C["user/usys.o"]
    D["user/trace.c<br/>+ user/user.h"] -->|"riscv64-gcc -c"| E["user/trace.o"]
    C --> F["ULIB<br/>(ulib.o, usys.o,<br/>printf.o, umalloc.o)"]
    E --> G["riscv64-ld -T user/user.ld"]
    F --> G
    G --> H["user/_trace (ELF)"]
    H -->|"mkfs/mkfs"| I["fs.img (ổ đĩa ảo)"]
    J["kernel/*.c, *.S"] -->|"gcc + ld -T kernel/kernel.ld"| K["kernel/kernel (ELF)"]
    I --> L["qemu-system-riscv64"]
    K --> L
```

* **Vai trò của `user/user.ld`:** Đặt điểm bắt đầu code chương trình User tại địa chỉ ảo `0x0`, căn chỉnh các section `.text`, `.rodata`, `.data`, `.bss`.
* **Vai trò của `mkfs/mkfs`:** Chương trình chạy trên máy host (biên dịch bằng `gcc` thường, không phải `riscv64-gcc`), đọc danh sách `UPROGS` và tạo hệ thống file xv6 (`fs.img` cỡ ~2000 block = ~2 MB), bỏ dấu `_` ở đầu tên (`user/_trace` $\rightarrow$ file `/trace` trong root directory của xv6).
* **Tại sao có lỗi LF/CRLF trên Windows & cách xử lý:** Git trên Windows mặc định `core.autocrlf = true` đổi `\n` $\rightarrow$ `\r\n` khiến `git diff` bị rác toàn bộ file. Chuyển về `LF` và `core.autocrlf false` giúp file `24120070_24120089_24120122.patch` chỉ chứa đúng 155 dòng thay đổi thật.
* **Vai trò của `make clean`:** Xóa toàn bộ sản phẩm biên dịch (`.o`, `.d`, `.asm`, `.sym`, `usys.S`, `kernel/kernel`, `fs.img`, `user/_*`) để gói `.zip` sạch, nhẹ và biên dịch lại từ đầu khi chấm.

---

# PHẦN V: TỪ ĐIỂN BÁCH KHOA (MỌI BIẾN, STRUCT, HÀM, MACRO TỚI TỪ ĐÂU?)

## 15. Bảng tra cứu toàn bộ Biến, Kiểu dữ liệu & Trường Struct

| Ký hiệu | Kiểu dữ liệu | File : Dòng định nghĩa | Phạm vi / Lock | Vai trò chi tiết |
| :--- | :--- | :--- | :--- | :--- |
| `uint64` | `typedef unsigned long` (8B) | `kernel/types.h:8` | Toàn cục | Số nguyên 64-bit không dấu (độ rộng thanh ghi `rv64`) |
| `pte_t` | `typedef uint64` (8B) | `kernel/riscv.h:349` | Kernel | Một mục trong Page Table (Page Table Entry) |
| `pagetable_t` | `typedef uint64 *` | `kernel/riscv.h:350` | Kernel | Con trỏ tới trang bảng phân trang (512 PTE) |
| `proc[NPROC]` | `struct proc[64]` | `kernel/proc.c:11` | Global kernel | Bảng tĩnh chứa toàn bộ 64 tiến trình tối đa của xv6 |
| `cpus[NCPU]` | `struct cpu[8]` | `kernel/proc.c:9` | Global kernel | Mảng lưu `c->proc`, `c->context`, `c->noff`, `c->intena` của từng lõi CPU |
| `initproc` | `struct proc *` | `kernel/proc.c:13` | Global kernel | Trỏ tới PID 1 (`init`) để `reparent()` nhận con mồ côi |
| `nextpid` | `int` (khởi tạo `1`) | `kernel/proc.c:15` | Bảo vệ bởi `pid_lock` | Bộ đếm cấp PID tăng dần (`allocpid()`) |
| `wait_lock` | `struct spinlock` | `kernel/proc.c:27` | Global kernel | Bảo vệ `p->parent` và chống lost-wakeup giữa `exit()` và `wait()` |
| `kernel_pagetable` | `pagetable_t` | `kernel/vm.c:14` | Global kernel | Bảng phân trang duy nhất dùng chung trong S-Mode |
| `p->lock` | `struct spinlock` | `kernel/proc.h:86` | Per-proc | Khóa bảo vệ `state`, `chan`, `killed`, `xstate`, `pid` |
| `p->state` | `enum procstate` | `kernel/proc.h:89` | Giữ `p->lock` | 1 trong 6 trạng thái: `UNUSED..ZOMBIE` |
| `p->pid` | `int` | `kernel/proc.h:93` | Giữ `p->lock` | Định danh tiến trình (in ở đầu dòng trace) |
| `p->parent` | `struct proc *` | `kernel/proc.h:96` | Giữ `wait_lock` | Con trỏ tới tiến trình cha |
| `p->kstack` | `uint64` | `kernel/proc.h:99` | Private | Địa chỉ ảo đáy Kernel Stack (4KB) của tiến trình |
| `p->sz` | `uint64` | `kernel/proc.h:100` | Private | Kích thước vùng nhớ User (byte) |
| `p->pagetable` | `pagetable_t` | `kernel/proc.h:101` | Private | Bảng phân trang User riêng của tiến trình |
| `p->trapframe` | `struct trapframe *` | `kernel/proc.h:102` | Private | Con trỏ tới trang vật lý 4KB lưu 31 thanh ghi User + metadata kernel |
| `p->context` | `struct context` | `kernel/proc.h:103` | Private | Lưu 14 thanh ghi callee-saved khi `swtch()` giữa tiến trình & scheduler |
| `p->ofile[NOFILE]` | `struct file *[16]` | `kernel/proc.h:104` | Private | Bảng File Descriptor (0=stdin, 1=stdout, 2=stderr, 3..15) |
| `p->cwd` | `struct inode *` | `kernel/proc.h:105` | Private | Thư mục làm việc hiện tại (Current Working Directory) |
| `p->name[16]` | `char[16]` | `kernel/proc.h:106` | Private | Tên tiến trình phục vụ debug (`unknown sys call`, `procdump`) |
| **`p->trace_mask`** | **`int`** | **`kernel/proc.h:107`** | **Private** | **Bitmask 32-bit lưu danh sách syscall đang bật trace** |
| `p->trapframe->a0` | `uint64` (offset `112`) | `kernel/proc.h:58` | Private | Chứa đối số 0 khi vào kernel; bị ghi đè bởi return value khi ra |
| `p->trapframe->a7` | `uint64` (offset `168`) | `kernel/proc.h:65` | Private | Chứa số hiệu syscall (`1..22`) do `usys.S` nạp vào |
| `p->trapframe->epc` | `uint64` (offset `24`) | `kernel/proc.h:47` | Private | Chứa địa chỉ lệnh kế tiếp ở User Space |
| `syscalls[]` | `static uint64 (*[])(void)` | `kernel/syscall.c:108` | File-static | Bảng 23 con trỏ hàm điều phối syscall |
| `syscall_names[]` | `static char *[]` | `kernel/syscall.c:133` | File-static | Bảng 23 chuỗi tên syscall dùng cho `printf` |
| `pr` | `static struct { lock, locking }` | `kernel/printf.c:21` | File-static | Khóa ngăn trộn chữ giữa các CPU khi gọi Kernel `printf` |
| `num` | `int` | `kernel/syscall.c:161` | Local stack | Số hiệu syscall lấy từ `p->trapframe->a7` |
| `mask` | `int` | `kernel/sysproc.c:98` | Local stack | Giá trị bitmask lấy từ `argint(0, &mask)` |
| `np` | `struct proc *` | `kernel/proc.c:286` | Local stack | Con trỏ tới tiến trình con mới tạo trong `fork()` |
| `nargv[MAXARG]` | `char *[32]` | `user/trace.c:10` | User stack | Mảng đối số truyền cho `exec()` trong `user/trace.c` |

## 16. Bảng tra cứu toàn bộ Hàm & Macro

| Tên | File : Dòng | Vai trò & Hoạt động cốt lõi | Ai gọi? |
| :--- | :--- | :--- | :--- |
| `SYS_trace` (`22`) | `kernel/syscall.h:23` | Số hiệu syscall `trace` | `user/usys.S`, `kernel/syscall.c` |
| `NELEM(x)` | `kernel/defs.h:189` | `sizeof(x)/sizeof((x)[0])` — đếm số phần tử mảng tĩnh (`23`) | `syscall()`, `sys_exec()`, `procdump()` |
| `PGSIZE` (`4096`), `MAXVA` (`2^38`) | `kernel/riscv.h:354,382` | Kích thước 1 trang nhớ và giới hạn địa chỉ ảo Sv39 | Toàn bộ kernel |
| `TRAMPOLINE`, `TRAPFRAME`, `KSTACK(p)` | `kernel/memlayout.h:44,48,59` | Địa chỉ ảo cố định đỉnh không gian nhớ | `vm.c`, `proc.c`, `trap.c`, `trampoline.S` |
| `NPROC` (`64`), `NCPU` (`8`), `NOFILE` (`16`), `MAXARG` (`32`) | `kernel/param.h:1,2,3,8` | Các hằng số giới hạn tài nguyên hệ thống | `proc.c`, `exec.c`, `trace.c` |
| `trace(int)` | `user/user.h:25` + `user/usys.S` | Assembly stub nạp `a7 = 22`, gọi `ecall`, `ret` | `user/trace.c:17` |
| `atoi(const char *)` | `user/ulib.c:99` | Chuyển chuỗi số thập phân không âm sang `int` | `user/trace.c:17` |
| `uservec` / `userret` | `kernel/trampoline.S:22,101` | Lưu/khôi phục 31 thanh ghi User, đổi `satp`, xóa TLB (`sfence.vma`), nhảy vào `usertrap` / `sret` | Phần cứng (`stvec`) / `usertrapret()` |
| `usertrap()` / `usertrapret()` | `kernel/trap.c:37,90` | Xử lý trap từ U-Mode (`scause==8`, `epc+=4`, `intr_on()`, `syscall()`), thiết lập `sstatus`/`sepc`/`stvec` để về U-Mode | `uservec` / `usertrap()`, `forkret()` |
| `syscall()` | `kernel/syscall.c:159` | Đọc `a7`, kiểm tra biên, gọi `syscalls[num]()`, lưu `a0`, kiểm tra `trace_mask`, in log | `usertrap()` (`trap.c:67`) |
| `sys_trace()` | `kernel/sysproc.c:96` | Đọc `mask` qua `argint(0, &mask)`, gán `myproc()->trace_mask = mask`, trả về `0` | `syscall()` qua `syscalls[22]()` |
| `argraw()` / `argint()` / `argaddr()` / `argstr()` | `kernel/syscall.c:34,57,66,75` | Đọc đối số syscall an toàn từ `p->trapframe->a0..a5` (và `copyinstr` cho chuỗi) | Các hàm `sys_*()` |
| `copyin()` / `copyout()` / `copyinstr()` | `kernel/vm.c:425,387,451` | Sao chép bộ nhớ an toàn giữa User Page Table và Kernel (kiểm tra `PTE_V`, `PTE_U`, `PTE_W`) | `fetchaddr`, `fetchstr`, `exec`, `wait`, `fileread` |
| `cpuid()` / `mycpu()` / `myproc()` | `kernel/proc.c:65,74,83` | Đọc `tp` lấy `hartid` $\rightarrow$ `&cpus[id]` $\rightarrow$ `c->proc` (bọc trong `push_off`/`pop_off`) | Toàn bộ kernel |
| `allocproc()` / `freeproc()` | `kernel/proc.c:110,158` | Cấp phát & thu hồi slot trong `proc[64]`, khởi tạo/xóa `trace_mask = 0` | `fork()`, `userinit()`, `wait()` |
| `fork()` | `kernel/proc.c:283` | Nhân bản tiến trình, đặt `np->trapframe->a0 = 0`, copy `np->trace_mask = p->trace_mask` | `sys_fork()` |
| `exec()` | `kernel/exec.c:23` | Nạp ELF mới, dựng Page Table & Stack mới, giữ nguyên `struct proc` (kể cả `trace_mask`), trả `argc` | `sys_exec()` |
| `scheduler()` / `sched()` / `yield()` / `swtch()` | `kernel/proc.c:451,497,518` & `swtch.S` | Lập lịch Round-Robin đa lõi và chuyển ngữ cảnh 14 thanh ghi callee-saved | `main()`, `usertrap()`, `exit()`, `sleep()` |
| `forkret()` | `kernel/proc.c:530` | Điểm chạy đầu tiên của tiến trình con sau `swtch()`: nhả `p->lock` và gọi thẳng `usertrapret()` | `swtch()` (từ `scheduler()`) |
| `acquire()` / `release()` / `push_off()` / `pop_off()` | `kernel/spinlock.c:22,47,89,100` | Spinlock nguyên tử `amoswap`, memory barrier `fence`, quản lý tắt/bật ngắt lồng nhau | Toàn bộ kernel |

---

# PHẦN VI: NGÂN HÀNG 45 CÂU HỎI VẤN ĐÁP (TỪ CƠ BẢN ĐẾN CÂU HỎI BẪY & MỞ RỘNG)

## 17. Ngân hàng 45 Câu hỏi Vấn đáp chuẩn 10/10

### Nhóm 1: Kiến trúc RISC-V, Virtual Memory & Trap (Câu 1 – 15)

**Câu 1: System Call là gì? Khác gì Function Call thông thường?**
> Function Call chạy hoàn toàn trong cùng không gian địa chỉ và mức đặc quyền (U-Mode), dùng lệnh `call`/`jal` trên User Stack. System Call là cổng giao tiếp duy nhất cho phép U-Mode yêu cầu Kernel (S-Mode) thực hiện tác vụ đặc quyền, bắt buộc phải kích hoạt trap phần cứng bằng `ecall` để nâng đặc quyền, đổi Page Table và đổi sang Kernel Stack.

**Câu 2: Tại sao User không thể gọi trực tiếp hàm `sys_trace()`?**
> Vì 2 hàng rào bảo vệ phần cứng: (1) `sys_trace` nằm trong Kernel Page Table, không hề được map trong User Page Table; (2) U-Mode không có quyền truy cập trang có `PTE_U = 0`. Nếu gọi trực tiếp sẽ bị phần cứng bắn Page Fault ngay lập tức.

**Câu 3: Khi `ecall` chạy ở U-Mode, phần cứng RISC-V làm chính xác những gì?**
> Nguyên tử thực hiện 4 việc: (1) Lưu `PC` của lệnh `ecall` vào `sepc`; (2) Lưu mode cũ (`0`) vào `sstatus.SPP`, lưu `SIE` vào `SPIE` rồi tắt ngắt (`SIE = 0`); (3) Ghi `scause = 8`; (4) Nâng đặc quyền lên S-Mode và nhảy `PC = stvec` (`uservec`). *(Lưu ý: `ecall` xảy ra ở S-Mode chứ không nhảy vào M-Mode là nhờ `start.c:31` đã cấu hình `w_medeleg(0xffff)` lúc boot!).*

**Câu 4: Tại sao `TRAMPOLINE` phải được map ở CÙNG một địa chỉ ảo (`MAXVA - PGSIZE`) trong cả User Page Table và Kernel Page Table?**
> Vì ngay khi `uservec` thực thi lệnh `csrw satp, t1` (`trampoline.S:92`) để đổi từ User Page Table sang Kernel Page Table, thanh ghi `PC` vẫn đang tăng tuần tự sang lệnh tiếp theo (`sfence.vma`). Nếu `trampoline.S` nằm ở 2 địa chỉ ảo khác nhau giữa 2 Page Table, CPU sẽ lập tức fetch nhầm lệnh rác hoặc bắn Instruction Page Fault!

**Câu 5: Tại sao cả `TRAMPOLINE` và `TRAPFRAME` đều có `PTE_U = 0` trong User Page Table?**
> Để ngăn mã User độc hại tự đọc/sửa `trapframe` hoặc nhảy trực tiếp vào `trampoline` khi đang ở U-Mode. Khi `ecall` xảy ra, phần cứng nâng CPU lên S-Mode **trước** khi nhảy vào `uservec`, nên CPU đang ở S-Mode hoàn toàn có quyền truy cập 2 trang `PTE_U = 0` này dù vẫn đang dùng User Page Table!

**Câu 6: Tại sao trong `trampoline.S`, lệnh `csrw satp` lại được kẹp giữa HAI lệnh `sfence.vma zero, zero`?**
> Lệnh `sfence.vma` **trước** `csrw satp` đảm bảo mọi lệnh `sd`/`ld` (như lưu 31 thanh ghi vào `TRAPFRAME`) hoàn tất xong xuôi trên Page Table cũ. Lệnh `sfence.vma` **sau** `csrw satp` xóa sạch toàn bộ entry cũ (stale entries) còn đọng trong TLB để mọi truy cập bộ nhớ về sau dùng đúng Page Table mới.

**Câu 7: Tại sao `uservec` phải dùng CSR `sscratch` để lưu `a0`?**
> Vì `uservec` cần 1 thanh ghi chứa địa chỉ `TRAPFRAME` làm địa chỉ nền (`sd reg, offset(a0)`). Nếu ghi đè `a0` ngay lập tức sẽ làm mất đối số thứ 0 của User. Nên nó cất `a0` vào `sscratch`, lưu 30 thanh ghi kia, cuối cùng lấy `sscratch` ra cất vào `112(a0)` (`trapframe->a0`).

**Câu 8: Tại sao `usertrap()` phải chạy `p->trapframe->epc += 4;`?**
> Vì `sepc` lưu địa chỉ của chính lệnh `ecall` (mỗi lệnh chuẩn RISC-V dài 4 byte). Không cộng 4 thì khi `sret` quay về User, CPU sẽ lặp vô tận đúng lệnh `ecall` đó! Cộng 4 giúp CPU nhảy sang lệnh kế tiếp là `ret` trong `user/usys.S`.

**Câu 9: Tại sao `usertrap()` phải đổi `w_stvec((uint64)kernelvec)` rồi mới bật `intr_on()`?**
> Vì trong Kernel, CPU đang dùng Kernel Page Table và Kernel Stack. Nếu ngắt xảy ra mà `stvec` vẫn trỏ tới `uservec` (vốn thiết kế cho User Page Table & User Stack), hệ thống sẽ crash ngay! Phải đổi sang `kernelvec` trước, đồng thời lưu xong `sepc` và kiểm tra xong `scause`, rồi mới được phép `intr_on()`.

**Câu 10: Tại sao `usertrapret()` phải gọi `intr_off()` trước khi đổi `stvec` sang `uservec`?**
> Lý do ngược lại với Câu 9: ngay khi `stvec` bị đổi sang `uservec`, nếu 1 ngắt thiết bị ập tới trước khi kịp `sret` về User Space, CPU đang ở S-Mode sẽ nhảy nhầm vào `uservec` và crash. `intr_off()` khóa ngắt an toàn; còn khi `sret` chạy, bit `SSTATUS_SPIE = 1` sẽ tự động bật lại ngắt đúng khoảnh khắc hạ về U-Mode!

**Câu 11: Tại sao `p->trapframe->kernel_hartid = r_tp()` phải được cập nhật lại mỗi lần trong `usertrapret()`?**
> Vì một tiến trình có thể vào Kernel trên CPU 0, bị `yield()` hoặc `sleep()`, rồi sau đó được `scheduler()` đánh thức và tiếp tục chạy trên CPU 1! Nếu không cập nhật `kernel_hartid = r_tp()` trước khi về User, lần trap kế tiếp `uservec` sẽ nạp nhầm `hartid` cũ (`0`) vào `tp` dù đang chạy trên CPU 1!

**Câu 12: Tại sao `user/usys.pl` lại cần thiết? Tại sao không viết stub bằng C?**
> Vì ngôn ngữ C chuẩn không thể nạp trực tiếp hằng số vào thanh ghi `a7` và gọi lệnh phần cứng `ecall`. `usys.pl` là script Perl tự động sinh ra 22 stub Assembly giống hệt nhau trong `user/usys.S` lúc chạy `make`, vừa sạch vừa không sai sót.

**Câu 13: Tại sao trong `user/usys.S`, hàm `trace:` không hề có lệnh nạp `mask` vào `a0`?**
> Theo RISC-V Calling Convention (ABI), khi `user/trace.c` gọi `trace(atoi(argv[1]))`, trình biên dịch đã tự động đặt tham số đầu tiên vào thanh ghi `a0` trước khi nhảy vào nhãn `trace:` trong `usys.S`.

**Câu 14: Tại sao mọi hàm `sys_*` đều có kiểu `uint64 sys_xxx(void)` không tham số?**
> Vì chúng được lưu chung trong 1 mảng con trỏ hàm `static uint64 (*syscalls[])(void)`. Tham số từ User đã được lưu trong `p->trapframe->a0..a5`, nên mỗi hàm `sys_*` tự lấy tham số của mình bằng `argint`, `argaddr`, `argstr`.

**Câu 15: So sánh `struct trapframe` (31 thanh ghi) và `struct context` (14 thanh ghi)?**
> `trapframe` lưu trạng thái khi chuyển **User $\leftrightarrow$ Kernel** (có thể bị ngắt bất kỳ lúc nào nên phải lưu hết 31 thanh ghi `x1..x31`). `context` lưu trạng thái khi chuyển **Kernel Thread $\leftrightarrow$ Scheduler** qua lời gọi hàm C tường minh `swtch()`; theo RISC-V ABI, compiler đã lo thanh ghi caller-saved nên `swtch()` chỉ cần lưu đúng 14 thanh ghi callee-saved (`ra, sp, s0..s11`).

---

### Nhóm 2: Soi Code Đồ án 0 — Từng biến, từng hàm, từng dòng (Câu 16 – 30)

**Câu 16: Hệ thống có tổng cộng mấy file thay đổi trong `.patch`? Kể tên và vai trò từng file?**
> Đúng **8 file**: `kernel/syscall.h` (`SYS_trace = 22`), `user/user.h` (`int trace(int);`), `user/usys.pl` (`entry("trace");`), `kernel/proc.h` (`int trace_mask;`), `kernel/proc.c` (`allocproc`, `freeproc`, `fork`), `kernel/sysproc.c` (`sys_trace`), `kernel/syscall.c` (`extern`, `syscalls[]`, `syscall_names[]`, logic in log trong `syscall()`), `Makefile` (thêm `$U/_trace\` vào `UPROGS`).

**Câu 17: Tại sao `user/trace.c` không nằm trong file `.patch`?**
> Vì nhánh `origin/syscall` của `xv6-labs-2024` đã cung cấp sẵn file `user/trace.c`. Nhóm không chỉnh sửa nó, chỉ đăng ký `$U/_trace\` vào `Makefile` để biên dịch và đưa vào `fs.img`.

**Câu 18: Giải thích chi tiết từng bước `user/trace.c` làm gì khi gõ `trace 32 grep hello README`?**
> `argc = 5`, `argv = ["trace", "32", "grep", "hello", "README"]`. Dòng 12 kiểm tra `argc >= 3` và `argv[1][0]` là chữ số `'0'..'9'`. Dòng 17 gọi `trace(atoi("32"))` tức `trace(32)`. Dòng 22–25 chép `argv[2..4]` sang `nargv = ["grep", "hello", "README", 0]`. Dòng 26 gọi `exec("grep", nargv)`. Nếu `exec` thành công, không bao giờ quay lại dòng 27.

**Câu 19: Tại sao lưu `trace_mask` trong `struct proc` mà không dùng biến toàn cục trong `syscall.c`?**
> Vì đề bài yêu cầu chỉ trace tiến trình gọi nó và các con được `fork()` sau đó, không ảnh hưởng tiến trình khác (`sh`, `init`, tiến trình độc lập). Mỗi tiến trình có một `struct proc` riêng nên đặt trong `struct proc` đảm bảo cô lập tuyệt đối.

**Câu 20: Tại sao phải đặt `p->trace_mask = 0;` ở cả `allocproc()` lẫn `freeproc()`?**
> `allocproc()` đảm bảo tiến trình mới tạo luôn bắt đầu với `trace_mask = 0`. `freeproc()` dọn sạch trạng thái cũ trước khi trả slot về `UNUSED` (lập trình phòng thủ giống `p->pid = 0`, `p->killed = 0`, `p->xstate = 0`).

**Câu 21: Tại sao phải thêm `np->trace_mask = p->trace_mask;` trong `fork()`?**
> Vì `fork()` gọi `allocproc()` vốn gán `np->trace_mask = 0`. Nếu không copy tường minh, tiến trình con sẽ bị mất mask của cha và fail test kế thừa `trace 2 usertests forkforkfork`.

**Câu 22: Tại sao không cần sửa `kernel/exec.c` mà `trace_mask` vẫn còn nguyên sau `exec()`?**
> Vì `exec()` chỉ thay thế hình ảnh bộ nhớ User (`p->pagetable`, `p->sz`, `epc`, `sp`) và `p->name`, còn `struct proc` và PID vẫn là chính tiến trình cũ $\rightarrow$ `p->trace_mask` tự động được bảo toàn!

**Câu 23: Tại sao đặt `sys_trace()` trong `kernel/sysproc.c` chứ không phải `kernel/sysfile.c`?**
> `sysfile.c` chứa các syscall thao tác với file/FS (`open`, `read`, `exec`...), còn `sysproc.c` chứa các syscall thao tác với tiến trình (`fork`, `exit`, `kill`, `getpid`...). `sys_trace` sửa trường `trace_mask` của `struct proc` nên đặt ở `sysproc.c` đúng chuẩn thiết kế xv6.

**Câu 24: `argint(0, &mask)` bên trong chạy như thế nào?**
> Trong `kernel/syscall.c:57`, `argint(0, &mask)` gọi `argraw(0)`, hàm này gọi `myproc()` rồi `switch(0)` trả về `p->trapframe->a0` (kiểu `uint64`), sau đó gán vào `*ip` (tức biến `int mask`).

**Câu 25: Tại sao `myproc()` phải bọc trong `push_off()` và `pop_off()`?**
> Để tắt ngắt tạm thời trong lúc đọc `cpuid()` (thanh ghi `tp`) và tra `cpus[id].proc`. Nếu không tắt ngắt, timer interrupt có thể chen vào giữa 2 dòng này và chuyển tiến trình sang lõi CPU khác, khiến `myproc()` đọc nhầm `struct proc*` của CPU cũ!

**Câu 26: Ý nghĩa của `NELEM(syscalls)` trong `kernel/syscall.c:165`?**
> Định nghĩa tại `kernel/defs.h:189`: `#define NELEM(x) (sizeof(x)/sizeof((x)[0]))`. Vì chỉ số lớn nhất là `SYS_trace = 22`, mảng có 23 phần tử (`0..22`) $\rightarrow$ `NELEM(syscalls) == 23`. Dùng để kiểm tra biên chống truy cập ngoài mảng khi `num` không hợp lệ.

**Câu 27: Giải thích cú pháp `static uint64 (*syscalls[])(void)` và `[SYS_trace] sys_trace`?**
> `syscalls` là mảng tĩnh nội bộ file gồm các con trỏ hàm nhận `void` và trả về `uint64`. `[SYS_trace] sys_trace` là cú pháp C99 Designated Initializer đặt con trỏ hàm `sys_trace` vào đúng phần tử chỉ số `22`, bất kể thứ tự khai báo.

**Câu 28: Giải thích biểu thức `(p->trace_mask >> num) & 1`?**
> Dịch phải `trace_mask` đi `num` bit để đưa bit đại diện cho syscall `num` về vị trí bit 0 (LSB), rồi AND với `1` để chỉ giữ lại bit đó (`1` = bật trace, `0` = tắt). An toàn tuyệt đối với $1 \le \text{num} \le 22$, kể cả khi `trace_mask` âm.

**Câu 29: Tại sao bắt buộc phải ép kiểu `(int)p->trapframe->a0` trong `printf`?**
> Hai lý do: (1) `a0` là `uint64` còn format là `%d` (`int`); GCC bật `-Wall -Werror` + `__attribute__((format(printf, 1, 2)))` nên không ép kiểu sẽ lỗi biên dịch; (2) khi syscall thất bại trả về `-1` (`0xFFFFFFFFFFFFFFFF`), ép sang `(int)` in đúng `-1` thay vì số dương khổng lồ `18446744073709551615`.

**Câu 30: Kernel `printf` khác gì User `printf`?**
> Kernel `printf` (`kernel/printf.c`) chạy trong S-Mode, giữ khóa `pr.lock` và đẩy thẳng từng byte ra thanh ghi MMIO của UART0 (`consputc` $\rightarrow$ `uartputc_sync`). User `printf` (`user/printf.c`) chạy ở U-Mode, bên trong nó gọi system call `write(1, ...)` để nhờ Kernel in ra màn hình.

---

### Nhóm 3: Câu hỏi Bẫy, Edge Cases & "Giả sử sửa code thì sao?" (Câu 31 – 45)

**Câu 31 (BẪY #1): Tại sao `trace 2147483647 grep hello README` bật bit `SYS_exit` nhưng KHÔNG in `syscall exit`?**
> Vì `sys_exit()` gọi `exit(n)` (`kernel/proc.c:353`), hàm này chuyển tiến trình sang `ZOMBIE` và gọi `sched()` chuyển sang `scheduler()` vĩnh viễn, **không bao giờ return** về `syscall()`. Do đó dòng `if((p->trace_mask >> num) & 1) printf(...)` nằm sau `syscalls[num]()` không bao giờ chạy với `exit`.

**Câu 32 (BẪY #2): Tại sao trong `trace 2 usertests forkforkfork`, tiến trình con kế thừa `trace_mask = 2` nhưng KHÔNG in `4: syscall fork -> 0`?**
> Vì tiến trình con lần đầu chạy qua đường `scheduler() -> swtch() -> forkret() -> usertrapret() -> sret` với `np->trapframe->a0 = 0`, hoàn toàn **không đi qua hàm `syscall()`** trong lần `fork()` sinh ra nó! Nó chỉ in khi chính nó tự gọi `fork()` tạo thế hệ tiếp theo.

**Câu 33 (BẪY #3): Tại sao `syscall exec -> 3` mà không phải `-> 0`?**
> Xem `kernel/exec.c:131`: `return argc;`. `exec()` cố tình trả về `argc` (`3` vì `["grep", "hello", "README"]`) để `syscall()` lưu vào `p->trapframe->a0`, trở thành tham số đầu tiên `argc` của hàm `main(int argc, char *argv[])` trong `grep`!

**Câu 34 (BẪY #4): Tại sao `syscall open -> 3`?**
> Vì `user/init.c:19-24` đã mở `console` cho `fd = 0`, `dup(0)` ra `fd = 1` và `fd = 2`, và truyền thừa cho `sh` $\rightarrow$ `trace` $\rightarrow$ `grep`. Nên `fd` trống nhỏ nhất tiếp theo là `3`.

**Câu 35 (BẪY #5): Tại sao `grep hello README` gọi `read` trả về chính xác `1023`, `966`, `70`, `0`?**
> Trong `user/grep.c:8,18`, buffer dài `1024` byte nhưng gọi `read(fd, buf+m, sizeof(buf)-m-1)` để chừa 1 byte cuối cho `'\0'`. Lần 1 (`m=0`): đọc `1023` byte; còn dư `57` byte dòng chưa gặp `'\n'` dời về đầu `buf` (`m=57`). Lần 2: đọc `1024 - 57 - 1 = 966` byte. Lần 3: đọc nốt `70` byte cuối của file `README` (2059 byte). Lần 4: EOF $\rightarrow$ `0`.

**Câu 36 (BẪY #6): Nếu dời `if((p->trace_mask >> num) & 1) printf(...)` lên TRƯỚC `p->trapframe->a0 = syscalls[num]();` thì sao?**
> 3 lỗi nghiêm trọng: (1) In nhầm đối số `arg0` thay vì giá trị trả về; (2) `trace(2147483647)` sẽ không tự in `syscall trace -> 0` vì `p->trace_mask` lúc đó vẫn là `0`; (3) `exit` lại bị in ra trước khi tiến trình thoát.

**Câu 37 (BẪY #7): Tại sao truy cập `p->trace_mask` không cần `acquire(&p->lock)`?**
> `trace_mask` thuộc vùng riêng tư của tiến trình (`kernel/proc.h:98`). Khi `RUNNING`, chỉ duy nhất 1 CPU chạy tiến trình đó tự đọc/ghi `p->trace_mask`. Lúc tạo (`allocproc`), hủy (`freeproc`) và nhân bản (`fork`), `np->lock` đều đang được giữ sẵn và `np` chưa ở trạng thái `RUNNABLE` $\rightarrow$ không bao giờ có race condition.

**Câu 38 (BẪY #8): Nếu hai tiến trình cha và con trên 2 CPU khác nhau gọi `syscall()` cùng lúc, log `printf` có bị trộn chữ cái không?**
> Không bị trộn ký tự trong cùng 1 dòng vì Kernel `printf` (`kernel/printf.c:72`) giữ spinlock `pr.lock` trọn vẹn cả câu `printf("%d: syscall %s -> %d\n", ...)`. Nhưng thứ tự dòng của cha và dòng của con có thể xen kẽ nhau.

**Câu 39 (GIẢ SỬ): Điều gì xảy ra nếu chương trình User gọi `trace(32)` rồi gọi tiếp `trace(128)`, và sau đó gọi `trace(0)`?**
> Vì `sys_trace()` dùng phép gán `myproc()->trace_mask = mask;` (ghi đè), nên sau `trace(128)` chỉ còn trace `exec` (mất trace `read`), và sau `trace(0)` thì tắt hoàn toàn việc trace.

**Câu 40 (GIẢ SỬ): Nếu User cố tình viết Assembly nạp `a7 = 999` hoặc `a7 = 0` hoặc `a7 = -1` rồi `ecall` thì Kernel có bị crash không?**
> Không! Điều kiện `if(num > 0 && num < NELEM(syscalls) && syscalls[num])` chặn mọi giá trị ngoài `1..22`, nhảy sang `else` in `unknown sys call`, trả `a0 = -1`, không bao giờ đọc ngoài mảng `syscalls[]` hay `syscall_names[]`.

**Câu 41 (GIẢ SỬ): Nếu trong `user/trace.c` gõ `trace 32 khongtontai` (lệnh không tồn tại) thì output ra sao?**
> `trace(32)` vẫn thành công (set `trace_mask = 32`). Sau đó `exec("khongtontai", ...)` thất bại (`namei` trả về `0`) và trả về `-1` (vì bit `SYS_exec = 7` không bật trong mask `32` nên không in log `exec`). Chương trình `trace` rơi xuống dòng 27 in `trace: exec failed` rồi `exit(0)`. (Nếu dùng `trace 2147483647 khongtontai` thì sẽ in `syscall exec -> -1` rồi `syscall write -> ...` khi in dòng báo lỗi!).

**Câu 42 (MỞ RỘNG): Nếu thầy yêu cầu in thêm đối số đầu tiên của syscall (ví dụ `3: syscall read(3) -> 1023`), phải sửa thế nào để không bị sai?**
> **Tuyệt đối không** đọc `p->trapframe->a0` sau khi gọi `syscalls[num]()`, vì `p->trapframe->a0 = syscalls[num]();` đã ghi đè mất đối số 0! Phải lưu `uint64 arg0 = p->trapframe->a0;` **TRƯỚC** khi gọi `syscalls[num]()`, rồi sau khi gọi xong mới in cả `arg0` và `(int)p->trapframe->a0`. (Nếu muốn in chuỗi cho `open`/`exec` thì còn phải gọi `fetchstr` trước khi `exec` thay đổi `p->pagetable`!).

**Câu 43 (MỞ RỘNG): Nếu thầy yêu cầu in luôn cả `syscall exit` khi `SYS_exit` được bật trong mask thì sửa ở đâu?**
> Vì `sys_exit()` không bao giờ return về `syscall()`, ta phải kiểm tra `if((p->trace_mask >> SYS_exit) & 1)` ngay trong `sys_exit()` (trước dòng `exit(n);`) hoặc ngay trước `syscalls[num]()` khi `num == SYS_exit`, in `printf("%d: syscall exit -> %d\n", p->pid, n);` (hoặc `-> 0`).

**Câu 44 (MỞ RỘNG): Tại sao trong `user/trace.c:22-25` lại có một lỗi biên nhỏ tiềm ẩn trong chính code mẫu của MIT?**
> Nhìn kỹ `user/trace.c:22-25`:
> ```c
> for(i = 2; i < argc && i < MAXARG; i++){
>   nargv[i-2] = argv[i];
> }
> nargv[argc-2] = 0;
> ```
> Nếu `argc > MAXARG` (dù thực tế shell `xv6` chặn ở `MAXARG = 32`), thì `argc - 2` có thể $\ge 32$ gây ghi tràn mảng `nargv[MAXARG]`! Cách viết chặt chẽ hơn nữa là dùng `nargv[i-2] = 0;` (dựa vào `i` sau vòng `for`, với điều kiện vòng `for` chặn `i - 2 < MAXARG - 1`). Nêu được chi tiết này chứng tỏ bạn đọc code ở mức cực sâu!

**Câu 45 (TỔNG KẾT OS): Tại sao `trace 32 grep hello README` lại cần `exec` mà không thể tách làm 2 lệnh riêng `$ trace 32` rồi `$ grep hello README`?**
> Vì nếu chạy `$ trace 32` riêng, Shell (`PID 2`) sẽ `fork()` ra con `PID 3`, `PID 3` bật `trace_mask = 32` trên chính nó rồi `exit(0)` chết ngay! Shell (`PID 2`) vẫn có `trace_mask = 0`. Lệnh tiếp theo `$ grep hello README` sẽ chạy trên một tiến trình con mới (`PID 4`) sinh từ Shell (`PID 2`), nên `PID 4` có `trace_mask = 0` và không bị trace! Nhờ gọi `trace(mask)` rồi `exec("grep", ...)` trên **cùng một PID 3**, `grep` mới thừa hưởng đúng `trace_mask` đó.

---

## CHECKLIST 90 GIÂY TRƯỚC KHI VÀO PHÒNG VẤN ĐÁP

- [ ] **Boot $\rightarrow$ PID 3:** `entry.S` (`0x80000000`) $\rightarrow$ `start.c` (`medeleg=0xffff`, `tp=hartid`, `mret`) $\rightarrow$ `main.c` (`kinit`, `kvminit`, `procinit`, `userinit`) $\rightarrow$ PID 1 (`init`: mở `fd 0,1,2`) $\rightarrow$ PID 2 (`sh`) $\rightarrow$ PID 3 (`trace` $\rightarrow$ `grep`).
- [ ] **8 file trong `.patch`:** `syscall.h`, `user.h`, `usys.pl`, `proc.h`, `proc.c` (`allocproc`/`freeproc`/`fork`), `sysproc.c`, `syscall.c`, `Makefile`. (`user/trace.c` có sẵn ở nhánh `syscall`).
- [ ] **Luồng khứ hồi System Call:** `trace.c` $\rightarrow$ `usys.S` (`li a7, 22; ecall`) $\rightarrow$ `trampoline.S` (`uservec`: `sscratch`, lưu 31 reg, đổi `satp` + 2×`sfence.vma`) $\rightarrow$ `trap.c` (`usertrap`: `stvec=kernelvec`, `scause==8`, `epc+=4`, `intr_on()`) $\rightarrow$ `syscall.c` (`syscalls[22]()` = `sys_trace` $\rightarrow$ `argint(0, &mask)` $\rightarrow$ `myproc()->trace_mask = mask`) $\rightarrow$ `if((p->trace_mask >> num) & 1) printf(..., (int)p->trapframe->a0)` $\rightarrow$ `usertrapret` (`intr_off`, `stvec=uservec`, `SPP=0`, `SPIE=1`) $\rightarrow$ `userret` (`sret`).
- [ ] **Phân biệt chuẩn chuyên gia:** `trapframe` (31 reg, U$\leftrightarrow$S) vs `context`/`swtch.S` (14 reg callee-saved, Kernel$\leftrightarrow$Scheduler); `trace_mask` thuộc vùng private không cần `p->lock`; Kernel `printf` dùng `pr.lock` nên không trộn chữ.
- [ ] **5 câu bẫy kinh điển:** (1) `exec -> 3` vì trả `argc`; (2) `open -> 3` vì `0,1,2` là console; (3) `read -> 1023, 966, 70, 0` vì `buf[1024]` chừa 1 byte `'\0'` + 57 byte dư dòng; (4) `exit` không bao giờ in vì gọi `sched()` không return; (5) con `fork()` không in `fork -> 0` vì đi qua `forkret() -> usertrapret()`, bỏ qua `syscall()`.
