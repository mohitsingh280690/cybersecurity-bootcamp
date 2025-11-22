# Quick Reference Guide
## 30-Day Cybersecurity Bootcamp At-A-Glance

> **Quick lookup for daily topics, tools, and time estimates**

---

## Week 1: Foundations (Heavy Hand-Holding)

| Day | Topic | Key Tools | Lab Focus | Challenge | Time |
|-----|-------|-----------|-----------|-----------|------|
| **1** | Binary Analysis & x86 ASM | Ghidra, NASM, GDB | Assembly practice, first RE | Hidden Key | 8-10h |
| **2** | Ghidra Deep Dive | Ghidra, Python | Binary annotation, scripting | License Checker | 8-10h |
| **3** | Dynamic Analysis | GDB, GEF, Python/ptrace | Debugging mastery | Time Bomb | 8-10h |
| **4** | Stack Exploitation | GDB, pwntools | Buffer overflow, shellcode | Stack Overflow 101 | 8-10h |
| **5** | Embedded Intro | Arduino, Ghidra, AVR tools | Arduino firmware analysis | Embedded Crackme | 8-10h |
| **6** | ARM Assembly | QEMU, ARM toolchain | ARM programming & RE | ARM Keygen | 8-10h |
| **7** | **Week 1 CTF** | All above | 10 challenges mixed | Mini CTF | 8-10h |

**Week 1 Goals:** Foundation in RE, basic exploitation, embedded basics  
**Expected Completion:** 7/10 CTF challenges  

---

## Week 2: Intermediate (Moderate Guidance)

| Day | Topic | Key Tools | Lab Focus | Challenge | Time |
|-----|-------|-----------|-----------|-----------|------|
| **8** | Advanced Exploitation - ROP | pwntools, ROPgadget | ROP chains, ret2libc | ROP Olympics (3) | 8-10h |
| **9** | Heap Exploitation | GDB/GEF, pwntools | UAF, heap visualization | Heap Horror | 8-10h |
| **10** | Firmware Extraction | Binwalk, Ghidra | IoT firmware analysis | IoT Backdoor | 8-10h |
| **11** | Hardware Debugging | ST-Link, OpenOCD, UART | JTAG/SWD, bootloader | Locked Board | 8-10h |
| **12** | Cryptography & Side-Channel | ChipWhisperer, Python | Crypto attacks, power analysis | Crypto Casino | 8-10h |
| **13** | Network Protocols | Wireshark, scapy | Protocol RE, MQTT | Smart Home Hack | 8-10h |
| **14** | **Week 2 CTF** | All above | 12 challenges mixed | Intermediate CTF | 8-10h |

**Week 2 Goals:** Advanced exploitation, firmware analysis, hardware skills  
**Expected Completion:** 8/12 CTF challenges  

---

## Week 3: Advanced (Minimal Guidance)

| Day | Topic | Key Tools | Lab Focus | Challenge | Time |
|-----|-------|-----------|-----------|-----------|------|
| **15** | Advanced ARM Exploitation | QEMU, GDB multiarch | ARM ROP, embedded OS | ARM Fortress | 10-12h |
| **16** | RTOS Security | FreeRTOS/Zephyr, OpenOCD | Self-directed project | Research-based | 10-12h |
| **17** | Automotive/CAN Bus | CAN adapter, can-utils | CAN analysis, fuzzing | Car Hacking | 10-12h |
| **18** | Wireless & RF Security | RTL-SDR, HackRF, URH | Independent project | Research-based | 10-12h |
| **19** | Bootloader & Secure Boot | Various | Research challenge | Secure Boot Bypass | 10-12h |
| **20** | Fuzzing & Auto Discovery | AFL++, custom tools | Build your own fuzzer | Research-based | 10-12h |
| **21** | **Week 3 CTF** | All above | 15 advanced challenges | Expert CTF | 10-12h |

**Week 3 Goals:** Independent research, advanced topics, specialization start  
**Expected Completion:** 10/15 CTF challenges  

---

## Week 4: Expert (Minimal Hand-Holding)

| Day | Topic | Key Tools | Lab Focus | Challenge | Time |
|-----|-------|-----------|-----------|-----------|------|
| **22** | Advanced RE Techniques | Ghidra, angr, Frida | Anti-RE, symbolic exec | Protected Binary | 10-14h |
| **23** | Exploit Automation | angr, Triton, Python | Build exploit framework | Research-based | 10-14h |
| **24** | Hardware Hacking Advanced | ChipWhisperer, scope | Glitching, side-channel | Research-based | 10-14h |
| **25** | Malware Analysis | Volatility, sandboxes | Real malware samples | Research-based | 10-14h |
| **26** | **Specialization Project (1/2)** | Varies | Major project work | Varies | 10-14h |
| **27** | **Specialization Project (2/2)** | Varies | Major project completion | Varies | 10-14h |
| **28** | OSINT, Web Security & Bug Bounty | Burp, SQLmap, theHarvester | OSINT + web testing | Real-world assessment | 10-14h |
| **29** | Red Teaming & **Final CTF** | All tools + Metasploit | Red team engagement + 25 challenges | Cyber Gauntlet | 12+h |
| **30** | **Capstone Presentation** | N/A | Present project, review | Planning | 6-8h |

**Week 4 Goals:** Specialization mastery, portfolio projects, career readiness  
**Expected Completion:** Comprehensive specialization project  

---

## Tool Usage Timeline

### When Each Tool is Introduced

**Day 1:**
- Ghidra (primary RE tool)
- GDB (basic debugging)
- NASM (assembly)
- Compiler (gcc/g++)

**Day 2:**
- Ghidra scripting (Python)
- Advanced Ghidra features

**Day 3:**
- GEF (GDB enhancement)
- pwntools (basic usage)

**Day 4:**
- pwntools (exploitation)
- Shellcode tools

**Day 5:**
- Arduino IDE/PlatformIO
- avr-objdump
- AVR toolchain

**Day 6:**
- QEMU (ARM emulation)
- ARM cross-compiler
- GDB multiarch

**Day 8:**
- ROPgadget/ropper
- Advanced pwntools

**Day 9:**
- GEF heap commands
- Heap exploitation tools

**Day 10:**
- Binwalk
- Firmware analysis toolkit

**Day 11:**
- OpenOCD
- ST-Link/J-Link
- Logic analyzer software

**Day 12:**
- ChipWhisperer
- Crypto libraries

**Day 13:**
- Wireshark
- scapy
- MQTT tools

**Day 15+:**
- angr (symbolic execution)
- Frida (dynamic instrumentation)
- AFL++ (fuzzing)
- Volatility (memory forensics)
- Custom tool development

**Day 28:**
- Burp Suite (web security)
- SQLmap (SQL injection)
- theHarvester (OSINT)
- Recon-ng (reconnaissance)
- Shodan (device search)
- Gobuster/ffuf (web enumeration)

**Day 29:**
- Metasploit basics (C2 framework)
- Red team tools
- Evasion techniques

---

## Difficulty Progression

```
Week 1: ████░░░░░░ (40% difficulty - learning tools)
Week 2: ██████░░░░ (60% difficulty - applying knowledge)
Week 3: ████████░░ (80% difficulty - independent work)
Week 4: ██████████ (100% difficulty - expert level)
```

## Hand-Holding Levels

```
Day 1-7:   ████████████████░░░░ (80-100% guidance)
Day 8-14:  ████████████░░░░░░░░ (50-70% guidance)
Day 15-21: ██████░░░░░░░░░░░░░░ (25-35% guidance)
Day 22-30: ██░░░░░░░░░░░░░░░░░░ (5-15% guidance)
```

---

## Daily Time Breakdown (Typical)

### Week 1 Example (Day 4 - Binary Exploitation)

```
08:00-09:00  Morning Review & Theory Reading (1h)
09:00-12:00  Deep Theory: Memory Layout, Stack, Protections (3h)
12:00-13:00  Lunch Break
13:00-15:00  Lab 4.1: Buffer Overflow Exploit (2h)
15:00-17:00  Lab 4.2: Shellcode Writing (2h)
17:00-18:00  Break
18:00-20:00  Challenge: Stack Overflow 101 (2h)
20:00-20:30  Document Progress, Writeup Notes (30min)

Total: ~9 hours (excluding breaks)
```

### Week 3 Example (Day 17 - Automotive)

```
08:00-09:00  Research: CAN Bus Protocol Reading (1h)
09:00-11:00  Theory: Automotive Architecture (2h)
11:00-13:00  Lab: CAN Traffic Capture & Analysis (2h)
13:00-14:00  Lunch Break
14:00-17:00  Project: Protocol Reverse Engineering (3h)
17:00-18:00  Break
18:00-21:00  Project: Fuzzer Implementation (3h)
21:00-22:00  Challenge: Car Hacking CTF (1h)
22:00-22:30  Documentation (30min)

Total: ~11.5 hours (excluding breaks)
```

---

## Key Milestones

### Week 1 Completion
- [ ] Can read assembly fluently
- [ ] Comfortable with Ghidra
- [ ] Can debug with GDB effectively
- [ ] Performed first exploit
- [ ] Analyzed embedded firmware

### Week 2 Completion
- [ ] Built working ROP chains
- [ ] Exploited heap vulnerabilities
- [ ] Extracted IoT firmware
- [ ] Used hardware debuggers
- [ ] Reverse engineered protocols

### Week 3 Completion
- [ ] Independent research capability
- [ ] Advanced ARM exploitation
- [ ] Embedded OS analysis
- [ ] Custom tool development
- [ ] Original security findings

### Week 4 Completion
- [ ] Specialization project complete
- [ ] Automated exploitation framework
- [ ] Advanced hardware attacks
- [ ] Professional presentations
- [ ] Portfolio ready for careers

---

## Resource Usage by Week

### Books to Read

**Week 1:**
- Practical Reverse Engineering (Chapters 1-3)
- Intel/ARM manuals (as reference)

**Week 2:**
- Practical Reverse Engineering (Chapters 4-6)
- The Shellcoder's Handbook (Chapters 1-5)

**Week 3:**
- The Car Hacker's Handbook (selected chapters)
- Practical IoT Hacking (selected chapters)

**Week 4:**
- Research papers on specialization topic
- Advanced exploitation papers

### Online Platforms

**Week 1:**
- Exploit Education
- Microcorruption (Days 5-6)
- Assembly tutorials

**Week 2:**
- ROP Emporium
- Pwnable.kr
- HackTheBox (easy boxes)

**Week 3:**
- HackTheBox (medium boxes)
- TryHackMe (advanced paths)
- IoT Village challenges

**Week 4:**
- CTF writeups (research)
- Bug bounty platforms
- Academic conferences

---

## Hardware Usage Schedule

### When You Need Hardware

**Day 5-6:** Arduino (optional but recommended)  
**Day 10:** ESP32 or firmware samples (can use samples)  
**Day 11:** ST-Link debugger + board (or virtual setup)  
**Day 12:** ChipWhisperer (or simulation)  
**Day 17:** CAN adapter (or virtual CAN)  
**Day 18:** RTL-SDR (or sample captures)  
**Day 24:** ChipWhisperer/scope (or simulation)  

**Minimum hardware budget:** $0 (all can be simulated)  
**Recommended hardware budget:** $100-150 (better experience)  
**Full hardware setup:** $500+ (professional-grade)  

---

## Common Questions Quick Answers

**Q: Can I skip days?**  
A: Not recommended. Each builds on previous days.

**Q: What if I don't have hardware?**  
A: Use provided samples and virtual environments.

**Q: How much coding experience needed?**  
A: Basic C and Python. You'll learn more as you go.

**Q: Can I do this part-time?**  
A: Possible but challenging. Would extend to 60+ days.

**Q: What if I fail challenges?**  
A: Normal! Review theory, try again, ask for hints.

**Q: Is this enough for a job?**  
A: Foundation, yes. But continue learning after.

**Q: What certification should I get next?**  
A: OSCP is natural next step.

---

## Emergency Resources

### Stuck on Assembly?
- Azeria Labs ARM tutorials
- x86 Assembly tutorials (tutorialspoint)
- Practice on Exploit Education

### Stuck on Exploitation?
- Nightmare course
- LiveOverflow videos
- ROP Emporium (for ROP)

### Stuck on Embedded?
- Microcorruption
- Practical IoT Hacking book
- Stacksmashing YouTube

### Stuck on Tooling?
- Tool's official documentation
- GitHub issues for tool
- Discord communities

---

## Quick Command Reference

### Ghidra
```
Ctrl+L          Go to address
G               Find strings
X on symbol     Show XREFs
Ctrl+Shift+E    Export program
```

### GDB/GEF
```
b *0x401234     Breakpoint
r               Run
c               Continue
ni              Step (next instruction)
si              Step into
info registers  Show registers
x/20x $rsp     Examine stack
vmmap          Memory mappings (GEF)
```

### Pwntools
```python
p = process('./binary')
p = remote('host', port)
p.sendline(payload)
p.recv()
p.interactive()
```

### Radare2
```
aaa            Analyze
afl            List functions
pdf @main      Disassemble
VV             Visual graph
```

---

## Progress Checkpoints

### End of Week 1
**Questions to ask yourself:**
- Can I identify functions in Ghidra?
- Can I read assembly code?
- Do I understand the stack?
- Can I use GDB to debug?
- Have I exploited a buffer overflow?

**If NO to any:** Spend extra time on that topic before Week 2

### End of Week 2
**Questions to ask yourself:**
- Can I build ROP chains?
- Do I understand heap internals?
- Can I extract firmware?
- Have I used JTAG/SWD?
- Can I analyze network protocols?

**If NO to any:** Review that day's material

### End of Week 3
**Questions to ask yourself:**
- Can I research independently?
- Have I analyzed embedded OS?
- Can I build security tools?
- Do I understand advanced techniques?
- Am I ready for expert content?

**If NO to many:** Consider extending Week 3

### End of Week 4
**Questions to ask yourself:**
- Is my project complete?
- Can I present it professionally?
- Have I documented everything?
- Do I have a portfolio?
- Am I ready for job applications?

**If NO to any:** Polish before considering course complete

---

## Final Tips

### For Success
✅ Take detailed notes daily  
✅ Document all exploits/solutions  
✅ Build a GitHub portfolio  
✅ Join security communities  
✅ Practice consistently  
✅ Don't give up when stuck  

### Avoid These
❌ Skipping theory for challenges  
❌ Moving on without understanding  
❌ Not documenting your work  
❌ Avoiding difficult topics  
❌ Learning tools without concepts  
❌ Giving up too early  

---

**Keep this reference handy throughout your 30-day journey!**

*Last Updated: November 2025*
