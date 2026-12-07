# `argv`, `envp` & Stack Layout — Notes

Bila program start, kernel dah susun argc/argv/envp kat atas stack sebelum `_start` run. Faham layout ni penting untuk baca environment variables dan debug address mismatches.

---

## 1. Full Stack Layout — `rsp` to `argv` to `envp`

```text
[ HIGH ADDRESS ]
+---------------------------------------------------------+
|  0x7fffffffe200  "FLAG=pwn.college{...}\0"              | <--+
+---------------------------------------------------------+    |
|  0x7fffffffe180  "/challenge/program\0"                 | <--+--+
+---------------------------------------------------------+    |  |
|  ... (metadata & padding)                               |    |  |
+---------------------------------------------------------+    |  |
|  [rsp + 32]  0x0000000000000000  (NULL - end of envp)  |    |  |
+---------------------------------------------------------+    |  |
|  [rsp + 24]  0x7fffffffe200  ----------------------------+---+  |  envp[0]
+---------------------------------------------------------+       |
|  [rsp + 16]  0x0000000000000000  (NULL - end of argv)  |       |
+---------------------------------------------------------+       |
|  [rsp +  8]  0x7fffffffe180  ----------------------------+------+  argv[0]
+---------------------------------------------------------+
|  [rsp +  0]  1  (argc)                                  |  <- rsp
+---------------------------------------------------------+
[ LOW ADDRESS ]
```

Cara baca:
- `mov rsi, [rsp + 8]` ambil pointer dari slot tu, terus ke string `"/challenge/program"`
- `mov rsi, [rsp + 24]` ambil pointer, terus ke `"FLAG=..."`
- NULL `0x0` kat `[rsp + 16]` dan `[rsp + 32]` = pagar tanda senarai habis

Layout fixed untuk `argc == 1`, satu env var:
```text
[rsp + 0]   argc
[rsp + 8]   argv[0]  (nama program)
[rsp + 16]  NULL     (end argv)
[rsp + 24]  envp[0]  (first env var)
[rsp + 32]  NULL     (end envp)
```

---

## 2. `sys_write` Direction — Kenapa Terlajak Print?

`sys_write` baca bytes dari alamat rendah ke tinggi. Kalau print terlalu banyak bytes, dia terlajak ke string sebelah:

```text
[ HIGH ADDRESS ]
+------------------------------------------+  ^
|  "/tmp/your-program\0"  <- terlajak!     |  |  sys_write baca naik
+------------------------------------------+  |  (Low to High)
|  "========================" (padding)    |  |
+------------------------------------------+  |
|  "FLAG=pwn.college{...}\0"               |  |  <- mula print dari sini
+------------------------------------------+
[ LOW ADDRESS ]
```

Kalau nak exact string je, kira panjang dia dan pass sebagai `rdx` — jangan letak nilai besar macam `150` kalau string tu 50 chars je.

---

## 3. `FOO=xxx` Trick — Tolak Stack ke Bawah

Stack diisi dari high ke low. Bila tambah env var besar, semua benda kat bawahnya tertolak turun:

```text
TANPA FOO (env -i)                DENGAN FOO=xxxxxxxxx
[ HIGH ADDRESS ]                  [ HIGH ADDRESS ]
+--------------------+            +--------------------------------+
|  (kosong)          |            |  "FOO=xxxxxxxxxxxxxxxxxxxxx\0" | <- makan ruang
+--------------------+            +--------------------------------+
|  "/challenge/p\0"  | 0xef80     |  "/challenge/p\0"             | 0xef55 <- turun!
+--------------------+            +--------------------------------+
|  pointers & rsp    |            |  pointers & rsp               | <- ikut turun
+--------------------+            +--------------------------------+
```

Formula:
```text
Jumlah bytes FOO = 4 ("FOO=") + bilangan 'x' + 1 ('\0')
```

Kalau nak tolak stack 229 bytes ke bawah, guna 224 'x':
```bash
FOO=$(python3 -c 'print("x" * 224)') /challenge/program
```

---

## 4. `gdb` vs Shell — Kenapa Address Lain?

`gdb` inject env vars sendiri (`LINES=24`, `COLUMNS=80`) kat atas stack — semua address dalam program shift lebih rendah:

```text
DALAM GDB                         DALAM SHELL BIASA
[ HIGH ADDRESS ]                  [ HIGH ADDRESS ]
+--------------------+            +--------------------+
|  LINES=24          | <- gdb     |  (tiada)           |
|  COLUMNS=80        | <- gdb     |                    |
+--------------------+            +--------------------+
|  PATH=..., HOME=.. |            |  PATH=..., HOME=.. |
+--------------------+            +--------------------+
|  argv[0] @ 0xee0   | <- rendah  |  argv[0] @ 0xfca   | <- tinggi
+--------------------+            +--------------------+
```

Fix: tambah `FOO=` yang cukup panjang untuk shift shell address turun sama dengan gdb:
```bash
# Kalau dalam gdb argv[0] @ 0xee0, dalam shell @ 0xfca
# Beza = 0xfca - 0xee0 = 0xea = 234 bytes
# FOO bytes = 234 - 5 (overhead "FOO=\0") = 229 'x'
FOO=$(python3 -c 'print("x" * 229)') /challenge/program
```

---

## 5. Quick Reference

```text
Pointer terminators:
  argv / envp list    -> NULL (8 bytes, 0x0000000000000000)
  string              -> \0  (1 byte, 0x00)

Assemble standalone program (bukan .so):
  as -o /tmp/prog.o /tmp/program.s
  ld -o /tmp/prog /tmp/prog.o      <- jangan -shared flag

Access argv[0]:   mov rax, [rsp + 8]
Access envp[0]:   mov rax, [rsp + 24]  (kalau argc == 1)
General envp[0]:  mov rax, [rsp + (argc+2)*8]
```

---

## 6. Traversing `envp` — Loop Pattern

Kalau nak scan semua env vars (cari specific variable):

```asm
; rsp + 0  = argc
; rsp + 8  = argv[0]
; ...
; rsp + (argc+1)*8 = NULL (end argv)
; rsp + (argc+2)*8 = envp[0]

mov rax, [rsp]           ; argc
add rax, 2               ; skip argc + argv + NULL
lea rsi, [rsp + rax*8]   ; rsi = pointer to envp[0]

env_loop:
    mov rdi, [rsi]       ; load envp[i] pointer
    cmp rdi, 0
    je  env_done         ; NULL = end of envp
    ; ... process string at [rdi]
    add rsi, 8           ; next envp slot
    jmp env_loop

env_done:
```
