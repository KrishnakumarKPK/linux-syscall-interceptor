# linux-syscall-interceptor

A Linux kernel module that intercepts selected system calls (e.g., `open`, `read`, `write`) and logs arguments for monitoring or auditing purposes.

## 🚀 Features
- Hooks onto target syscalls within the kernel  
- Logs parameters such as file paths, buffer sizes, and process IDs  
- Modular design: easily extendable to hook additional syscalls  
- Tested on Linux kernel versions 5.x and 6.x

## 🧠 Motivation
This project showcases kernel-level programming skills:
- Working with system call tables
- Developing and loading custom Linux kernel modules
- Monitoring syscall-level behavior for educational or research purposes

## 🖥️ Prerequisites
- Linux system (Ubuntu/Debian recommended)
- Kernel headers installed (`linux-headers-$(uname -r)`)
- `make`, `gcc`, `sudo` access

## 🏗️ Build & Usage
1. Clone the repository:
   ```bash
   git clone https://github.com/KrishnakumarKPK/linux-syscall-interceptor.git
   cd linux-syscall-interceptor
   ```

2. Build the kernel module:
   ```bash
   make
   ```

3. Insert the module:
   ```bash
   sudo insmod syscall_intercept.ko
   ```

4. View logs:
   ```bash
   dmesg | tail -n 50
   # or
   journalctl -k -f
   ```

5. Remove the module:
   ```bash
   sudo rmmod syscall_intercept
   ```



## ✅ Possible Extensions
- Intercept additional syscalls like `execve`, `unlink`, `mkdir`
- Log additional metadata like user IDs or timestamps
- Add filtering based on process name or PID
- Use `kprobes` or `ftrace` for safer, modern syscall tracing

## ⚠️ Disclaimer
Use responsibly. This module inspects and logs kernel-level system behavior, which may include sensitive data. Do not deploy on shared or production systems without permission.

## 📚 References
- [Linux Kernel Module Programming Guide](https://github.com/sysprog21/lkmpg)
- [Syscall Hooking Examples - StackOverflow](https://stackoverflow.com/questions/2103315/linux-kernel-system-call-hooking-example)


