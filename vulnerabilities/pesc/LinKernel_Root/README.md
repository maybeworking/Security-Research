# CVE-2012-0056 — Mempodipper (Linux Local Root)

**Application:** Linux Kernel < 3.2.2 (`/proc/pid/mem` write exploit)
**Type:** Local Privilege Escalation → root
**Platform:** Linux x86 / x64
**EDB:** [35161](https://www.exploit-db.com/exploits/35161)
**Author:** zx2c4

## Vulnerability

A flaw in the Linux kernel's `/proc/pid/mem` handling allows an unprivileged local user to write to arbitrary memory locations in another process, enabling privilege escalation to root.

## Files

| File | Description |
|------|-------------|
| `35161.c` | Exploit source (Mempodipper) |
| `mempodipper` | Pre-compiled binary |

## Usage

```bash
# Compile
gcc -o mempodipper 35161.c

# Run (spawns root shell)
./mempodipper
```

## Check if Vulnerable

```bash
uname -r
# Vulnerable: < 3.2.2
```
