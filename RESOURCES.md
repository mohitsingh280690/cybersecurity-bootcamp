# Resource Hub & Setup Guide
## 30-Day Cybersecurity Bootcamp

---

## Table of Contents
1. [Software Installation](#software-installation)
2. [Hardware Setup](#hardware-setup)
3. [Learning Resources](#learning-resources)
4. [Challenge Platforms](#challenge-platforms)
5. [Documentation](#documentation)
6. [Communities](#communities)
7. [Troubleshooting](#troubleshooting)

---

# Software Installation

## Essential Tools (Week 1 Required)

### 1. Ghidra
**Purpose:** Binary reverse engineering and decompilation

**Installation:**
```bash
# Download from: https://ghidra-sre.org/
# Requires Java 11+

# Windows:
# Extract ZIP to C:\Tools\ghidra
# Run ghidraRun.bat

# Linux:
wget https://github.com/NationalSecurityAgency/ghidra/releases/download/Ghidra_10.4_build/ghidra_10.4_PUBLIC_20230928.zip
unzip ghidra_10.4_PUBLIC_20230928.zip
cd ghidra_10.4_PUBLIC
./ghidraRun
```

**Essential Scripts:**
- String XREF finder
- Function call graph exporter
- Crypto constant scanner

### 2. GDB with GEF
**Purpose:** Dynamic debugging

**Installation:**
```bash
# Install GDB
# Ubuntu/Debian:
sudo apt update
sudo apt install gdb

# Install GEF (GDB Enhanced Features)
bash -c "$(curl -fsSL https://gef.blah.cat/sh)"

# Or PEDA alternative:
git clone https://github.com/longld/peda.git ~/peda
echo "source ~/peda/peda.py" >> ~/.gdbinit

# Windows: Use WSL or install via Cygwin/MinGW
```

**Configuration (~/.gdbinit):**
```
# GEF auto-loads from installation

# Useful settings:
set disassembly-flavor intel
set follow-fork-mode child
set detach-on-fork off
```

### 3. Python 3 + Pwntools
**Purpose:** Exploit development framework

**Installation:**
```bash
# Ubuntu/Debian:
sudo apt update
sudo apt install python3 python3-pip python3-dev git libssl-dev libffi-dev build-essential
python3 -m pip install --upgrade pip
python3 -m pip install --upgrade pwntools

# Windows:
# Install Python 3.10+ from python.org
# Open PowerShell/CMD:
pip install pwntools

# Verify:
python3 -c "from pwn import *; print(context.arch)"
```

**Essential pwntools template:**
```python
from pwn import *

# Configuration
context.arch = 'amd64'  # or 'i386', 'arm', etc.
context.log_level = 'debug'

# Binary setup
elf = ELF('./binary')
rop = ROP(elf)

# Process or remote
# p = process('./binary')
# p = remote('host', port)

# Interact
p.interactive()
```

### 4. QEMU
**Purpose:** Emulation for different architectures

**Installation:**
```bash
# Ubuntu/Debian:
sudo apt install qemu-user qemu-system-arm qemu-system-mips

# Windows:
# Download from: https://www.qemu.org/download/#windows
# Or use via WSL

# Test ARM emulation:
# First install ARM toolchain:
sudo apt install gcc-arm-linux-gnueabi

# Compile ARM binary:
arm-linux-gnueabi-gcc -static hello.c -o hello_arm

# Run:
qemu-arm ./hello_arm
```

### 5. Radare2/Cutter
**Purpose:** Alternative reverse engineering tool

**Installation:**
```bash
# Ubuntu/Debian:
sudo apt install radare2

# Or latest version:
git clone https://github.com/radareorg/radare2
cd radare2
sys/install.sh

# Cutter (GUI for radare2):
# Download from: https://github.com/rizinorg/cutter/releases

# Windows: Use installer from GitHub releases
```

**Basic r2 commands:**
```
aaa         # Analyze all
afl         # List functions
pdf @main   # Disassemble main
VV          # Visual mode (graph)
```

### 6. Wireshark
**Purpose:** Network protocol analysis

**Installation:**
```bash
# Ubuntu/Debian:
sudo apt install wireshark
sudo usermod -aG wireshark $USER  # Allow non-root capture

# Windows:
# Download from: https://www.wireshark.org/download.html

# macOS:
brew install --cask wireshark
```

### 7. Binwalk
**Purpose:** Firmware analysis and extraction

**Installation:**
```bash
# Ubuntu/Debian:
sudo apt install binwalk

# Or latest version:
git clone https://github.com/ReFirmLabs/binwalk
cd binwalk
sudo python3 setup.py install

# Dependencies for extraction:
sudo apt install mtd-utils gzip bzip2 tar arj lhasa p7zip p7zip-full cabextract cramfsprogs cramfsswap squashfs-tools sleuthkit default-jdk lzop srecord
```

### 8. Arduino IDE / PlatformIO
**Purpose:** Embedded development

**Installation:**
```bash
# Arduino IDE:
# Download from: https://www.arduino.cc/en/software

# PlatformIO (recommended):
# Via VSCode extension: "PlatformIO IDE"
# Or standalone:
pip install platformio

# AVR toolchain for analysis:
sudo apt install avr-libc gcc-avr avr-libc binutils-avr
```

---

## Week 2 Additional Tools

### 9. ROPgadget / Ropper
**Purpose:** ROP gadget finding

**Installation:**
```bash
# ROPgadget:
pip install ROPgadget

# Usage:
ROPgadget --binary ./binary --rop

# Ropper (alternative):
pip install ropper

# Usage:
ropper --file ./binary --search "pop rdi"
```

### 10. Angr
**Purpose:** Binary analysis framework with symbolic execution

**Installation:**
```bash
# Requires Python 3.8+
pip install angr

# Or create virtual environment:
python3 -m venv angr_env
source angr_env/bin/activate
pip install angr
```

**Basic angr template:**
```python
import angr
import claripy

# Load binary
p = angr.Project('./binary', auto_load_libs=False)

# Create symbolic input
flag = claripy.BVS('flag', 8*32)  # 32 bytes

# Create initial state
state = p.factory.entry_state(stdin=flag)

# Create simulation manager
simgr = p.factory.simulation_manager(state)

# Find target, avoid bad
simgr.explore(find=0x401234, avoid=0x401567)

# Get solution
if simgr.found:
    solution = simgr.found[0]
    print(solution.posix.dumps(0))  # stdin
```

### 11. Frida
**Purpose:** Dynamic instrumentation

**Installation:**
```bash
pip install frida frida-tools

# For Android/iOS work:
# Install frida-server on device
```

**Basic Frida script:**
```javascript
// hook.js
Java.perform(function() {
    var targetClass = Java.use("com.example.TargetClass");
    targetClass.targetMethod.implementation = function(arg) {
        console.log("Called with: " + arg);
        return this.targetMethod(arg);
    };
});

// Run:
// frida -U -f com.example.app -l hook.js
```

### 12. OpenOCD
**Purpose:** Hardware debugging

**Installation:**
```bash
# Ubuntu/Debian:
sudo apt install openocd

# Or latest:
git clone https://github.com/openocd-org/openocd
cd openocd
./bootstrap
./configure
make
sudo make install
```

**Configuration for STM32:**
```bash
# Create openocd.cfg:
source [find interface/stlink.cfg]
source [find target/stm32f4x.cfg]

# Run:
openocd -f openocd.cfg
```

---

## Week 3-4 Specialized Tools

### 13. AFL++ (Fuzzing)
**Purpose:** Coverage-guided fuzzing

**Installation:**
```bash
# Ubuntu/Debian:
sudo apt install afl++

# Or build from source:
git clone https://github.com/AFLplusplus/AFLplusplus
cd AFLplusplus
make
sudo make install

# Compile target:
afl-gcc -o target target.c

# Run fuzzer:
afl-fuzz -i in_dir -o out_dir -- ./target @@
```

### 14. ChipWhisperer
**Purpose:** Side-channel attacks

**Installation:**
```bash
pip install chipwhisperer

# For hardware:
# Follow: https://chipwhisperer.readthedocs.io/
```

### 15. Volatility (Memory Forensics)
**Purpose:** Memory dump analysis

**Installation:**
```bash
# Volatility 2:
git clone https://github.com/volatilityfoundation/volatility
cd volatility
python setup.py install

# Volatility 3:
git clone https://github.com/volatilityfoundation/volatility3
cd volatility3
pip install -r requirements.txt
```

### 16. GNU Radio / Universal Radio Hacker
**Purpose:** SDR and protocol analysis

**Installation:**
```bash
# GNU Radio:
sudo apt install gnuradio

# Universal Radio Hacker:
pip install urh

# Or via apt:
sudo apt install urh
```

### 17. Burp Suite & OWASP ZAP
**Purpose:** Web application security testing

**Installation:**
```bash
# Burp Suite Community:
# Download from: https://portswigger.net/burp/communitydownload

# OWASP ZAP:
# Ubuntu/Debian:
sudo apt install zaproxy

# Or download from: https://www.zaproxy.org/download/

# Configure proxy in browser to 127.0.0.1:8080
```

### 18. SQLmap
**Purpose:** Automated SQL injection testing

**Installation:**
```bash
# Ubuntu/Debian:
sudo apt install sqlmap

# Or latest:
git clone --depth 1 https://github.com/sqlmapproject/sqlmap.git
cd sqlmap

# Usage:
python sqlmap.py -u "http://target.com?id=1" --dbs
```

### 19. OSINT Tools
**Purpose:** Information gathering and reconnaissance

**Installation:**
```bash
# theHarvester:
sudo apt install theharvester
# Or: pip install theHarvester

# Recon-ng:
pip install recon-ng

# Maltego Community:
# Download from: https://www.maltego.com/downloads/

# Shodan CLI:
pip install shodan
shodan init YOUR_API_KEY

# Subfinder (subdomain enumeration):
go install github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest

# Amass:
sudo apt install amass
```

### 20. Web Enumeration Tools
**Purpose:** Directory/file discovery

**Installation:**
```bash
# Gobuster:
sudo apt install gobuster

# Or build from source:
go install github.com/OJ/gobuster/v3@latest

# ffuf (fast fuzzer):
go install github.com/ffuf/ffuf@latest

# Nikto (web scanner):
sudo apt install nikto

# Dirsearch:
git clone https://github.com/maurosoria/dirsearch.git
cd dirsearch
pip install -r requirements.txt
```

---

## Virtual Machine Setup

### Recommended VM Setup
**Option 1: Kali Linux**
```
Download: https://www.kali.org/get-kali/
- Comes with most tools pre-installed
- Great for beginners
- Regular updates

VMware/VirtualBox settings:
- RAM: 4GB minimum, 8GB recommended
- Disk: 50GB
- CPU: 2+ cores
```

**Option 2: Ubuntu + Manual Install**
```
Download: https://ubuntu.com/download/desktop
- More control over tools
- Lighter weight
- Better for learning

Install tools as needed from this guide
```

**Option 3: Windows + WSL2**
```
Enable WSL2:
wsl --install

Install Ubuntu:
wsl --install -d Ubuntu-22.04

Install tools in WSL environment
```

---

# Hardware Setup

## Budget-Friendly Starter Kit ($100-150)

### Essential Hardware

**1. Arduino Uno ($20-30)**
```
Purpose: Learn embedded basics
Specs: ATmega328P, 32KB flash
Purchase: Amazon, SparkFun, Adafruit

Projects:
- Firmware analysis
- Basic exploitation
- Serial communication
```

**2. ESP32 DevKit ($10-15)**
```
Purpose: WiFi/BLE IoT security
Specs: Dual-core, WiFi, BLE, 4MB flash
Purchase: Amazon, AliExpress

Projects:
- Wireless attacks
- Firmware extraction
- Protocol analysis
```

**3. USB-to-Serial Adapter ($5-10)**
```
Purpose: UART communication
Chip: CP2102, CH340, or FT232
Purchase: Amazon

Usage:
- Serial console access
- Bootloader interaction
- Firmware dumping
```

**4. Breadboard & Jumper Wires ($10)**
```
Purpose: Prototyping
Contents: Breadboard, jumpers, resistors, LEDs
Purchase: Amazon, electronics kits
```

**5. Basic Multimeter ($15-25)**
```
Purpose: Pin identification, voltage testing
Features: DC voltage, continuity, resistance
Purchase: Amazon (any brand is fine)

Usage:
- Find GND, VCC
- Identify active pins
- Measure signals
```

**6. RTL-SDR Dongle ($25-35)**
```
Purpose: RF/wireless analysis
Frequency: 25MHz - 1.7GHz
Purchase: RTL-SDR.com, Amazon

Software:
- SDR#
- GQRX
- Universal Radio Hacker
```

---

## Intermediate Kit ($200-300 additional)

**7. ST-Link V2 ($20-30)**
```
Purpose: ARM debugging via SWD/JTAG
Compatible: STM32, others
Purchase: Amazon, Mouser

Usage:
- Flash STM32
- Debug with OpenOCD
- Memory dumping
```

**8. Logic Analyzer ($10-20)**
```
Purpose: Protocol analysis
Channels: 8
Compatible: Sigrok/PulseView
Purchase: Amazon ("USB Logic Analyzer")

Protocols supported:
- I2C, SPI, UART
- 1-Wire, CAN
- Custom protocols
```

**9. STM32 Development Board ($15-25)**
```
Board: STM32F4 Discovery or Nucleo
Purpose: ARM development and security research
Purchase: Mouser, Digi-Key

Features:
- ARM Cortex-M4
- Integrated debugger
- GPIO, timers, communication
```

**10. CAN Bus Adapter ($30-50)**
```
Purpose: Automotive security
Options:
- USB-CAN adapter
- OBD-II to USB cable
Purchase: Amazon, SparkFun

Software:
- can-utils (Linux)
- CanAnalyzer
- Kayak
```

**11. HackRF One ($300) or similar SDR**
```
Purpose: Advanced RF research
Frequency: 1MHz - 6GHz
Transmit/Receive: Yes
Purchase: Great Scott Gadgets

Alternative: LimeSDR Mini ($159)
```

---

## Advanced Kit ($500+ additional)

**12. ChipWhisperer Lite ($300)**
```
Purpose: Side-channel attacks, glitching
Features:
- Power analysis
- Clock/voltage glitching
- Trace capture
Purchase: NewAE Technology
```

**13. Oscilloscope ($400+)**
```
Purpose: Signal analysis, debugging
Specs: 100MHz+, 2+ channels
Options:
- Rigol DS1054Z ($350)
- Siglent SDS1104X-E ($400)
Purchase: Amazon, TEquipment
```

**14. Hot Air Rework Station ($50-100)**
```
Purpose: Chip removal/installation
Features: Temperature control, nozzles
Purchase: Amazon

Usage:
- Remove flash chips
- Install chips
- Hardware modification
```

---

# Learning Resources

## Books

### Essential Reading

**1. "Practical Reverse Engineering" by Bruce Dang et al.**
```
Topics: x86/x64 RE, Windows internals, ARM
Level: Intermediate
Link: Amazon, technical bookstores
Price: ~$50
```

**2. "The Shellcoder's Handbook" by Chris Anley et al.**
```
Topics: Exploitation fundamentals
Level: Beginner to intermediate
Link: Amazon
Price: ~$40
```

**3. "Hacking: The Art of Exploitation" by Jon Erickson**
```
Topics: Binary exploitation, networking, crypto
Level: Beginner
Link: Amazon
Price: ~$35
Includes: Live CD with tools
```

**4. "Practical IoT Hacking" by Fotios Chantzis et al.**
```
Topics: IoT security, firmware, hardware
Level: Intermediate
Link: No Starch Press
Price: ~$45
```

**5. "The Car Hacker's Handbook" by Craig Smith**
```
Topics: Automotive security, CAN bus
Level: Intermediate
Link: No Starch Press
Price: ~$35
```

**6. "The Web Application Hacker's Handbook" by Dafydd Stuttard**
```
Topics: Web security, SQL injection, XSS, etc.
Level: Intermediate
Link: Wiley Publishing
Price: ~$50
```

**7. "OSINT Techniques" by Michael Bazzell**
```
Topics: Open source intelligence gathering
Level: Beginner to advanced
Link: inteltechniques.com
Price: ~$30
```

**8. "Red Team Field Manual (RTFM)" by Ben Clark**
```
Topics: Quick reference for red team ops
Level: All levels
Link: Amazon
Price: ~$10
```

### Reference Materials

**9. "ARM Architecture Reference Manual"**
```
Type: Technical reference
Source: ARM official documentation (free PDF)
Link: developer.arm.com
```

**7. "Intel 64 and IA-32 Architectures Software Developer Manuals"**
```
Type: Technical reference
Source: Intel official documentation (free PDF)
Link: intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html
```

---

## Online Courses & Tutorials

### Free Resources

**1. Azeria Labs - ARM Assembly**
```
URL: https://azeria-labs.com/writing-arm-assembly-part-1/
Topics: ARM assembly basics
Format: Blog series with exercises
Perfect for: Days 5-6
```

**2. LiveOverflow YouTube Channel**
```
URL: https://youtube.com/@LiveOverflow
Topics: Binary exploitation, CTF solutions
Format: Video tutorials
Perfect for: Visual learners
```

**3. Nightmare (Binary Exploitation Course)**
```
URL: https://guyinatuxedo.github.io/
Topics: Pwn challenges, stack/heap exploitation
Format: Challenges with writeups
Perfect for: Hands-on practice
```

**4. Microcorruption**
```
URL: https://microcorruption.com/
Topics: Embedded CTF
Format: Interactive challenges
Perfect for: Embedded security practice
```

**5. Exploit Education**
```
URL: https://exploit.education/
Topics: Binary exploitation progressions
Format: VM with challenges
Perfect for: Structured learning
```

### Paid Courses (Optional)

**1. SANS SEC760: Advanced Exploit Development**
```
Provider: SANS Institute
Cost: ~$8,000
Worth it if: Career-focused, employer-paid
```

**2. Offensive Security Courses**
```
- PWK (OSCP): ~$1,499
- AWE (OSEE): ~$4,000
Worth it if: Certification needed
```

---

## Papers & Publications

### Must-Read Papers

**1. "Smashing The Stack For Fun And Profit" (Aleph One)**
```
Classic paper on buffer overflows
URL: phrack.org/issues/49/14.html
Perfect for: Day 4
```

**2. "The Geometry of Innocent Flesh on the Bone"**
```
Return-oriented programming introduction
Authors: Hovav Shacham
Perfect for: Day 8
```

**3. "Blind Return Oriented Programming (BROP)"**
```
Advanced ROP technique
Authors: Andrea Bittau et al.
Perfect for: Week 3
```

### Periodicals

**Phrack Magazine**
```
URL: phrack.org
Content: Exploit techniques, low-level hacking
Archives: 1985 - present
```

**PoC||GTFO**
```
URL: pocorgtfo.hacke.rs
Content: Proof-of-concept exploits, file formats
Format: PDF (special file format tricks)
```

---

## Video Resources

### Conference Talks

**1. DEF CON Archive**
```
URL: youtube.com/@DEFCONConference
Topics: All aspects of security
Best playlists: Hardware Hacking Village, Car Hacking Village
```

**2. Black Hat**
```
URL: youtube.com/@BlackHatOfficialYT
Topics: Advanced security research
Format: Conference presentations
```

**3. RECON Conference**
```
URL: recon.cx/media-archive
Topics: Reverse engineering
Format: Technical talks
```

### Tutorial Channels

**1. John Hammond**
```
URL: youtube.com/@_JohnHammond
Topics: CTF, malware analysis, tutorials
Style: Beginner-friendly
```

**2. stacksmashing**
```
URL: youtube.com/@stacksmashing
Topics: Hardware hacking, reverse engineering
Style: Project-based
```

**3. Colin O'Flynn (ChipWhisperer)**
```
URL: youtube.com/@ColinOFlynn
Topics: Side-channel attacks, hardware security
Style: Educational, detailed
```

---

# Challenge Platforms

## CTF Platforms (Continuous)

**1. HackTheBox**
```
URL: hackthebox.com
Cost: Free tier, $10/month VIP
Content: Boxes, challenges, tracks
Good for: Realistic scenarios
```

**2. TryHackMe**
```
URL: tryhackme.com
Cost: Free tier, $10/month Premium
Content: Guided paths, challenges
Good for: Beginners
```

**3. PicoCTF (Archive)**
```
URL: picoctf.org
Cost: Free
Content: Beginner-friendly CTF challenges
Good for: Week 1-2
```

**4. ROP Emporium**
```
URL: ropemporium.com
Cost: Free
Content: ROP challenges (x86, x64, ARM, MIPS)
Good for: Day 8, ROP practice
```

**5. Pwnable.kr / Pwnable.tw**
```
URL: pwnable.kr, pwnable.tw
Cost: Free
Content: Binary exploitation challenges
Good for: Week 2-3
```

**6. Root-Me**
```
URL: root-me.org
Cost: Free
Content: Diverse challenges (web, cracking, crypto, etc.)
Good for: Mixed practice
```

## Specialized Platforms

**7. IoT Village (CTF)**
```
URL: iotvillage.org
Cost: Free
Content: IoT security challenges
Good for: Embedded practice
```

**8. Cryptopals**
```
URL: cryptopals.com
Cost: Free
Content: Crypto challenges (progressive)
Good for: Day 12, crypto understanding
```

**9. Microcorruption**
```
URL: microcorruption.com
Cost: Free
Content: Embedded security CTF
Good for: Days 5-6, embedded RE
```

**10. PortSwigger Web Security Academy**
```
URL: portswigger.net/web-security
Cost: Free
Content: Interactive web security labs
Good for: Day 28, web security
```

**11. HackerOne Hacktivity**
```
URL: hackerone.com/hacktivity
Cost: Free (read disclosed reports)
Content: Real bug bounty reports
Good for: Learning from professionals
```

**12. OSINT Framework**
```
URL: osintframework.com
Cost: Free
Content: OSINT tool directory
Good for: Day 28, reconnaissance
```

---

# Documentation

## Official Documentation

**Ghidra**
```
URL: ghidra-sre.org/CheatSheet.html
API: ghidra.re/ghidra_docs/api/
```

**Pwntools**
```
URL: docs.pwntools.com
GitHub: github.com/Gallopsled/pwntools
```

**GEF**
```
URL: hugsy.github.io/gef/
Commands: gef --help
```

**ARM**
```
URL: developer.arm.com/documentation
Key: ARM Architecture Reference Manual
```

**x86/x64**
```
URL: www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html
Quick ref: www.felixcloutier.com/x86/
```

## Cheat Sheets

**Assembly Quick Reference**
```
x86: https://www.cs.virginia.edu/~evans/cs216/guides/x86.html
ARM: https://azeria-labs.com/downloads/cheatsheetv1.3-1920x1080.png
```

**GDB Commands**
```
URL: darkdust.net/files/GDB%20Cheat%20Sheet.pdf
```

**ROPgadget**
```
URL: github.com/JonathanSalwan/ROPgadget
```

---

# Communities

## Forums & Discord

**1. Reddit**
```
r/ReverseEngineering
r/Pwn
r/netsec
r/AskNetsec
r/HowToHack
```

**2. Discord Servers**
```
- HackTheBox Official
- TryHackMe Official
- LiveOverflow
- PwnCollege
- InfoSec Prep
```

**3. Stack Exchange**
```
- security.stackexchange.com
- reverseengineering.stackexchange.com
```

## IRC (Still active!)

```
Freenode/Libera.chat:
- #ghidra
- #radare
- ##re (reverse engineering)
- #pwntools
```

## Twitter/X (Security Researchers to Follow)

```
@LiveOverflow
@GynvaelEN
@gamozolabs
@hackerfantastic
@MalwareTechBlog
@patrickwardle (macOS)
@aionescu (Windows internals)
@hackingiscool
```

---

# Troubleshooting

## Common Issues

### Ghidra Won't Start

**Issue:** Java version mismatch
**Solution:**
```bash
# Check Java version:
java -version

# Need Java 11+
# Ubuntu:
sudo apt install openjdk-17-jdk

# Set JAVA_HOME in ghidraRun
```

### GEF Not Loading

**Issue:** .gdbinit not sourced
**Solution:**
```bash
# Check if sourced:
cat ~/.gdbinit

# Should contain:
source ~/.gdbinit-gef.py

# If missing, reinstall:
bash -c "$(curl -fsSL https://gef.blah.cat/sh)"
```

### Pwntools Connection Issues

**Issue:** Can't connect to process/remote
**Solution:**
```python
# Local process not found:
# Use absolute path:
p = process('/full/path/to/binary')

# Or set correct working directory:
p = process('./binary', cwd='/path/to/dir')

# Remote connection timeout:
# Check firewall, use correct host/port
p = remote('127.0.0.1', 1234, timeout=10)
```

### QEMU Emulation Fails

**Issue:** "Invalid ELF image"
**Solution:**
```bash
# Ensure correct QEMU variant:
file binary  # Check architecture

# For ARM:
qemu-arm ./binary

# For MIPS:
qemu-mips ./binary

# For static binaries:
qemu-arm-static ./binary

# Install QEMU user-static:
sudo apt install qemu-user-static
```

### Arduino Upload Fails

**Issue:** Permission denied on /dev/ttyUSB0
**Solution:**
```bash
# Add user to dialout group:
sudo usermod -aG dialout $USER

# Logout and login again

# Or manual permission:
sudo chmod 666 /dev/ttyUSB0
```

### Binwalk Extraction Fails

**Issue:** "extractor not found"
**Solution:**
```bash
# Install all extraction dependencies:
sudo apt install mtd-utils gzip bzip2 tar arj lhasa p7zip p7zip-full cabextract cramfsprogs squashfs-tools

# Or use manual extraction:
binwalk -e --run-as=root firmware.bin
```

---

## Performance Optimization

### Ghidra Slow Performance

**Solution:**
```
1. Increase heap size:
   Edit support/launch.properties:
   MAXMEM=4G  (or more)

2. Disable auto-analysis features:
   Edit → Tool Options → Auto Analysis
   Uncheck unnecessary analyzers

3. Use project instead of non-project mode
```

### GDB Slow Stepping

**Solution:**
```
# Disable TUI if slow:
Ctrl+X, Ctrl+A  (toggle)

# Reduce logging:
set logging off

# Disable pagination:
set pagination off
```

---

## Getting Help

**When Stuck:**
1. Read error message carefully
2. Search: "[error message] [tool name]"
3. Check tool's GitHub issues
4. Ask in relevant Discord/IRC
5. Post on Stack Exchange with:
   - What you tried
   - Error messages
   - Environment info
   - Minimal reproducible example

**Good Question Template:**
```
Environment: Ubuntu 22.04, Python 3.10, pwntools 4.11

Problem: Can't connect to remote server

Code:
[paste code]

Error:
[paste full error]

What I tried:
- Checked firewall
- Tested with nc
- Tried different timeout values

Additional info:
- Works locally
- Fails only on remote
```

---

## Updates & Maintenance

### Keep Tools Updated

```bash
# System packages:
sudo apt update && sudo apt upgrade

# Python tools:
pip install --upgrade pwntools angr ropper

# Ghidra:
# Check releases: github.com/NationalSecurityAgency/ghidra/releases

# GEF:
gef update

# Radare2:
r2pm update
```

---

## Additional Resources

### Blogs to Follow

```
- https://doar-e.github.io/ (Exploitation)
- https://googleprojectzero.blogspot.com/ (0-days)
- https://blog.ret2.io/ (CTF team)
- https://ctf-wiki.github.io/ctf-wiki/ (Chinese, use translate)
```

### Podcasts

```
- Darknet Diaries (Stories)
- Risky Business (News)
- Malicious Life (History)
```

---

**This resource hub will be continuously updated. Bookmark and revisit!**

*Last Updated: November 2025*
