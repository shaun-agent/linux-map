# What is "userland"?

> **One sentence: userland is everything that runs *outside* the kernel — every ordinary program, including every command you type.** The kernel is the engine; userland is every control and instrument you actually touch. You can swap the instruments without changing the engine — and that single fact explains why macOS, Linux and WSL feel the same but disagree on details.

Companion note to the [macOS vs Linux mental map](README.md). Read this one if the phrase "BSD userland" or "GNU userland" didn't mean anything to you.

---

## 1. The split that defines an operating system

Every OS is cut in two by a hard security boundary enforced by the CPU itself:

```mermaid
flowchart TB
    subgraph US["USERLAND — unprivileged"]
        direction LR
        SH["your shell<br/>zsh · bash"]
        CMD["commands<br/>ls · grep · sed · git"]
        APP["apps & runtimes<br/>python · node · docker CLI"]
        LIB["standard libraries<br/>libc"]
    end
    US -->|"system calls:<br/>'please open this file'<br/>'please give me memory'"| K
    subgraph K["KERNEL — privileged"]
        direction LR
        HW["hardware access"]
        MEM["memory allocation"]
        PROC["process scheduling"]
        PERM["permission enforcement"]
    end
    K --> METAL["CPU · disk · network · devices"]
```

| | Kernel | Userland |
| --- | --- | --- |
| Privilege | can touch hardware directly | must ask the kernel |
| Size | one program | thousands of programs |
| If it crashes | the machine goes down | you get your prompt back |
| Examples | XNU (macOS), Linux | `ls`, `grep`, `sed`, zsh, git, python |
| Who wrote it | Apple / Linus + kernel devs | BSD project / GNU project / everyone |

**The key realization:** `ls` is not "part of macOS" in any deep sense. It's an ordinary program someone wrote, that asks the kernel *"what files are in this directory?"* and prints the answer. You could delete it and write your own.

---

## 2. Why this explains everything in the main map

Two operating systems, two independently written userlands sitting on two different kernels:

```mermaid
flowchart TB
    subgraph MAC["macOS"]
        MU["BSD userland<br/>(inherited from Berkeley UNIX)"] --> MK["XNU / Darwin kernel"]
    end
    subgraph LIN["Linux"]
        LU["GNU userland<br/>(re-written from scratch)"] --> LK["Linux kernel"]
    end
    POSIX["POSIX spec<br/>the written contract both obey"] -.->|"defines what<br/>ls/sed/grep must do"| MU
    POSIX -.->|"same contract"| LU
```

Both userlands implement the same POSIX specification, so `sed` exists on both and does the same core job — **that's why your muscle memory transfers**. But they are *different programs, written by different people, decades apart*. The spec dictates the job, not the extras.

Hence the papercut you've already met:

```console
# macOS (BSD userland)          # Linux (GNU userland)
sed -i '' 's/a/b/' file         sed -i 's/a/b/' file
date -v-1d                      date -d "1 day ago"
stat -f %z file                 stat -c %s file
```

Same contract. Different implementation. Nobody is wrong; they just standardized the middle and not the edges.

---

## 3. The proof: you can swap the userland

This is the part that makes "userland" click. Run one command on a Mac:

```bash
brew install coreutils gnu-sed findutils
export PATH="$(brew --prefix)/opt/coreutils/libexec/gnubin:$PATH"
```

You have just installed the **GNU userland onto Apple's kernel**. Your `ls`, `date`, and `stat` now behave exactly like a Linux server's — while `uname -s` still says `Darwin`, because the kernel never changed.

```mermaid
flowchart LR
    A["stock Mac<br/>BSD userland + XNU"] -->|"brew install coreutils"| B["hybrid Mac<br/>GNU userland + XNU"]
    B -.->|"feels like Linux<br/>for text processing"| C["Linux<br/>GNU userland + Linux kernel"]
    B -.->|"still can't run<br/>ELF binaries or containers"| D["…because the KERNEL<br/>is still Darwin"]
```

**This is why an experienced developer's Mac feels more Linux-like than a fresh one.** They swapped the instruments. And it's equally why doing so does *not* let you run a Linux binary or a container — those need the kernel, and the kernel didn't move.

---

## 4. Reading the three environments through this lens

```mermaid
flowchart TB
    subgraph M["macOS"]
        M1["BSD userland"] --> M2["XNU kernel"]
    end
    subgraph W["WSL2 on Windows"]
        W1["GNU userland"] --> W2["real Linux kernel<br/>(in a lightweight VM)"]
    end
    subgraph S["Linux server / container"]
        S1["GNU userland"] --> S2["Linux kernel"]
    end
```

| Environment | Userland | Kernel | Verdict |
| --- | --- | --- | --- |
| macOS terminal | BSD | XNU/Darwin | a real UNIX — but **not** Linux |
| Mac + `brew coreutils` | GNU | XNU/Darwin | Linux-*flavored* tools, Darwin underneath |
| WSL2 | GNU | Linux (real, in a VM) | **actually Linux** |
| Docker container | GNU (usually) | the host's Linux kernel, shared | actually Linux |
| Cloud server | GNU | Linux | actually Linux |

**This dissolves the WSL confusion for good.** WSL2 felt exactly like your Mac because both give you a genuine UNIX-family userland with a native-feeling terminal. But WSL2 goes further than a Mac ever can: it has the Linux *kernel* too, which is why containers run there natively and can't on Darwin.

Note the container row: containers **share the host's kernel** and ship only a userland. That's precisely what a Docker image *is* — a packaged userland (Ubuntu's, Alpine's, Debian's) with no kernel inside it. It's also why an image built on your Mac still needs a Linux VM to run: the image supplies the userland, the VM supplies the missing kernel.

---

## 5. How to tell which userland you're in

```bash
sed --version        # GNU prints a version; BSD errors out
ls --color=auto      # long-form flags are a GNU habit
uname -s             # Darwin vs Linux — this reports the KERNEL, not the userland
```

The trap worth memorizing: **`uname` tells you the kernel, not the userland.** A Mac with GNU coreutils installed still reports `Darwin`. The two halves move independently, and knowing which half you're asking about is the whole skill.

---

## 6. One-diagram summary

```mermaid
flowchart TB
    Y["you type: sed -i 's/a/b/' file"] --> U["USERLAND<br/>a normal program named 'sed'<br/>(BSD's version? GNU's version?<br/>← this decides the flags)"]
    U -->|"system call: open, read, write"| K["KERNEL<br/>(XNU? Linux?<br/>← this decides what binaries run,<br/>whether containers work, /proc)"]
    K --> H["hardware"]
    U -.->|"swappable: brew install coreutils"| U
    K -.->|"NOT swappable: needs a VM"| K
```

**Mental shortcut:** *Userland is swappable, the kernel is not. Flag differences are a userland problem — fix them with a package manager. Binary, container, and filesystem differences are kernel problems — fix them with a VM.*
