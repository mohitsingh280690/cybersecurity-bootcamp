# Cybersecurity Bootcamp: Zero to Security Researcher
## 30-Day Intensive or 45-Day Standard Track

> **An intensive, hands-on journey through binary exploitation, reverse engineering, and embedded systems security**

---

## 📋 Overview

This bootcamp is available in **two tracks** to fit your schedule and learning pace:

### 🔥 **30-Day Intensive Track**
- 8-14 hours/day
- Fast-paced, demanding
- Best for: Full-time students, bootcamp participants, career changers with time off

### 📚 **45-Day Standard Track** (Recommended)
- 5-8 hours/day
- Better retention and practice time
- Built-in review days and buffer time
- Best for: Working professionals, part-time learners, deeper mastery

Both tracks cover the same comprehensive curriculum and take you from cybersecurity beginner to competent security researcher with skills in:

- **Binary Reverse Engineering** (x86, x64, ARM)
- **Exploit Development** (Stack, heap, ROP chains)
- **Embedded Systems Security** (Microcontrollers & embedded Linux)
- **Firmware Analysis** (Extraction, modification, exploitation)
- **Hardware Security** (JTAG/SWD, side-channels, glitching)
- **Network Protocol Analysis** (IoT, automotive, wireless)
- **Web Application Security** (SQL injection, XSS, IDOR, etc.)
- **OSINT & Reconnaissance** (Information gathering, dorking, enumeration)
- **Red Team Techniques** (C2, lateral movement, persistence, evasion)
- **Automated Vulnerability Discovery** (Fuzzing, symbolic execution)

### What Makes This Different?

✅ **Progressive difficulty** - Starts with heavy guidance, gradually reduces hand-holding  
✅ **Practical focus** - 70% hands-on labs and challenges, 30% theory  
✅ **Embedded + Traditional** - Covers both embedded and non-embedded platforms  
✅ **Real tools** - Ghidra, IDA, GDB, Frida, ChipWhisperer, and more  
✅ **CTF-style challenges** - Practice with competition-quality problems  
✅ **AI-assisted learning** - Intelligent agent provides appropriate guidance  
✅ **Portfolio-ready** - Build demonstrable skills and projects  

---

## 📁 Course Structure

```
cybersecurity/
├── README.md                    # This file - start here
├── COURSE_STRUCTURE.md          # Complete 30-day intensive curriculum
├── 45_DAY_SCHEDULE.md          # Extended 45-day standard track (recommended)
├── AI_AGENT_GUIDE.md           # Guide for AI assistant behavior
├── PROGRESS_TRACKER.md         # Daily checklist and logging
├── RESOURCES.md                # Tools, links, setup guides
├── QUICK_REFERENCE.md          # At-a-glance guide
├── challenges/                 # CTF-style challenges (to be created)
├── labs/                       # Hands-on lab exercises (to be created)
├── solutions/                  # Solution writeups (to be created)
└── student-work/              # Your code and notes go here
```

---

## 🎯 Learning Objectives

By the end of this bootcamp, you will be able to:

### Week 1: Foundations
- Read and write x86/ARM assembly fluently
- Reverse engineer binaries using Ghidra and GDB
- Perform basic buffer overflow exploits
- Analyze embedded firmware
- Extract and modify IoT device firmware

### Week 2: Intermediate
- Build ROP chains to bypass NX/DEP
- Exploit heap vulnerabilities (UAF, double-free)
- Perform hardware debugging with JTAG/SWD
- Analyze cryptographic implementations
- Reverse engineer network protocols

### Week 3: Advanced
- Exploit embedded operating systems (RTOS)
- Perform automotive CAN bus attacks
- Conduct wireless/RF security analysis
- Bypass secure boot mechanisms
- Build custom fuzzers

### Week 4: Expert
- Develop automated exploitation frameworks
- Perform advanced hardware attacks (glitching, side-channel)
- Master OSINT and web application security
- Learn red team methodologies and techniques
- Conduct original security research
- Find 0-day vulnerabilities
- Present professional security assessments

---

## ⏱️ Time Commitment

### 30-Day Intensive Track
**Week 1:** 8-10 hours/day (Foundations)  
**Week 2:** 8-10 hours/day (Building skills)  
**Week 3:** 10-12 hours/day (Advanced topics)  
**Week 4:** 10-14 hours/day (Specialization projects)  
**Total:** ~280-320 hours over 30 days

### 45-Day Standard Track (Recommended)
**Weeks 1-2:** 5-7 hours/day (Foundations with practice)  
**Weeks 3-4:** 6-8 hours/day (Intermediate with review)  
**Weeks 5-6:** 6-8 hours/day (Advanced with deeper dives)  
**Week 6.5:** 8-10 hours/day (Specialization & final project)  
**Total:** ~280-320 hours over 45 days

**Note:** Same total hours, just distributed differently for better retention!

### Daily Schedule Template

```
Morning (8am-12pm):    Theory & Reading
Lunch Break (12pm-1pm)
Afternoon (1pm-6pm):   Hands-on Labs
Dinner Break (6pm-7pm)
Evening (7pm-10pm):    Challenges & Practice
```

**Note:** Adjust to your schedule, but consistency is key!

---

## 🚀 Getting Started

### Step 0: Prerequisites

**No prior security experience required**, but you should have:
- [ ] Basic programming knowledge (C, Python, or similar)
- [ ] Comfortable with command line (Linux/Windows terminal)
- [ ] Understanding of basic computer architecture concepts
- [ ] Ability to search for and read documentation
- [ ] **Most importantly:** Persistence and willingness to struggle

**Optional but helpful:**
- Computer science degree or equivalent knowledge
- Experience with Linux
- Basic networking knowledge

### Step 1: Environment Setup

Choose your learning environment:

**Option A: Linux (Recommended)**
```bash
# Ubuntu 22.04 LTS recommended
# Follow RESOURCES.md for tool installation
```

**Option B: Windows + WSL2**
```powershell
# Enable WSL2
wsl --install
# Install Ubuntu 22.04
wsl --install -d Ubuntu-22.04
# Follow Linux instructions in WSL
```

**Option C: Virtual Machine**
```
# Download Kali Linux or Ubuntu
# Configure VM: 4GB+ RAM, 50GB+ disk, 2+ CPU cores
# Follow RESOURCES.md for additional tools
```

**See [RESOURCES.md](RESOURCES.md) for detailed setup instructions.**

### Step 2: Install Essential Tools (Day 0)

From [RESOURCES.md](RESOURCES.md), install at minimum:
- [ ] Ghidra
- [ ] GDB with GEF
- [ ] Python 3 + pwntools
- [ ] QEMU
- [ ] Radare2/Cutter
- [ ] Wireshark
- [ ] Binwalk
- [ ] Arduino IDE or PlatformIO
- [ ] Git

**Estimated setup time:** 2-4 hours

### Step 3: Optional Hardware

For the best experience with embedded modules:
- Arduino Uno or Nano ($20-30)
- ESP32 DevKit ($10-15)
- USB-to-Serial adapter ($5-10)
- Basic multimeter ($15-25)

**Total hardware cost:** $50-80 minimum, $100-150 recommended

**See [RESOURCES.md](RESOURCES.md) for complete hardware guide.**

### Step 4: Choose Your Track

**30-Day Intensive:** Follow [COURSE_STRUCTURE.md](COURSE_STRUCTURE.md) for daily content  
**45-Day Standard:** Follow [45_DAY_SCHEDULE.md](45_DAY_SCHEDULE.md) for paced learning

**Not sure which to choose?** See comparison in [45_DAY_SCHEDULE.md](45_DAY_SCHEDULE.md)

**Recommendation:** Most students succeed better with the 45-day track.

### Step 5: Begin Day 1

Use [PROGRESS_TRACKER.md](PROGRESS_TRACKER.md) to log your daily progress.

---

## 📚 Course Materials

### Main Documents

| Document | Purpose | When to Use |
|----------|---------|-------------|
| **COURSE_STRUCTURE.md** | Complete 30-day intensive curriculum | Follow for fast-paced learning |
| **45_DAY_SCHEDULE.md** | Extended 45-day standard track with reviews | Follow for better retention (recommended) |
| **AI_AGENT_GUIDE.md** | Instructions for AI assistant on how to help you | Reference when asking AI for help |
| **PROGRESS_TRACKER.md** | Daily checklist and progress logging | Fill out daily to track completion |
| **RESOURCES.md** | Tool installation, setup guides, links | Reference when setting up or troubleshooting |
| **QUICK_REFERENCE.md** | At-a-glance guide for 30-day track | Quick lookup for topics and tools |

### How to Use the AI Agent

This course is designed to work with an AI assistant (like me!) that adjusts its help level based on your progress:

**Week 1:** I'll provide detailed step-by-step guidance  
**Week 2:** I'll give hints and ask leading questions  
**Week 3:** You'll need to show significant effort before I help  
**Week 4:** I'll act as a peer reviewer, not a teacher  

**See [AI_AGENT_GUIDE.md](AI_AGENT_GUIDE.md) for details on how this works.**

---

## 🎓 Suggested Additions (Your Feedback)

This course was designed based on your requirements. Here are additional elements we've included:

### ✅ Already Included
- **Binary Exploitation** - Stack, heap, ROP chains (Days 4, 8, 9)
- **Cryptography** - Implementation flaws, side-channels (Day 12)
- **Hardware Security** - JTAG, firmware extraction, glitching (Days 11, 24)
- **Network Analysis** - Protocol RE, IoT protocols (Day 13)
- **Web Application Security** - SQL injection, XSS, IDOR, SSRF (Day 28)
- **OSINT** - Reconnaissance, dorking, subdomain enum (Day 28)
- **Red Teaming** - Lateral movement, C2, evasion (Day 29)
- **Real-World Tools** - Ghidra, IDA, r2, Binary Ninja, Burp Suite (Throughout)
- **CTF Challenges** - Weekly competitions + daily challenges
- **Multiple Platforms** - Arduino, ESP32, STM32, RPi, x86, ARM
- **Progressive Independence** - From 100% → 5% hand-holding

### 💡 Optional Additions You Can Make
- **Specific CVE Analysis** - Study real-world vulnerabilities
- **Mobile Security** - Android/iOS specific content (APK reversing, Frida on mobile)
- **Cloud Security** - Container/VM escape techniques
- **Advanced Web** - Deserialization, JWT attacks, GraphQL security
- **Social Engineering** - Phishing campaigns, pretexting

**Want to add something? Fork and modify the course structure!**

---

## 📊 Course Metrics & Goals

### Success Criteria

By the end of 30 days, you should be able to:

**Technical Skills:**
- [ ] Reverse engineer a medium-complexity binary independently
- [ ] Write working exploits for common vulnerability classes
- [ ] Extract and analyze firmware from IoT devices
- [ ] Use hardware debuggers (JTAG/SWD) effectively
- [ ] Build custom security tools and automation
- [ ] Conduct security research and document findings

**Portfolio:**
- [ ] 10+ solved CTF challenges documented
- [ ] 3+ original security tools/scripts
- [ ] 1 major specialization project (Week 4)
- [ ] Multiple writeups demonstrating methodology
- [ ] GitHub repository with your work

**Career Readiness:**
- [ ] Technical skills for entry-level security roles
- [ ] Portfolio to show in interviews
- [ ] Understanding of bug bounty programs
- [ ] Foundation for OSCP or similar certifications

### Assessment

**Week 1 CTF:** Aim for 7/10 challenges solved  
**Week 2 CTF:** Aim for 8/12 challenges solved  
**Week 3 CTF:** Aim for 10/15 challenges solved  
**Week 4 Project:** Complete and professional quality  

---

## 🛠️ Troubleshooting

### Common Issues

**"I'm stuck on Day X and can't progress"**
- This is normal! Security is hard.
- Review the theory again
- Try simpler variations of the challenge
- Ask the AI agent for hints (appropriate to your week)
- **Consider switching to 45-day track** for more time
- It's okay to spend 2-3 days on difficult topics

**"I don't have hardware for embedded labs"**
- Use provided firmware samples
- QEMU can emulate most architectures
- Focus on firmware analysis vs. hardware interaction
- Consider investing $50-100 if you enjoy the content

**"I'm ahead/behind schedule"**
- Ahead: Great! Add depth, try alternative approaches, help others
- Behind: Quality > speed. Extend days if needed
- **Consider the 45-day track** for sustainable pace
- Adjust pace to your learning style
- Can extend to 50-60 days if needed

**"The AI agent isn't helping enough/too much"**
- Check [AI_AGENT_GUIDE.md](AI_AGENT_GUIDE.md) for expected behavior
- Remind the agent what week you're in
- Be explicit about the kind of help you need

**More troubleshooting in [RESOURCES.md](RESOURCES.md)**

---

## 🤝 Contributing

This course is open for improvements! Ways to contribute:

### For Students
- **Report issues:** Typos, broken links, unclear instructions
- **Share solutions:** Your approaches to challenges
- **Suggest improvements:** Topics, resources, better explanations

### For Instructors/Experts
- **Create challenges:** Design CTF-style problems for the course
- **Provide labs:** Hands-on exercises with solutions
- **Review content:** Technical accuracy, pedagogical approach
- **Add resources:** Links, tools, papers, videos

### For Tool Authors
- **Provide setup guides:** Specific to your tool
- **Create tutorials:** Tailored to this curriculum
- **Offer student licenses:** If applicable

**Contribution process:**
1. Fork the repository
2. Make changes
3. Submit pull request with description
4. Discuss and iterate

---

## 📜 License & Usage

**Educational Use:** Free to use, modify, and share  
**Attribution:** Please credit this course when sharing  
**Commercial Use:** Contact for licensing  

**Materials are provided as-is for educational purposes.**

### Ethical Guidelines

**You MUST:**
- ✅ Only practice on your own systems
- ✅ Use authorized CTF platforms
- ✅ Get written permission before security testing
- ✅ Follow responsible disclosure practices
- ✅ Respect intellectual property and privacy

**You MUST NOT:**
- ❌ Attack systems without authorization
- ❌ Use skills for malicious purposes
- ❌ Access others' data without permission
- ❌ Violate any laws or regulations
- ❌ Harm individuals or organizations

**Legal Disclaimer:** This course teaches security for defensive and research purposes. Students are responsible for ensuring their activities are legal and authorized.

---

## 🏆 Success Stories

*This section will be updated with testimonials from students who complete the bootcamp.*

**Have you completed the course? Share your experience!**

---

## 📞 Support & Community

### Getting Help

1. **Check Documentation First**
   - [RESOURCES.md](RESOURCES.md) for setup issues
   - [COURSE_STRUCTURE.md](COURSE_STRUCTURE.md) for content questions
   - [AI_AGENT_GUIDE.md](AI_AGENT_GUIDE.md) for AI assistance

2. **Ask the AI Agent**
   - Available 24/7 for questions
   - Adjusts help level to your progress
   - Can explain concepts, debug code, provide hints

3. **Community Resources**
   - Reddit: r/ReverseEngineering, r/Pwn, r/AskNetsec
   - Discord: HackTheBox, TryHackMe, InfoSec Prep
   - IRC: #ghidra, #radare, ##re

4. **Office Hours** (If available)
   - Check course announcement for live Q&A sessions

### Staying Motivated

**Tips for completing the 30 days:**
- 📅 Block calendar time daily
- 👥 Find a study buddy or accountability partner
- 📝 Document your progress (Twitter, blog, notes)
- 🎯 Focus on learning, not perfection
- 🏖️ Take breaks when frustrated
- 🎉 Celebrate small wins
- 💪 Remember: Struggle = Growth

**Motivational reminder:** Every expert was once a beginner. The difference is persistence.

---

## 🎯 After the Bootcamp

### Next Steps

**Certifications:**
- OSCP (Offensive Security Certified Professional)
- OSCE (Offensive Security Certified Expert)
- GREM (GIAC Reverse Engineering Malware)
- eWPT (eLearnSecurity Web Penetration Tester)

**Continued Learning:**
- Participate in CTFs regularly
- Contribute to bug bounty programs
- Research specific topics deeply
- Build security tools
- Write blog posts/papers
- Present at conferences

**Career Paths:**
- Security Researcher
- Penetration Tester
- Reverse Engineer
- Exploit Developer
- Embedded Security Engineer
- Malware Analyst
- Bug Bounty Hunter
- Security Consultant

**Community Engagement:**
- Join local security meetups
- Attend conferences (DEF CON, Black Hat, etc.)
- Contribute to open-source security tools
- Mentor others learning security

---

## 🙏 Acknowledgments

This course draws inspiration from:
- Offensive Security's methodology
- LiveOverflow's teaching approach
- Azeria Labs' ARM tutorials
- Exploit Education's progressions
- Countless CTF creators and security researchers

**Special thanks to the open-source security community for creating amazing tools and resources.**

---

## 📅 Course Version

**Version:** 1.0  
**Release Date:** November 2025  
**Last Updated:** November 2025  

**Changelog:**
- v1.0 (Nov 2025): Initial release

---

## 🚦 Quick Start Checklist

Ready to begin? Complete this checklist:

- [ ] Read this README completely
- [ ] **Choose your track:** 30-day intensive OR 45-day standard
- [ ] Review your chosen schedule ([COURSE_STRUCTURE.md](COURSE_STRUCTURE.md) or [45_DAY_SCHEDULE.md](45_DAY_SCHEDULE.md))
- [ ] Set up your learning environment (Linux/WSL/VM)
- [ ] Install essential tools from [RESOURCES.md](RESOURCES.md)
- [ ] (Optional) Order hardware for embedded modules
- [ ] Open [PROGRESS_TRACKER.md](PROGRESS_TRACKER.md) and fill in your info
- [ ] Block daily study time on your calendar (30 or 45 days)
- [ ] Join a security Discord for community support
- [ ] Tell someone about your goal (accountability!)
- [ ] **START DAY 1** 🚀

---

## 💬 Final Words

**Security research is challenging**, but it's also incredibly rewarding. You'll face moments of frustration, confusion, and doubt. This is normal and expected.

**Remember:**
- Every expert struggled at first
- Failure is part of learning
- Asking for help is a sign of strength
- Persistence beats talent
- The community is supportive

**You've got this. Now go break some binaries (ethically)!** 🔓

---

**Ready? Choose your track:**
- **30-Day Intensive:** Open [COURSE_STRUCTURE.md](COURSE_STRUCTURE.md) and begin Day 1
- **45-Day Standard:** Open [45_DAY_SCHEDULE.md](45_DAY_SCHEDULE.md) and begin Day 1

**Questions? Ask the AI agent or check [RESOURCES.md](RESOURCES.md).**

**Let's make you a security researcher in 30-45 days!** 💪🔐

---

*Happy Hacking!*  
*— The Cybersecurity Bootcamp Team*
