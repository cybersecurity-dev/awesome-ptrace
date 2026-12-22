<div align="center">
    <p align="center">
        <a href="https://wikipedia.org/wiki/Ptrace">
          <img width="12%" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/Tux.svg" />
        </a>
    </p>

# **`Awesome`** [Ptrace](https://linux.die.net/man/2/ptrace) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
</div>

[![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://elixir.bootlin.com/linux/v6.17/source)
[![YouTube](https://img.shields.io/badge/YouTube-%23FF0000.svg?style=for-the-badge&logo=YouTube&logoColor=white)](https://youtube.com/playlist?list=PLXzEpUaBwViM&si=KdnyovSdGhLsC2ri)
[![Reddit](https://img.shields.io/badge/Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white)](https://www.reddit.com/r/debugging/new/)

> [Ptrace](https://man7.org/linux/man-pages/man2/ptrace.2.html) (an abbreviation of "[process trace](https://elixir.bootlin.com/linux/v6.17/source/kernel/ptrace.c)") is a system call found in Unix and several Unix-like operating systems.

<p align="center">
    <a href="https://github.com/cybersecurity-dev/"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/github.svg" alt="GitHub"></a>
    &nbsp;
    <a href="https://www.youtube.com/@CyberThreatDefence"><img height="25" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/youtube.svg" alt="YouTube"></a>
    &nbsp;
    <a href="https://cyberthreatdefence.com/my_awesome_lists"><img height="20" src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/blog.svg" alt="My Awesome Lists"></a>
    <img src="https://github.com/cybersecurity-dev/cybersecurity-dev/blob/main/assets/bar.gif">
</p>

```mermaid
timeline
    title ptrace - History and Evolution

    1970s : Early Unix process tracing
          : Parent-child debugging model
          : Process memory inspection
          : Execution control

    1979 : Unix Version 7
         : ptrace documented
         : Breakpoint debugging
         : Register and memory access
         : Single-step execution

    1991 : Linux kernel development begins
         : Unix-style process debugging
         : ptrace becomes part of Linux debugging

    1990s : Linux debugging ecosystem
          : GDB integration
          : System-call tracing
          : Process attachment
          : Signal-based execution control

    2000 : Linux 2.3.99 development
         : PTRACE_GETSIGINFO
         : PTRACE_SETSIGINFO
         : Improved signal inspection

    2001 : Linux 2.4.6
         : PTRACE_SETOPTIONS
         : PTRACE_O_TRACESYSGOOD
         : Better syscall-stop identification

    2002 : Linux 2.5 development
         : Fork and clone event tracing
         : Exec event tracing
         : Process lifecycle monitoring

    2004 : Linux 2.6 era
         : Improved thread-aware debugging
         : Wider architecture support
         : System-call tracing improvements

    2010 : Linux 2.6.34
         : PTRACE_GETREGSET
         : PTRACE_SETREGSET
         : Architecture-independent register-set interface

    2012 : Linux 3.4
         : PTRACE_SEIZE
         : PTRACE_INTERRUPT
         : Attachment without immediate process stop
         : Yama ptrace access restrictions

    2012 : Linux 3.5
         : PTRACE_O_TRACESECCOMP
         : Seccomp tracing events
         : Improved sandbox observation

    2013 : Linux 3.8
         : PTRACE_O_EXITKILL
         : Tracee termination when tracer exits

    2013 : Linux 3.10 and 3.11
         : PTRACE_PEEKSIGINFO
         : PTRACE_GETSIGMASK
         : PTRACE_SETSIGMASK
         : Improved signal-state inspection

    2015 : Linux 4.3
         : PTRACE_O_SUSPEND_SECCOMP
         : Privileged checkpoint and restore support
         : Integration with CRIU workflows

    2019 : Linux 5.3
         : PTRACE_GET_SYSCALL_INFO
         : Structured syscall entry and exit information
         : Reduced architecture-specific register decoding

    2020s : Modern Linux tracing
          : GDB and strace
          : Process and thread debugging
          : Malware behavior analysis
          : Security policy enforcement

    2026 : Contemporary ptrace
         : Register and memory inspection
         : Syscall and signal tracing
         : Debugger and sandbox integration
         : Controlled access through Linux security mechanisms
```
## 📖 Contents
- [My Other Awesome Lists](#my-other-awesome-lists)
- [Contributing](#contributing)
- [Contributors](#contributors)

##

### My Other Awesome Lists
You can access the my other awesome lists [here](https://cyberthreatdefence.com/my_awesome_lists)

### Contributing
[Contributions of any kind welcome, just follow the guidelines](contributing.md)!

### Contributors
[Thanks goes to these contributors](https://github.com/cybersecurity-dev/awesome-ptrace/graphs/contributors)!

### License
[![CC0](http://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](http://creativecommons.org/publicdomain/zero/1.0)

[🔼 Back to top](#awesome-ptrace-)
