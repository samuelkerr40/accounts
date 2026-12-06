---
layout: default
---

A guided walkthrough of the first levels of [OverTheWire's Bandit wargame](https://overthewire.org/wargames/bandit/), which teaches Linux command-line fundamentals through short challenges. Each level explains the objective, the concepts involved and the tools worth investigating, without handing over the full solution. No passwords are included.

Use `man <command>` or `<command> --help` whenever a tool is unfamiliar. Reading the manual is part of the exercise.

**Contents**

1. [Getting Started](#1-getting-started)
2. [Awkward Filenames](#2-awkward-filenames)
3. [Searching and Filtering](#3-searching-and-filtering)
4. [Encoding and Compression](#4-encoding-and-compression)
5. [Keys, Ports and Secure Connections](#5-keys-ports-and-secure-connections)
6. [Comparing Files, Remote Commands and SUID](#6-comparing-files-remote-commands-and-suid)

---

## 1. Getting Started

### Level 0: Connecting

**Objective:** Connect to the game server using SSH.

**Key concepts**

- SSH (Secure Shell) opens an encrypted command-line session on a remote machine.
- Each Bandit level is a separate user account (`bandit0`, `bandit1` and so on) on the same server.
- The host, port and starting credentials are listed on the Bandit website.

**Useful commands**

```bash
ssh -p <port> <username>@<hostname>
```

**Common pitfalls**

- The SSH syntax must be exact. The port flag is a lowercase `-p`, and the username and host are joined with `@`.
- A hostname can be used directly. Tools such as `ping`, `nslookup` or `dig` can resolve it to an IP address if one is needed.

### Level 0 → 1

**Objective:** Find the password for `bandit1`.

**Key concepts**

- The password is stored in a file in the home directory.
- Each new level requires logging in as a different user.

**Useful commands**

```bash
ls -l              # list files in the current directory
cat <filename>     # print a file's contents
exit               # close the current session
```

**Common pitfalls**

- Disconnect from the current user with `exit` and log in again as the next user. Running `ssh` from inside an existing session nests the connections and quickly becomes confusing.

---

## 2. Awkward Filenames

These levels cover files whose names the shell does not treat as ordinary text.

### Level 1 → 2

**Objective:** Read a file named `-`.

**Key concepts**

- A lone dash conventionally means "standard input" or "standard output" in many commands, and a leading dash usually signals an option.
- Commands therefore misinterpret a file with this name unless the shell is told it is a path.

**Common pitfalls**

- `cat -` appears to hang or produces no output because it is waiting for input from the keyboard (press `Ctrl + C` to escape). Reference the file by its path instead. `pwd` prints the current directory if the full path is needed.

### Level 2 → 3

**Objective:** Read a file whose name contains spaces.

**Key concepts**

- The shell splits arguments on spaces, so a filename containing spaces is read as several separate arguments.
- Wrapping the name in quotes, or escaping each space with a backslash, makes the shell treat it as a single value.

**Useful commands**

```bash
cat "my file name"
cat my\ file\ name
```

**Common pitfalls**

- Tab completion fills in escaped names automatically and avoids typing errors.
- If a plain filename fails, try the full path to the file.

### Level 3 → 4

**Objective:** Read a hidden file.

**Key concepts**

- On Linux, any file or directory whose name begins with a dot (`.`) is hidden from a normal `ls` listing.
- Hidden files are shown with the `-a` (all) flag.
- The leading dots are part of the filename and must be included when referring to it.

**Useful commands**

```bash
ls -la        # list all files, including hidden ones
find .        # list everything beneath the current directory
```

**Common pitfalls**

- The dots at the start of the name are not optional. Leaving them out refers to a different (non-existent) file.

### Level 4 → 5

**Objective:** Find the one human-readable file among several unreadable ones.

**Key concepts**

- Linux does not rely on file extensions to determine what a file contains. The `file` command inspects the contents and reports the type.
- The filenames in this level begin with a dash, so they need the same path treatment as Level 1 → 2.
- Globbing (wildcards such as `*`) lets one command act on many files.

**Useful commands**

```bash
ls                # check the exact filenames, with no extra options
file <path>       # report a file's type
```

**Common pitfalls**

- Chaining several `cat` commands together with `&&` produces a wall of mixed output that is hard to read and easy to copy incorrectly. Identify the right file first, then read only that one.

---

## 3. Searching and Filtering

These levels introduce `find`, `grep`, `sort`, `uniq` and `strings`, along with the pipe (`|`), which passes the output of one command into another.

### Level 5 → 6

**Objective:** Locate a file that is human-readable, not executable and exactly 1033 bytes in size, somewhere in a directory tree containing many files.

**Key concepts**

- `find` can filter by file size, permissions and type. The `c` suffix on a size means bytes.
- `file` confirms whether a file contains readable text (ASCII).
- Searching recursively matters here, as the files sit in nested directories.
- Hidden files are included in the search.

**Useful commands**

```bash
find <directory> <tests>     # search a directory tree
file <path>                  # confirm the file type
du -ab <directory>           # alternative: list file sizes in bytes
```

**Common pitfalls**

- Wildcards such as `*/*` do not match hidden files. `*/.*` is needed for those, although `find` avoids the problem entirely.

### Level 6 → 7

**Objective:** Find a file owned by a specific user and group, with a size of 33 bytes, somewhere on the server.

**Key concepts**

- `find` supports tests for owner (`-user`), group (`-group`), type (`-type`) and size (`-size`). Several tests can be combined in one command.
- Searching from `/` covers the entire file system but produces many "Permission denied" messages.
- Error messages are written to `stderr` (file descriptor 2) and can be redirected, for example to `/dev/null`, which discards anything written to it.

**Useful commands**

```bash
find <start_directory> <test> <test> ... 2>/dev/null
```

**Common pitfalls**

- Without filtering out the errors, the one useful result is buried among hundreds of error lines.
- `find` is the right tool for filtering on file attributes. `grep` searches file *contents*.

### Level 7 → 8

**Objective:** Find the password in a very large file of word and password pairs. It sits next to a particular word.

**Key concepts**

- `grep` searches text for a pattern and prints only the matching lines.

**Useful commands**

```bash
grep "<pattern>" <file>
```

**Common pitfalls**

- Opening the file directly with `cat` or a text editor floods the terminal with thousands of lines.

### Level 8 → 9

**Objective:** Find the only line in a file that appears exactly once, among many duplicates.

**Key concepts**

- `sort` arranges lines into order.
- `uniq` reports or filters repeated lines, but only when they are adjacent. The input must therefore be sorted first.
- `uniq` has options to show only unique lines or only duplicated ones. Check its manual page.

**Useful commands**

```bash
sort <file> | uniq <option>
```

**Common pitfalls**

- `grep` cannot solve this level, because the target is defined by how often a line occurs rather than what it contains.

### Level 9 → 10

**Objective:** Find the human-readable password in a file that is mostly binary data. It is preceded by several `=` characters.

**Key concepts**

- `strings` extracts sequences of printable characters from binary files.
- Piping `strings` into `grep` narrows the output to the relevant line.

**Useful commands**

```bash
strings <file> | grep "<pattern>"
```

**Common pitfalls**

- Printing the raw file with `cat` and searching by eye is slow and can garble the terminal. If the terminal output becomes corrupted, type `reset`.

---

## 4. Encoding and Compression

These levels cover data that has been transformed rather than hidden: encoded, shifted or repeatedly compressed.

### Level 10 → 11

**Objective:** Read a file whose contents are Base64 encoded.

**Key concepts**

- Base64 represents binary data using 64 printable characters. Each character encodes 6 bits.
- It is an encoding, not encryption, so anyone can reverse it without a key.
- Linux includes a built-in `base64` command that can both encode and decode.

**Useful commands**

```bash
base64 --help      # find the decode option
```

### Level 11 → 12

**Objective:** Decode a file in which every letter has been rotated by 13 places.

**Key concepts**

- ROT13 is a Caesar cipher with a fixed shift of 13. Because the alphabet has 26 letters, applying it twice returns the original text.
- `tr` (translate) replaces characters from one set with the corresponding characters from another set. Ranges such as `a-z` are allowed.
- Both upper-case and lower-case letters need mapping.

**Useful commands**

```bash
tr '<set1>' '<set2>'
```

**Common pitfalls**

- Online decoding tools work, but the built-in `tr` is quicker and teaches a transferable skill.

### Level 12 → 13

**Objective:** Recover a file that has been compressed several times, using different tools, and then converted to a hexdump.

**Key concepts**

- A hexdump is a text representation of binary data. `xxd -r` reverses it back into the original binary file.
- Different compression formats are identified by their file signatures ("magic numbers"). The `file` command reports the type automatically.
  - gzip begins with `1F 8B`
  - bzip2 begins with `42 5A 68` (the text `BZh`)
  - tar archives have no signature at the start of the file, but `file` still recognises them
- Each format has its own tool:
  - `gzip -d` decompresses gzip files (the file usually needs a `.gz` extension)
  - `bzip2 -d` decompresses bzip2 files (the file usually needs a `.bz2` extension)
  - `tar -xf` extracts the contents of a tar archive
- The home directory is read-only, so work in a temporary directory.
- `mktemp -d` creates a temporary directory. Without `-d`, it creates a temporary file instead.

**Useful commands**

```bash
mktemp -d                 # create a working directory
xxd -r <hexdump> <output> # convert a hexdump back to binary
file <path>               # identify the compression type
mv / cp                   # rename or copy files as needed
```

**Common pitfalls**

- The process repeats many times. Identify the file type at each step with `file` before choosing the tool.
- Rename files so the extension matches the format when a tool requires it.

---

## 5. Keys, Ports and Secure Connections

These levels move from files to networking: authenticating with a key, then talking to services listening on local ports.

### Level 13 → 14

**Objective:** Use a private SSH key to log in as `bandit14`.

**Key concepts**

- SSH can authenticate with a private key instead of a password.
- `scp` copies files between machines over SSH. The copy must be run from the local machine, not from inside the remote session.
- `scp` takes the port with an **uppercase** `-P`, unlike `ssh`, which uses a lowercase `-p`.
- SSH refuses a private key that other users on the machine can read. The permissions must be restricted to the owner only (for example, `chmod 600`).
- The `-i` option tells `ssh` which key file to use.

**Useful commands**

```bash
scp -P <port> <user>@<host>:<remote_path> <local_destination>
chmod 600 <key_file>
ssh -p <port> -i <key_file> <user>@<host>
```

**Common pitfalls**

- Running `scp` from inside the remote session fails, because the "remote" machine is the one you need to reach from your own.

### Level 14 → 15

**Objective:** Submit the current level's password to a service listening on port 30000 on the same machine.

**Key concepts**

- `localhost` is a hostname that refers to the machine itself.
- `nc` (netcat) opens a plain TCP connection to a host and port. Whatever is typed is sent to the service, and its responses are displayed.

**Useful commands**

```bash
nc <host> <port>
```

**Common pitfalls**

- `localhost` is an argument to `nc`, not a command on its own.

### Level 15 → 16

**Objective:** Submit the current password to a service on port 30001 that only accepts encrypted (SSL/TLS) connections.

**Key concepts**

- OpenSSL provides tools for cryptographic protocols. Its `s_client` subcommand acts as a simple TLS client.
- `nc` only makes plain TCP or UDP connections, so it cannot talk to a service that expects TLS.

**Useful commands**

```bash
openssl s_client -connect <host>:<port>
```

### Level 16 → 17

**Objective:** Find which port in the range 31000–32000 runs an SSL-enabled service that returns credentials, and submit the current password to it.

**Key concepts**

- `nmap` scans a host for open ports. The `-p` option selects a port range, and `-sV` probes each open port to identify the service running on it.
- `netstat` and `ss` list listening ports but do not tell you whether a service uses SSL, so they are less helpful here. Only some of the open ports respond to the password, and only one returns the next credentials.
- Input can be sent to a connection automatically by piping it in with `echo`.
- When input is piped into `openssl s_client`, the connection may close before the server replies.

**Useful commands**

```bash
nmap -sV -p <start>-<end> localhost
echo "<password>" | openssl s_client -connect <host>:<port> <options>
```

**Common pitfalls**

- If the output shows `KEYUPDATE` or `RENEGOTIATING`, or the connection closes immediately, read the `-ign_eof` and `-quiet` options in the `openssl s_client` manual page.

---

## 6. Comparing Files, Remote Commands and SUID

### Level 17 → 18

**Objective:** Find the line that differs between two files, `passwords.old` and `passwords.new`.

**Key concepts**

- `diff` compares two files line by line and shows the differences.
- Lines beginning with `<` come from the first file, and lines beginning with `>` come from the second.

**Useful commands**

```bash
diff <file1> <file2>
```

**Common pitfalls**

- The output shows both the removed and the added line. Check the arrows to see which file each line belongs to.

### Level 18 → 19

**Objective:** Read a password file on an account that logs you out as soon as you connect.

**Key concepts**

- `ssh` can run a single command on the remote machine and return its output, without starting an interactive shell.
- The command is added to the end of the usual `ssh` command.

**Useful commands**

```bash
ssh -p <port> <user>@<host> <command>
```

**Common pitfalls**

- Piping a password into `ssh` with `echo` does not work. SSH reads the password from the terminal prompt, not from standard input.

### Level 19 → 20

**Objective:** Use a special executable in the home directory to read a password that belongs to another user.

**Key concepts**

- **SUID** (set user ID) is a permission that makes a program run with the privileges of its *owner* rather than the user who launches it.
- In `ls -l` output, an `s` in the owner's execute position indicates SUID.
- Running the program with no arguments usually displays how it is meant to be used.
- Executables in the current directory are launched with a `./` prefix.

**Useful commands**

```bash
ls -l
./<program> [arguments]
```

**Common pitfalls**

- Using `cat` on the executable prints unreadable binary data. The file has to be *run*.

### Level 20 → 21

**Objective:** Use a SUID program that connects to a port you choose, and make it receive the correct data.

**Key concepts**

- The SUID program is a network *client*. It connects to the port you give it and checks what it receives.
- `nc` can also act as a *server* by listening on a port rather than connecting to one (see the `-l` option).
- A listener and the program need to run at the same time, so two terminal sessions are needed. Alternatively, the listener can be sent to the background with `&`, or managed with `jobs` and `fg`.
- `echo -n` prints text without a trailing newline, which can matter when a program compares exact input.
- `netstat -l` or `ss -l` lists the ports already in use, which helps when choosing a free port.

**Useful commands**

```bash
nc -l -p <port>
./<program> <port>
```

**Common pitfalls**

- `nc` is not limited to connecting to existing servers. It can create one itself, and that is the point of this level.
