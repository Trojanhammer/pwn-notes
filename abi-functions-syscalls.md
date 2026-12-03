# ABI, Functions, Syscalls & Register Preservation — Notes

## 1. Apa Benda ABI?

* **API** — contract kat source code level (cth: tahu cara tulis `printf("Hello")` dalam C)
* **ABI** — rulebook kat machine code level supaya compiled binaries dari compiler berbeza still boleh communicate dengan shared libraries dan Linux Kernel

**4 rules utama System V AMD64 ABI (Linux x86-64):**

1. **Argument registers** — arg 1–6 masuk `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`
2. **Return value** — result function wajib dalam `rax`
3. **Register preservation** — caller-saved vs callee-saved (covered dalam section 4)
4. **Stack alignment** — `rsp` mesti 16-byte aligned sebelum `call`

---

## 2. Library Wrapper vs Raw Syscall

Bila perlu syscall dan bila tak perlu?

* **Tak perlu syscall** — kerja dalam CPU je: arithmetic (`add`, `sub`), compare (`cmp`), loops, `call`/`ret`. Semua jalan dalam CPU tanpa ganggu Kernel.
* **Wajib syscall** — bila nak keluar dari boundary program: print ke screen, baca file, connect network, exit process.

### `printf` / `exit` vs raw syscall

`printf` dan `exit` dalam `libc.so` tu sebenarnya just **wrappers** — kat bawah sekali dia still call syscall jugak:

```text
Code kita (User Space)
        │
        ▼
   call printf          ← C library wrapper dalam libc.so
        │                 (handle format string, buffering, etc.)
        ▼
   syscall              ← libc eventually panggil sys_write ke Kernel
        │
        ▼
   Linux Kernel         ← baru actually print ke screen
```

```text
Code kita (User Space)
        │
        ▼
   mov rax, 1           ← raw syscall terus
   mov rdi, 1
   mov rsi, buf
   mov rdx, len
   syscall              ← ketuk Kernel direct, skip libc
        │
        ▼
   Linux Kernel
```

Kenapa belajar raw syscall? Masa tulis shellcode untuk exploitation, kita tak ada access ke `libc.so` — kena tahu ketuk Kernel terus.

---

## 3. `call` & `ret` Round-Trip

Setiap `call` auto-push return address ke stack. `ret` auto-pop balik supaya CPU tahu nak sambung dari mana.

```text
CALLER                              CALLEE
──────────────────────              ──────────────────────
                                    my_func:
  call my_func  ──────────────────►   # do work
  ← next instruction                  ...
     (return addr)                     ret  ──────────────► balik sini
```

```text
MASA `call` EXECUTE:
  rsp = rsp - 8
  [rsp] = address of next instruction   ← save return address
  rip = address of my_func              ← jump in

MASA `ret` EXECUTE:
  rip = [rsp]                           ← read return address
  rsp = rsp + 8                         ← pop off stack
  CPU resume dari return address        ← back to caller
```

ABI rule: function **wajib** letak return value dalam `rax` sebelum `ret`.

```asm
my_func:
    mov rax, 42    # return value = 42
    ret
```

---

## 4. Call Through Function Pointer (`call reg`)

Kalau address sesuatu function disimpan dalam register, boleh `call reg` terus — tak payah `[]` sebab register tu dah hold address function:

```asm
# rdi = function pointer, rsi = argument untuk function tu

invoke_with_arg:
    mov rax, rdi    # 1. save function pointer ke rax dulu (elak overwrite)
    mov rdi, rsi    # 2. shift argument: rsi → rdi (slot arg 1 ABI)
    call rax        # 3. call function pointer
    ret             # 4. balik ke original caller
```

---

## 5. Caller-Saved vs Callee-Saved Registers

16 general-purpose registers dikongsi semua functions — ABI bahagikan tanggungjawab jaga registers kepada 2 kumpulan:

| Group | Registers | Siapa jaga? | Rule |
| :--- | :--- | :--- | :--- |
| **Caller-Saved** (volatile) | `rax` `rcx` `rdx` `rsi` `rdi` `r8`–`r11` | Caller | Callee bebas overwrite. Kalau caller nak value tu lepas `call`, caller sendiri kena `push` sebelum call dan `pop` lepas. |
| **Callee-Saved** (non-volatile) | `rbx` `rbp` `rsp` `r12`–`r15` | Callee | Callee **wajib** restore value asal sebelum `ret`. Kalau callee nak pakai registers ni, kena `push` kat start dan `pop` sebelum `ret`. |

---

## 6. Stack LIFO — Push & Pop Order

Stack = Last-In, First-Out. Register yang last di-`push` duduk kat top — dia first keluar bila `pop`. Order `pop` **mesti exact mirror reverse** dari `push`:

```text
PUSH ORDER                 STACK LAYOUT              POP ORDER
──────────────             ────────────              ──────────────
1. push rbp                [ rbp ] ← rsp top         1. pop r15  ← first out
2. push rbx                [ rbx ]                   2. pop r14
3. push r12                [ r12 ]                   3. pop r13
4. push r13                [ r13 ]                   4. pop r12
5. push r14                [ r14 ]                   5. pop rbx
6. push r15                [ r15 ]                   6. pop rbp  ← last out
                           [ ret addr ]
```

**Stack alignment tip:** bilangan `push` sebelum `call` kena **genap** (2, 4, 6...) supaya stack kekal 16-byte aligned. Kalau ganjil, functions macam `printf` boleh crash dengan SIGSEGV.

---

## 7. Full Example — Function Jadi Callee & Caller Serentak

```asm
.intel_syntax noprefix
.global process_payload

process_payload:
    # PHASE 1: sebagai CALLEE — save callee-saved registers yang nak guna
    push rbp
    push rbx
    push r12

    mov rbx, 0x1337    # selamat guna rbx & r12, value asal dah backup kat stack
    mov r12, 0x4242

    # PHASE 2: sebagai CALLER — save caller-saved registers sebelum call
    push rcx           # bilangan genap = 16-byte aligned ✓
    push rdx

    call rdi           # call external function (dia mungkin clobber rcx & rdx)

    pop rdx            # restore LIFO order
    pop rcx

    # PHASE 3: sebagai CALLEE semula — restore callee-saved registers
    pop r12            # exact reverse dari Phase 1
    pop rbx
    pop rbp
    ret                # stack top sekarang tepat kat return address asal
```

---

## 8. Build

```bash
as -o module_func.o module_func.s
ld -shared -o module_func.so module_func.o
```
