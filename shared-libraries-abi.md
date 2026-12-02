# Shared Libraries (.so), `call`, & ABI — Notes

## 1. What is `.so`?

Ada dua jenis binary:

* **Executable (`.elf`)** — ada `_start`, boleh run sendiri. Taip `./program` terus jalan.
* **Shared Library (`.so`)** — takde `_start`, **can't run standalone**. Cuba run terus kat terminal → Segfault. Macam "toolbox" yang program lain load dan guna.

Contoh `.so` yang kita guna tiap hari tanpa sedar:
* `libc.so` — bila `#include <stdio.h>` untuk pakai `printf`
* `.prx` files dalam PS5 SDK — same concept, Sony's format

### Camne `.so` actually berjalan?

```text
1. Program utama (loader) load fail .so masuk RAM guna dlopen()
2. Dia cari nama function (cth: "solve") dalam symbol table
3. Dia call function tu terus
```

Sebab tu kena tulis `.global solve` kat atas kod — supaya nama `solve` **exported** keluar dan boleh dijumpai program lain. Kalau takde `.global`, symbol tu hidden, loader takkan jumpa.

---

## 2. Caller vs Callee & ABI

Bila dalam C tulis `printf("hello")`, camne CPU tahu kat mana string `"hello"` tu disimpan?

1. **Compiler simpan string** kat satu address dalam RAM (cth: `0x402000`)
2. **ABI (System V AMD64)** — rulebook yang semua compiler dan OS Linux ikut untuk pass arguments:

| Argument | Register |
| :--- | :--- |
| Arg ke-1 | `rdi` |
| Arg ke-2 | `rsi` |
| Arg ke-3 | `rdx` |
| Arg ke-4 | `rcx` (syscall guna `r10`) |

3. Caller letak nilai dalam registers tu, pastu `call` function.

### Actual flow

```text
LOADER (Caller)                              FAIL .so (Callee)
─────────────────────────────────────        ─────────────────────
mov rdi, 0x402000  ← pointer ke data
mov rsi, 60        ← length
call solve  ───────────────────────────────► solve:
                                                 # CPU landing kat sini!
                                                 # rdi & rsi dah ada isi
                                                 # ready to use
```

Tak perlu tulis `call solve` dalam kod sendiri — sebab kod kita **adalah** badan function `solve` tu. Kalau letak `call solve` dalam `solve:`, dia panggil diri sendiri sampai infinite loop.

---

## 3. Camne `call <target>` Buat Behind the Scenes

Function macam `solve` atau `printf` wujud **satu salinan je** dalam RAM, tapi boleh dipanggil dari banyak tempat berbeza.

```text
Program dalam RAM:

0x1000: call solve   ──┐
...                    │
0x1020: call solve   ──┤──────────────────► 0x9000: solve:
...                    │                              # one copy in RAM
0x1040: call solve   ──┘                              # semua caller
                                                      # lompat ke sini
```

Problem: lepas function siap, CPU nak balik ke mana? Each `call` datang dari address berbeza.

**Solution: `call` buat 2 benda serentak**

```text
Before call solve:                     After call solve executes:

STACK                                  STACK
┌──────────────┐  ← rsp               ┌──────────────┐
│   ...        │                       │   ...        │
└──────────────┘                       ├──────────────┤  ← rsp (turun 8 bytes)
                                       │  0x1005      │  ← return address
                                       │  (next line  │     (address lepas call)
                                       │  after call) │
                                       └──────────────┘

                                       CPU terus JMP ke solve:
```

Simple way to remember: `call target` = **push return_address** + **jmp target**

Dan bila function siap, `ret` = **pop return_address** + **jmp balik situ**

```text
MASA `call` EXECUTE:
 1. rsp = rsp - 8                   ← stack grows down
 2. [rsp] = address_lepas_call      ← save return address
 3. rip = address_of_solve          ← jump into function

MASA `ret` EXECUTE (kalau ada):
 1. rip = [rsp]                     ← read return address from stack
 2. rsp = rsp + 8                   ← stack shrinks back
 3. CPU resume dari return address  ← balik ke caller
```

*(Dalam contoh simple `.so`, kita tak guna `ret` — terus `exit` syscall je untuk close program.)*

---

## 4. Register Shuffle: `solve` ABI → `write` Syscall

`sys_write` perlukan **3 arguments**:

```text
write(fd, buf, count)
  rdi = fd     → 1 (stdout)
  rsi = buf    → pointer ke data
  rdx = count  → berapa bytes nak print
```

Masalah: loader call `solve` dengan susunan lain — `rdi` = pointer, `rsi` = length. Kita kena **reshuffle** registers supaya match apa yang `write` expect:

| Register | Masa masuk `solve:` | Yang `write` syscall perlukan |
| :--- | :--- | :--- |
| `rax` | (kosong) | `1` (sys_write) |
| `rdi` | pointer ke data | `1` (fd = stdout) |
| `rsi` | length | pointer ke data (dari `rdi`) |
| `rdx` | (kosong) | length (dari `rsi`) |

**Urutan wajib:** `mov rdx, rsi` **DULU** baru `mov rsi, rdi`.

Kalau terbalik — `mov rsi, rdi` dulu — nilai `rsi` (length) hilang tertimpa pointer. `rdx` jadi sampah.

```text
BETUL:                          SALAH:
mov rdx, rsi  ← save length    mov rsi, rdi  ← rsi = pointer, length hilang!
mov rsi, rdi  ← rsi = pointer  mov rdx, rsi  ← rdx = pointer jugak (wrong)
```

---

## 5. Contoh: `printf` dalam Assembly

### `lea` — Load Effective Address

Sebelum tengok contoh, kena faham `lea` dulu sebab dia selalu appear bila deal dengan strings.

`lea` = compute address dan simpan dalam register — **tak dereference**, even walaupun ada `[]`:

```asm
mov rdi, [rax]    # [] = dereference → pergi ambil VALUE kat address rax
lea rdi, [rax]    # [] = tipu       → just copy ADDRESS rax masuk rdi
```

`[]` kat `lea` ni historical x86 thing — dia just bermaksud "expression inside", bukan "go read memory". `lea` will **always** return an address, never the value at that address.

```asm
lea rdi, [rip + msg]   # rdi = address of msg  ← pointer, siap nak pass ke printf
mov rdi, [rip + msg]   # rdi = value AT msg    ← baca isi memory (wrong untuk string)
```

`[rip + msg]` specifically — `rip` = current instruction pointer, `msg` = offset. Assembler compute absolute address dari relative offset supaya position-independent (works regardless of where binary loaded in memory).

---

`printf("hello\n")` — string kena ada kat somewhere dalam memory, then pass pointer tu ke `rdi`:

```asm
.intel_syntax noprefix
.global _start

.section .data
msg: .string "hello\n"     # string stored kat .data section

.section .text
_start:
    lea rdi, [rip + msg]   # rdi = pointer ke "hello\n"
    xor eax, eax           # rax = 0 (printf: no float args)
    call printf

    mov rdi, 0
    mov rax, 60
    syscall
```

`printf` dengan format string + argument:

```asm
.section .data
fmt: .string "value: %d\n"

.section .text
    lea rdi, [rip + fmt]   # arg 1 = format string
    mov rsi, 42            # arg 2 = value untuk %d
    xor eax, eax           # no float args
    call printf
```

`printf` follow ABI sama — `rdi` = arg 1, `rsi` = arg 2, dll. Beza dia dengan `sys_write`: printf is a **C library function** (guna `call`), bukan syscall terus. Dia handle format string internally sebelum eventually call `sys_write`.

```text
printf("hello") → libc printf → sys_write(1, "hello", 5)
                   (C library)    (actual kernel call)
```

---

## 6. Full Code

```asm
.intel_syntax noprefix
.global solve               # export symbol supaya loader boleh jumpa

solve:                      # entry: rdi = pointer, rsi = length
    mov rdx, rsi            # 1. save length ke rdx dulu
    mov rsi, rdi            # 2. pointer pindah ke rsi
    mov rdi, 1              # 3. fd = 1 (stdout)
    mov rax, 1              # 4. syscall 1 = sys_write
    syscall                 # 5. print ke terminal

    mov rdi, 0              # 6. exit code 0 = success
    mov rax, 60             # 7. syscall 60 = sys_exit
    syscall                 # 8. close program elok
                            #    (kalau takde exit, CPU terlajak ke
                            #    unmapped memory → SIGSEGV)
```

---

## 6. Build & Test

```bash
# assemble jadi object file
as -o /tmp/solution.o /tmp/solution.s

# link dengan -shared untuk hasilkan .so
ld -shared -o /tmp/solution.so /tmp/solution.o

# run dengan loader yang load .so
/usr/local/bin/loader /tmp/solution.so
```

