# 🛡️ Cybersecurity Learning Journey

Welcome to my public cybersecurity portfolio! As an entry-level cybersecurity student, I use this repository to document my hands-on labs, Linux command-line practice, networking fundamentals, and security write-ups as I build toward a career in information security.

---

## 🗺️ Learning Roadmap
* [x] **Phase 1:** Linux Command Line & Fundamentals *(OverTheWire: Bandit)*
* [ ] **Phase 2:** Networking & Traffic Analysis *(Wireshark, Nmap, TCP/IP)*
* [ ] **Phase 3:** Web Security & Vulnerability Basics *(TryHackMe / PortSwigger)*
* [ ] **Phase 4:** Scripting & Automation *(Bash & Python)*

---

## 🚩 Phase 1: OverTheWire Bandit (Levels 0–15)
**Focus:** Mastering SSH connections, Linux filesystem navigation, text processing, archive extraction, and basic network sockets.

### 🧰 Commands & Tools Mastered
* **Connection & Networking:** `ssh`, `nc` (Netcat), `telnet`, `openssl s_client`
* **File & Directory Navigation:** `ls -la`, `cd`, `pwd`, `file`, `find`
* **Text Processing & Filtering:** `cat`, `grep`, `sort`, `uniq`, `strings`, `tr`, `base64`
* **Compression & Encoding:** `xxd`, `gzip`, `bzip2`, `tar`

### 📅 Level-by-Level Progress Log

| Level | Core Challenge | Key Commands / Tools Used | Key Takeaway |
| :--- | :--- | :--- | :--- |
| **Level 0** | Connecting via SSH | `ssh bandit0@bandit.labs.overthewire.org -p 2220` | Connecting to remote servers on non-standard ports. |
| **Level 0 → 1** | Reading standard files | `ls`, `cat readme` | Basic directory listing and file output. |
| **Level 1 → 2** | Dashed filenames (`-`) | `cat ./-` or `cat < -` | Preventing shells from interpreting `-` as a command flag. |
| **Level 2 → 3** | Spaces in filenames | `cat "spaces in this filename"` | Using quotes or backslashes (`\`) to escape whitespace. |
| **Level 3 → 4** | Hidden files | `ls -la`, `cat .hidden` | Files starting with `.` are hidden by default in Linux. |
| **Level 4 → 5** | Human-readable files | `file ./*` | Identifying file types (ASCII text vs. data) regardless of extension. |
| **Level 5 → 6** | Finding files by properties | `find . -type f -size 1033c ! -executable` | Filtering files by exact byte size and permission attributes. |
| **Level 6 → 7** | Searching across the server | `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null` | Filtering by ownership and redirecting permission errors (`stderr`). |
| **Level 7 → 8** | Searching inside large files | `grep "millionth" data.txt` | Quickly locating specific strings inside massive text files. |
| **Level 8 → 9** | Finding unique lines | `sort data.txt \| uniq -u` | Combining commands with pipes (`\|`); `uniq` requires sorted input. |
| **Level 9 → 10** | Extracting text from binaries | `strings data.txt \| grep "==="` | Pulling human-readable characters out of binary/corrupted files. |
| **Level 10 → 11** | Decoding Base64 | `base64 -d data.txt` | Recognizing and decoding Base64-encoded strings. |
| **Level 11 → 12** | Caesar cipher / ROT13 | `tr 'A-Za-z' 'N-ZA-Mn-za-m' < data.txt` | Using `tr` (translate) to shift characters and break basic ciphers. |
| **Level 12 → 13** | Multi-layered compression | `xxd -r`, `file`, `gzip -d`, `bzip2 -d`, `tar -xf` | Reversing hexdumps and recursively unpacking nested archives in `/tmp`. |
| **Level 13 → 14** | SSH private key login | `ssh -i sshkey.private bandit14@localhost -p 2220` | Authenticating via SSH keys instead of passwords. |
| **Level 14 → 15** | Submitting to local ports | `nc localhost 30000` | Sending raw data directly to a listening network service. |

---

## 💡 Ethical & Repository Standards
* **No Spoilers Policy:** Per OverTheWire's community guidelines, actual level passwords are omitted from this repository to preserve the learning experience for others.
* **Clean Workspace Habits:** Practiced creating temporary directories (`mktemp -d`) inside `/tmp` when unpacking archives so shared environments remain clean.

---

## 🔗 Connect With Me
* **GitHub:** [HAWK-DFIR](https://github.com)
