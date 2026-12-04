# Syscall Flow: Open, Read & Print a File — Notes

Real-world example — open `/flag`, read content, print to terminal. 4 syscalls chained together.

---

## Full Code (Intel syntax)

```asm
; === 1. Build "/flag" string on stack ===
mov BYTE PTR [rsp],     0x2f   ; '/'
mov BYTE PTR [rsp+0x1], 0x66   ; 'f'
mov BYTE PTR [rsp+0x2], 0x6c   ; 'l'
mov BYTE PTR [rsp+0x3], 0x61   ; 'a'
mov BYTE PTR [rsp+0x4], 0x67   ; 'g'
mov BYTE PTR [rsp+0x5], 0x00   ; '\0' null terminator

; === 2. sys_open — open the file ===
mov rdi, rsp    ; arg1 = filename → pointer to "/flag" on stack
mov rsi, 0x0    ; arg2 = flags → 0 = O_RDONLY
mov rax, 0x2    ; syscall 2 = sys_open
syscall         ; rax ← file descriptor (fd), usually 3

; === 3. sys_read — read file contents ===
mov rdi, rax    ; arg1 = fd → take fd from rax (result of open)
mov rsi, rsp    ; arg2 = buf → store content back on stack (reuse same space)
mov rdx, 0x100  ; arg3 = count → read max 256 bytes
mov rax, 0x0    ; syscall 0 = sys_read
syscall         ; rax ← actual bytes read

; === 4. sys_write — print to terminal ===
mov rdx, rax    ; arg3 = count → actual bytes read (from rax)
mov rdi, 0x1    ; arg1 = fd → 1 = stdout
mov rax, 0x1    ; syscall 1 = sys_write  (rsi still holds rsp = buffer)
syscall

; === 5. sys_exit — clean exit ===
mov rax, 0x3c   ; syscall 60 = sys_exit
syscall
```

---

## Step-by-Step Breakdown

### Step 1 — Build `/flag` on stack

String kena ada dalam memory dulu before boleh pass pointer dia ke syscall. Tulis byte-by-byte kat `[rsp]`:

```text
Address:   [rsp]  [rsp+1]  [rsp+2]  [rsp+3]  [rsp+4]  [rsp+5]
Content:   0x2f   0x66     0x6c     0x61     0x67     0x00
           '/'    'f'      'l'      'a'      'g'      '\0'
```

`\0` kat hujung = null terminator. Kernel baca string sampai jumpa `0x00`.

---

### Step 2 — `sys_open` (syscall 2)

```text
rdi = pointer to "/flag"   ← rsp (string tadi kat situ)
rsi = 0                    ← O_RDONLY (read-only mode)
rax = 2                    ← sys_open

after syscall:
rax = 3                    ← file descriptor (fd)
                              (0 = stdin, 1 = stdout, 2 = stderr, 3+ = files)
```

---

### Step 3 — `sys_read` (syscall 0)

```text
rdi = 3      ← fd dari step 2 (ambil dari rax)
rsi = rsp    ← buffer — tulis content file kat sini (overwrite "/flag" string)
rdx = 0x100  ← baca max 256 bytes
rax = 0      ← sys_read

after syscall:
rax = actual bytes read (cth: 40 kalau flag 40 chars)
```

Stack sekarang contain isi file, bukan "/flag" lagi.

---

### Step 4 — `sys_write` (syscall 1)

```text
rdi = 1      ← stdout (screen)
rsi = rsp    ← masih point ke buffer yang ada flag (tak ubah dari step 3)
rdx = rax    ← exact bytes nak print (ambil dari rax result step 3)
rax = 1      ← sys_write

result: flag terpapar kat terminal
```

Key: `rsi` tak perlu diubah — dia masih hold address `rsp` dari step 3.

---

### Step 5 — `sys_exit` (syscall 60)

```asm
mov rax, 0x3c   ; 0x3c = 60 = sys_exit
syscall
```

Kalau takde exit, CPU terlajak ke unmapped memory → SIGSEGV.

---

## Register Flow Summary

```text
Step 1: build string kat [rsp]

Step 2: sys_open
  rdi ← rsp (string pointer)
  rsi ← 0
  rax ← 2
  ─────────────────────────────
  rax → fd (3)

Step 3: sys_read
  rdi ← rax (fd = 3)        ← carry over dari step 2
  rsi ← rsp (buffer)
  rdx ← 0x100
  rax ← 0
  ─────────────────────────────
  rax → bytes read (cth: 40)

Step 4: sys_write
  rdx ← rax (bytes = 40)    ← carry over dari step 3
  rdi ← 1 (stdout)
  rsi ← rsp (still buffer)  ← masih valid dari step 3
  rax ← 1
  ─────────────────────────────
  flag printed to screen

Step 5: sys_exit
  rax ← 0x3c
```

Pattern penting: **result tiap syscall (dalam `rax`) jadi input syscall seterusnya** — fd dari open → rdi untuk read, bytes read → rdx untuk write.
