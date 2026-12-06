---
title: Linux (Red Hat) System Administration Fundamentals
layout: default
---

# Linux (Red Hat) System Administration Fundamentals

Personal study notes covering the fundamentals of Red Hat Enterprise Linux (RHEL) administration.

**Contents**

1. [Linux Basics](#1-linux-basics)
2. [The Command Line](#2-the-command-line)
3. [Files, Streams and Editors](#3-files-streams-and-editors)
4. [The File System](#4-the-file-system)
5. [Users, Groups and Permissions](#5-users-groups-and-permissions)
6. [Software and Archives](#6-software-and-archives)
7. [Networking and Processes](#7-networking-and-processes)

---

## 1. Linux Basics

**Linux** is the kernel of the operating system. **GNU** provides much of the userland software built around it (shell, core utilities and so on). Together they are sometimes called GNU/Linux, though in everyday use "Linux" refers to the whole system.

The **GNOME** desktop environment provides a graphical user interface (GUI) for Linux systems.

### Linux GUI

Linux uses the **GNOME** desktop environment alongside the **GDM (GNOME Display Manager)**, which handles the login screen and passes interaction data to the correct destination.

Linux workstations usually have a GUI installed by default, but most Linux systems are servers and do not need a graphical display.

### The `root` user

The `root` user is the initial user of a system and has administrative privileges.

To sign in as root from the GUI:

> Sign-in page → Not listed? → Enter `root` as the username → Enter the password

> [!WARNING]
> Use of `root` should be limited for security reasons.

### Remote graphical access

> **Virtual Network Computing (VNC)** is software that allows you to view and control a computer remotely.

### Cockpit

> **Cockpit** lets you manage a Linux computer through a web browser, including checking system performance, managing services and viewing logs.

Cockpit is a web management interface. You connect to it with a browser over **HTTPS** on its default port, **9090**.

If Cockpit is installed and enabled, it listens for browser connections on port 9090. Once connected, it sends the machine's information to the browser as a web page.

---

## 2. The Command Line

### Teletypewriter (TTY)

A **TTY** is a method of interacting with the operating system through a command-based interface.

- Enter a TTY: `Ctrl + Alt + F3`
- Return to the GUI: `Ctrl + Alt + F2`

> **The Terminal** is an application that emulates a TTY, letting you use the command line from within the GUI.
>
> **The Shell** sits between the user and the operating system, interpreting the commands you type.

When you type a command, the shell searches a set of system directories to find it. Most commands are separate programs installed on the OS; only a few are built into the shell.

```bash
hostname            # a command
hostname -d         # with a flag / option added
cat file.txt        # with an argument added

host + TAB          # completes the command if the shell recognises it
host + TAB + TAB    # lists the possible matches
```

> **Options / flags** change the behaviour of a command.
> **Arguments** change the target the command works on.

Basic command cheat sheet: <https://developers.redhat.com/cheat-sheets/linux-commands-cheat-sheet>

---

## 3. Files, Streams and Editors

> "In Linux, everything is a file."

### I/O streams

The shell offers three I/O streams: `stdin`, `stdout` and `stderr`. They represent streams of data between the terminal, programs and files, and the user has full control over how that data flows.

> [!IMPORTANT]
> **stdin (0)**
> - You can use options and arguments to adjust the input of a command.
> - Some commands open an interactive input space.

> [!IMPORTANT]
> **stdout (1)**
> - Most commands produce output on screen.
> - You can redirect the output of many commands using operators such as `>` (overwrite) and `>>` (append).

> [!IMPORTANT]
> **stderr (2)**
> A separate channel for error messages.

#### File descriptors

- Each stream has a designated number (shown above).
- Put the number before a redirection operator to redirect that specific stream. `>` and `>>` redirect output, and `<` redirects input.

```bash
cat nosuchfile.txt 2> errors.txt   # sends the error message to errors.txt
```

> [!WARNING]
> All terminal output is made of bytes. When redirected to a file or another program, binary output can appear incomprehensible.

#### Piping

- The `|` character passes the output of one command as the input of another.
- You can chain commands in a pipeline as many times as needed.

### Text and binary files

> Regular files are text files or binary files. Both are stored as a series of bytes but interpreted differently.

- **Text files** are decoded using ASCII or Unicode.
- **Binary files** contain structured content that can only be interpreted by the programs they were made for.

#### Decoding file types

Using `ls -l`:

```
drwxr-xr-x. 2 student 6 Oct 28 05:35 Desktop
-rw-rw-r--. 1 student 0 Oct 29 07:31 newfile.txt
```

The first character shows the file type:

- `-` : a regular file
- `d` : a directory

> [!IMPORTANT]
> **Combining flags**
> `ls -lth` lists the current directory's files in long format (`-l`), sorted by modification time (`-t`), with sizes in a human-readable format (`-h`).

> [!IMPORTANT]
> **Escaping the space character**
> Avoid spaces in file names. If you encounter them, use backslashes or quotes:
> `file My\ shopping\ list` or `file 'My shopping list'`
> Tab completion will fill in file names using this syntax.

> [!WARNING]
> Linux does not check file extensions to decide what a file is. Programs do.

#### File headers

> A **file header** is information stored at the beginning of a file that identifies its type. It is Linux's alternative to the file extensions relied on by Microsoft Windows.

- These signatures are known as **magic numbers**.
- Most file types have a magic number (plain text files do not). They are best read as hexadecimal for investigations.
- You can also use the `file` command to see a file's type.

#### Text files

> [!IMPORTANT]
> **Viewing text file content**
> Give `cat` multiple arguments to see several files at once:
> `cat file1 file2 file3`

#### Binary files

> Binary files are either compiled files or structured data files.

- A **compiled file** is an executable, written in a programming language and then compiled into machine code. On Linux the format is **ELF (Executable and Linkable Format)**. These are the programs on a Linux machine.
- A **structured data file** can be almost anything, depending on the software it was made for. A Microsoft Word document (`.docx`) is an example.

### Editing text files

> [!IMPORTANT]
> **Popular text editors**
> - **gedit**: graphical, general purpose, with syntax highlighting for many languages.
> - **nano**: simple command-line editor.
>   - Press `Ctrl + G` for help. Shortcuts are shown at the bottom of the screen.
>   - `^` = `Ctrl`, `M` = `Alt` (Meta)
> - **vim**: powerful editor, popular for programming.
>   - Vim starts in Normal (command) mode. Press `i` to enter Insert mode.
>   - Press `Esc` to return to Normal mode, then type `:q` to quit (`:wq` saves and quits, `:q!` quits without saving).

---

## 4. The File System

*(Add a diagram of the file system hierarchy here.)*

| Directory | Purpose |
| --- | --- |
| `/` | The root directory, where everything is contained |
| `/etc` | Configuration files: instructions on how the OS and programs behave |
| `/tmp` | Temporary files, cleaned automatically (on RHEL, after 10 days) |
| `/usr` | Commands and applications |
| `/var` | Variable system data that must persist between boots |
| `/home` | Users' personal directories and files |

### Root terminology

- **Root user**: the initial user account that exists immediately after installation.
- **Root directory** (`/`): the top of the file system hierarchy.

### Absolute and relative paths

> [!IMPORTANT]
> **Absolute path**: begins from the root directory (`/`).

> [!IMPORTANT]
> **Relative path**: begins from the current directory.

| Symbol | Meaning |
| --- | --- |
| `.` | Current directory |
| `..` | Parent directory |

Create a path of nested directories in one command:

```bash
mkdir -p d1/d2/d3/d4/
```

> [!WARNING]
> The `rm` command deletes files permanently. Files deleted through the GUI go to the Trash instead, found at `/home/user/.local/share/Trash/files`.

### Processing batches of files

> **Batch processing** is running a task on many files at once, rather than repeating the same command with different arguments.

> **Globbing** is using special characters (wildcards) to match multiple files, for example `*` and `?`.

| Character | Meaning |
| --- | --- |
| `~` | Tilde: the home directory |
| `*` | Zero or more of any character |
| `?` | Any single character |
| `[xyz]` | Any one character from the set |

> [!NOTE]
> A backslash `\` tells the shell to treat a wildcard as a literal character in a file name.

> [!WARNING]
> Handling files that have an asterisk in their name may require quoting the argument (e.g. `'my*file'`) so the shell does not expand it.

### Managing storage space

> In Linux, **partitions** divide a disk into smaller parts.

---

## 5. Users, Groups and Permissions

> Linux uses a **UID** (user ID) and a **GID** (group ID) to determine a user's permissions.

- A **user group** is a collection of users that share characteristics.
- A **primary group** is created automatically, with the same name as the user, when the account is created.
- **Secondary (supplementary) groups** are all other groups a user belongs to.

> [!TIP]
> Use the `--name` option with the `id` command to show names rather than numeric IDs, e.g. `id --user --name`.

### Viewing file and directory ownership

Use `ls -l` to view the permissions of a file:

```
-rw-r--r--. 1 operator1 finance   383800 Oct 31 02:04 file.txt
```

- The owner is `operator1` and the group is `finance`.
- `operator1` can read and write. Members of `finance` can only read.

### User privileges

Regular users only have access to their own home directories, which helps prevent malicious attacks. As a result, they cannot change system configuration or install software without acting as a superuser (`root`).

> [!TIP]
> Use `sudo -l` to list the privileges you have through `sudo`.

### Interpreting file permissions

```
-rw-r--r--. 1 operator1 finance   383800 Oct 31 02:04 file.txt
```

| Class | Permissions |
| --- | --- |
| **Owner** | read and write |
| **Group** | read |
| **Others** | read |

Permissions can also be written as octal numbers:

| Permission | Value |
| --- | --- |
| Read (`r`) | 4 |
| Write (`w`) | 2 |
| Execute (`x`) | 1 |
| None | 0 |

Values are added together and written in the same order as the characters (owner, group, others). For example, `760`:

- Owner: 7 (4 + 2 + 1), so read, write and execute
- Group: 6 (4 + 2), so read and write
- Others: 0, so no permissions

> [!NOTE]
> On a directory, the execute (`x`) permission is what allows you to enter it.

> [!TIP]
> **Why use octal?**
> When changing permissions with `chmod`, giving the full octal permission set lets you set every class in one command.

---

## 6. Software and Archives

> A **repository** is a location where software packages are stored so that Linux can download and install them.

IT administrators configure repositories on managed PCs so users can only install software from approved sources, for security reasons.

On RHEL, the package manager is `dnf`. It finds and installs software packages from the configured repositories.

> [!TIP]
> Useful `dnf` subcommands:
> - `dnf repolist` : list configured repositories
> - `dnf search <name>` : find a package across all repositories by name
> - `dnf list` : show installed and available packages
> - `dnf list installed` : show only installed packages

> [!WARNING]
> Different systems use different package managers, and each handles specific package formats. You cannot use `dnf` to install a Flatpak, and vice versa.

### Compressing and extracting data

> **Archiving** is bundling multiple files together into a single `.tar` file. It is useful for sending a batch of files to someone without sending each one individually. Archives are similar to `.zip` files, but `tar` itself does not compress. Add `--gzip` to compress.

- In GNOME, right-click a directory and choose **Compress** to create an archive.
- Alternatively, use the command line:

```bash
# Create a gzip-compressed archive
tar --create --gzip --file example.tar.gz mydirectory/

# Extract an archive into a specific directory
tar --extract --file example.tar.gz --directory /path/to/target
```

> [!TIP]
> Common `tar` options:
> - `--create` : create a new archive
> - `--extract` : extract an archive
> - `--gzip` : compress or decompress using gzip
> - `--file <name>` : the archive file name
> - `--directory <dir>` : the directory to work in or extract to

The right tool for archiving and extracting (`tar`, `zip` and so on) depends on the file type you have.

---

## 7. Networking and Processes

> Communication between computers requires three components: **infrastructure**, **protocols** and **addresses**.

### Accessing a remote system

You must have a user account on the remote computer, and remote login must be enabled on it.

### Viewing Linux processes

> A **daemon** is a background application or process, usually an operating system service.

- To the Linux kernel, every process looks the same, whether it runs in the foreground or the background.
- Each process has a unique **PID** (process identification number).

You can force-kill applications through the system monitor or the command line.

#### Finding a PID

- `pgrep <name>`
- `top`
- `ps -ef`

#### Killing a process

> [!TIP]
> **Using `top`**
> Press `L` → enter the process name to locate it and find its PID
> Press `k` → enter the PID → press Enter

Alternatively, use `kill <PID>`.

> [!NOTE]
> `ps -ef | less` also lists processes and their PIDs, but it is a one-time snapshot (unlike `top`, which updates live), ordered by PID.
