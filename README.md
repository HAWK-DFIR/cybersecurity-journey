# 🛡️ Cybersecurity Learning Journey

Welcome to my public cybersecurity portfolio! As an entry-level cybersecurity student, I use this repository to document my hands-on labs, Linux command-line practice, networking fundamentals, and security write-ups as I build toward a career in information security.

---

## 🗺️ Learning Roadmap
* [ ] **Phase 1:** Linux Command Line & Fundamentals *(OverTheWire: Bandit — In Progress)*
* [ ] **Phase 2:** Networking & Traffic Analysis *(Wireshark, Nmap, TCP/IP)*
* [ ] **Phase 3:** Web Security & Vulnerability Basics *(TryHackMe / PortSwigger)*
* [ ] **Phase 4:** Scripting & Automation *(Bash & Python)*

---

## 🚩 Phase 1: OverTheWire Bandit (Levels 0–8)
**Focus:** Mastering SSH connections, Linux filesystem navigation, file property filtering, and text searching.

### 🧰 Commands & Tools Mastered So Far
* **Connection:** `ssh`
* **File & Directory Navigation:** `ls -la`, `cd`, `pwd`, `file`, `find`
* **Text Processing & Filtering:** `cat`, `grep`, Tab-completion, character escaping (`./-`, `" "`, `\`), error redirection (`2>/dev/null`)

### 📅 Level-by-Level Progress Log

| Level | Core Challenge | Key Commands / Tools Used | Key Takeaway |
| :--- | :--- | :--- | :--- |
| **Level 0** | Connecting via SSH | `ssh bandit0@bandit.labs.overthewire.org -p 2220` | Connecting to remote servers on non-standard ports. |
| **Level 0 → 1** | Reading standard files | `ls`, `cat readme` | Basic directory listing and file output. |
| **Level 1 → 2** | Dashed filenames (`-`) | `cat ./-` or `cat < -` | Preventing shells from interpreting `-` as a command flag. |
| **Level 2 → 3** | Spaces in filenames | `cat "spaces in this filename"` | Using quotes, backslashes (`\`), or Tab-completion to escape whitespace. |
| **Level 3 → 4** | Hidden files | `ls -la`, `cat ...Hiding-From-You` | Files starting with `.` are hidden by default in Linux. |
| **Level 4 → 5** | Human-readable files | `file ./*` | Identifying file types (`ASCII text` vs. binary data) safely before reading. |
| **Level 5 → 6** | Finding files by properties | `find . -type f -size 1033c ! -executable` | Filtering files by exact byte size and permission attributes across subdirectories. |
| **Level 6 → 7** | Searching across the server | `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null` | Filtering by user/group ownership and hiding permission errors (`stderr`). |
| **Level 7 → 8** | Searching inside large files | `grep "millionth" data.txt` | Quickly locating specific strings inside massive text files. |

---

## 💡 Ethical & Repository Standards
* **No Spoilers Policy:** Per OverTheWire's community guidelines, actual level passwords are omitted from this repository to preserve the learning experience for others.
* **Authentic Documentation:** Levels are logged genuinely as they are completed and verified.

---

## 🔗 Connect With Me
* **GitHub:** [HAWK-DFIR](https://github.com)
