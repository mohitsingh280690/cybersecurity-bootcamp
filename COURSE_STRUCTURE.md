# Cybersecurity Bootcamp: Embedded & Non-Embedded Security
## 30-Day Intensive Course - Zero to Advanced

---

## Course Philosophy
- **Week 1**: Heavy hand-holding with detailed explanations
- **Week 2**: Moderate guidance with increasing independence
- **Week 3**: Minimal guidance - student-driven exploration
- **Week 4**: Advanced topics - research and self-learning focus

---

## Prerequisites Setup (Day 0)
### Tools Installation Checklist
- [ ] Ghidra (Latest version)
- [ ] IDA Free
- [ ] Radare2/Cutter
- [ ] GDB with GEF/PEDA
- [ ] Python 3.x with pwntools
- [ ] QEMU (for ARM/MIPS emulation)
- [ ] Wireshark
- [ ] Binwalk
- [ ] Arduino IDE
- [ ] PlatformIO
- [ ] Docker
- [ ] Burp Suite Community
- [ ] Git
- [ ] VSCode/IDE of choice

### Hardware (Optional but Recommended)
- Arduino Uno/Nano
- ESP32 DevKit
- ST-Link/J-Link debugger
- USB-to-Serial adapter
- Logic analyzer (cheap 8-channel)

---

# WEEK 1: Foundations & Heavy Guidance

## Day 1: Introduction to Binary Analysis & Reverse Engineering Basics
**Hand-Holding Level: 100%**

### Morning Theory (3-4 hours)
- **Binary Formats & Compilation**
  - ELF, PE, Mach-O structure deep dive
  - Compilation pipeline: Source → Assembly → Object → Binary
  - Static vs Dynamic linking
  - Sections: .text, .data, .bss, .rodata, .plt, .got
  
- **Assembly Fundamentals (x86/x64)**
  - Registers: General purpose, special purpose, flags
  - Instruction types: Data movement, arithmetic, control flow
  - Stack operations and calling conventions (cdecl, stdcall, fastcall)
  - Function prologue/epilogue patterns

- **Reading Assignment**
  - Practical Reverse Engineering (Chapter 1-2)
  - Intel x86 Manual basics

### Afternoon Coding (3-4 hours)
- **Lab 1.1: Your First Reverse Engineering**
  ```
  Task: Create a simple C program that:
  1. Takes user input
  2. Performs basic XOR encryption
  3. Prints result
  
  Then:
  - Compile with gcc (with and without symbols)
  - Open in Ghidra and identify main function
  - Locate the XOR operation in assembly
  - Trace the encryption key
  ```

- **Lab 1.2: Assembly Practice**
  ```
  Write assembly programs (NASM):
  1. Hello World
  2. Simple addition of two numbers
  3. Loop to sum array
  4. Recursive factorial function
  
  Compile, run, and debug with GDB
  ```

### Evening Challenge (2 hours)
- **Challenge 1: "The Hidden Key"**
  - Provided: Compiled binary (stripped)
  - Goal: Extract the hardcoded password
  - Tools: Ghidra + strings command
  - Hints: Provided step-by-step guide
  - Expected time: 30-45 minutes

### Resources
- Ghidra Quick Start Guide (provided)
- x86 Assembly cheat sheet
- Video: "Introduction to x86 Assembly" (linked)

---

## Day 2: Ghidra Deep Dive & Static Analysis
**Hand-Holding Level: 95%**

### Morning Theory (3-4 hours)
- **Ghidra Architecture**
  - CodeBrowser interface
  - Decompiler vs Disassembler
  - Symbol tree and function graphs
  - Data type management
  - Cross-references (XREFs)
  
- **Static Analysis Techniques**
  - Identifying functions and their purposes
  - String references
  - Constant analysis
  - Control flow graphs
  - Recognizing common patterns (loops, if-else, switch)

- **C to Assembly Patterns**
  - How if/else translates
  - Loop constructs (for, while, do-while)
  - Switch statements and jump tables
  - Function calls and returns

### Afternoon Coding (3-4 hours)
- **Lab 2.1: Annotating Binaries**
  ```
  Task: Provided complex binary (with source)
  1. Rename functions appropriately
  2. Add comments explaining logic
  3. Identify all string usages
  4. Create custom data types for structs
  5. Compare with source code
  ```

- **Lab 2.2: Scripting Ghidra**
  ```
  Write Python scripts for Ghidra:
  1. Auto-find all string XREFs
  2. List all function calls
  3. Find potential crypto constants (S-boxes, magic numbers)
  4. Export function call graph
  ```

### Evening Challenge (2 hours)
- **Challenge 2: "License Checker"**
  - Provided: Binary that checks license key
  - Goal: Understand the algorithm and generate valid key
  - Tools: Ghidra
  - Hints: Detailed walkthrough for first half
  - Expected time: 1-1.5 hours

### Resources
- Ghidra scripting documentation
- Common crypto constants list
- Video: "Advanced Ghidra Features"

---

## Day 3: Dynamic Analysis & Debugging
**Hand-Holding Level: 90%**

### Morning Theory (3-4 hours)
- **Debugging Fundamentals**
  - Breakpoints: Types and strategies
  - Stepping: Step-in, step-over, step-out
  - Watchpoints and conditional breakpoints
  - Memory inspection
  - Register manipulation

- **GDB/GEF Advanced**
  - GEF interface and features
  - Heap commands
  - Pattern creation for offset finding
  - Memory maps and permissions
  - Process injection basics

- **Dynamic vs Static Analysis**
  - When to use each
  - Anti-debugging techniques (introduction)
  - Combining both approaches

### Afternoon Coding (3-4 hours)
- **Lab 3.1: GDB Mastery**
  ```
  Provided: Crackme binary
  Tasks:
  1. Set breakpoint at main
  2. Find comparison function
  3. Change register value to bypass check
  4. Dump memory at specific address
  5. Modify program flow
  6. Trace function calls
  ```

- **Lab 3.2: Building Your Own Debugger**
  ```
  Create Python script using ptrace:
  1. Attach to process
  2. Read registers
  3. Set breakpoint
  4. Continue execution
  5. Dump memory region
  ```

### Evening Challenge (2 hours)
- **Challenge 3: "Time Bomb"**
  - Provided: Binary with time-based check
  - Goal: Bypass time check without patching
  - Tools: GDB/GEF
  - Hints: Guide on finding time functions
  - Expected time: 1 hour

### Resources
- GDB cheat sheet
- GEF documentation
- Python ptrace library docs

---

## Day 4: Binary Exploitation Basics - Stack
**Hand-Holding Level: 85%**

### Morning Theory (4 hours)
- **Memory Layout**
  - Stack, heap, data, code segments
  - Stack growth and frame structure
  - Endianness implications
  
- **Buffer Overflow Fundamentals**
  - Vulnerable functions (strcpy, gets, scanf)
  - Stack smashing basics
  - Return address overwrite
  - Shell code introduction
  - NOP sleds

- **Protection Mechanisms**
  - Stack canaries (SSP)
  - NX/DEP
  - ASLR
  - PIE
  - RELRO

### Afternoon Coding (4 hours)
- **Lab 4.1: First Buffer Overflow**
  ```
  Provided: Vulnerable program (no protections)
  Tasks:
  1. Identify buffer size
  2. Calculate offset to return address
  3. Craft payload to redirect execution
  4. Spawn shell
  5. Document the exploit
  ```

- **Lab 4.2: Shellcode Writing**
  ```
  Write x86 shellcode:
  1. execve("/bin/sh") - basic
  2. Remove null bytes
  3. Make it position independent
  4. Test in vulnerable program
  ```

### Evening Challenge (2 hours)
- **Challenge 4: "Stack Overflow 101"**
  - Provided: Binary with simple overflow
  - Goal: Get shell access
  - Tools: GDB, pwntools, Python
  - Hints: Partial exploit script provided
  - Expected time: 1.5 hours

### Resources
- Pwntools documentation
- Shellcode database
- Video: "Buffer Overflow Explained"

---

## Day 5: Introduction to Embedded Systems
**Hand-Holding Level: 85%**

### Morning Theory (3-4 hours)
- **Embedded Architecture Basics**
  - Microcontrollers vs Microprocessors
  - ARM Cortex-M architecture (M0, M3, M4)
  - Memory-mapped I/O
  - Interrupts and exception handling
  - Boot process
  
- **Common Embedded Platforms**
  - Arduino (AVR architecture)
  - ESP32 (Xtensa)
  - STM32 (ARM Cortex-M)
  - Raspberry Pi (ARM Cortex-A)

- **Embedded Development Basics**
  - Cross-compilation
  - Flashing firmware
  - Serial communication (UART)
  - Hardware debugging interfaces (JTAG, SWD)

### Afternoon Coding (3-4 hours)
- **Lab 5.1: Arduino Basics**
  ```
  Create Arduino programs:
  1. Blink LED (understand GPIO)
  2. Serial communication
  3. Read sensor data
  4. Simple password check in firmware
  5. Extract and analyze compiled hex file
  ```

- **Lab 5.2: Firmware Analysis**
  ```
  Tasks:
  1. Extract firmware from Arduino
  2. Open in Ghidra with AVR processor
  3. Identify main loop
  4. Find serial communication code
  5. Locate password check function
  ```

### Evening Challenge (2 hours)
- **Challenge 5: "Embedded Crackme"**
  - Provided: Arduino firmware (hex file)
  - Goal: Find hidden password in firmware
  - Tools: Ghidra, avr-objdump
  - Hints: Complete guide for setup
  - Expected time: 1 hour

### Resources
- Arduino reference documentation
- AVR instruction set
- ARM Cortex-M documentation

---

## Day 6: ARM Assembly & QEMU Emulation
**Hand-Holding Level: 80%**

### Morning Theory (3-4 hours)
- **ARM Assembly Deep Dive**
  - Register set (R0-R15, CPSR)
  - Instruction set: Data processing, load/store, branch
  - Thumb vs ARM mode
  - Calling conventions (AAPCS)
  - Conditional execution
  
- **ARM vs x86 Differences**
  - RISC vs CISC
  - Load/store architecture
  - Barrel shifter
  - Predication

- **QEMU for Emulation**
  - Setting up ARM emulation
  - Running ARM binaries on x86
  - Debugging ARM with GDB multiarch

### Afternoon Coding (3-4 hours)
- **Lab 6.1: ARM Programming**
  ```
  Write ARM assembly programs:
  1. Hello world
  2. Arithmetic operations
  3. Array manipulation
  4. Function calls with stack
  5. Inline assembly in C
  
  Cross-compile and run in QEMU
  ```

- **Lab 6.2: ARM Reverse Engineering**
  ```
  Provided: ARM binaries (various)
  Tasks:
  1. Analyze in Ghidra (ARM mode)
  2. Identify function calling convention
  3. Trace data flow
  4. Understand Thumb interworking
  ```

### Evening Challenge (2 hours)
- **Challenge 6: "ARM Keygen"**
  - Provided: ARM binary (key checker)
  - Goal: Reverse the algorithm and generate valid keys
  - Tools: QEMU, Ghidra, GDB multiarch
  - Hints: Sample debugging session shown
  - Expected time: 1.5 hours

### Resources
- ARM Architecture Reference Manual
- QEMU documentation
- Cross-compilation tutorial

---

## Day 7: Week 1 CTF & Review
**Hand-Holding Level: 75%**

### Morning Review (2 hours)
- Review all concepts from Week 1
- Q&A session (self-directed research)
- Tool proficiency check

### All-Day CTF (6-8 hours)
- **Mini CTF: "Security Fundamentals"**
  - 10 challenges covering:
    1. x86 reverse engineering (2 challenges)
    2. Ghidra analysis (2 challenges)
    3. Dynamic debugging (2 challenges)
    4. Simple buffer overflow (1 challenge)
    5. Embedded firmware analysis (2 challenges)
    6. ARM reverse engineering (1 challenge)
  
- **Difficulty**: Beginner to intermediate
- **Hints**: Available after 30 minutes per challenge
- **Solutions**: Released after completion

### Evening (2 hours)
- Document learnings
- Prepare questions for Week 2
- Review solution approaches

---

# WEEK 2: Intermediate Topics & Reduced Guidance

## Day 8: Advanced Binary Exploitation - ROP
**Hand-Holding Level: 70%**

### Morning Theory (3-4 hours)
- **Return-Oriented Programming (ROP)**
  - Gadget hunting
  - ROP chain construction
  - Bypassing NX/DEP
  - ret2libc attacks
  - ret2plt technique
  
- **Advanced Stack Techniques**
  - Stack pivoting
  - Frame pointer overwrite
  - Partial overwrite techniques

- **Automation Tools**
  - ROPgadget
  - ropper
  - pwntools ROP module

### Afternoon Coding (4 hours)
- **Lab 8.1: Building ROP Chains**
  ```
  Provided: Binaries with NX enabled
  Tasks:
  1. Find ROP gadgets
  2. Build ret2libc exploit
  3. Leak libc address (if ASLR enabled)
  4. Chain multiple gadgets
  5. Get shell
  
  Document each step of your exploit
  ```

- **Lab 8.2: Automated Exploitation**
  ```
  Create pwntools script:
  1. Automate gadget finding
  2. Build ROP chain programmatically
  3. Handle different binary configurations
  4. Reliable exploit delivery
  ```

### Evening Challenge (2 hours)
- **Challenge 8: "ROP Olympics"**
  - Provided: 3 binaries with different protections
  - Goal: Exploit all using ROP
  - Tools: Your choice
  - Hints: Minimal - general direction only
  - Expected time: 2-3 hours

### Resources
- ROP primer paper
- Pwntools ROP documentation
- Example exploit code (reference only)

---

## Day 9: Heap Exploitation Basics
**Hand-Holding Level: 65%**

### Morning Theory (4 hours)
- **Heap Internals**
  - malloc/free implementation (ptmalloc2)
  - Chunk structure
  - Bins: fast, small, large, unsorted
  - Top chunk and wilderness
  
- **Heap Vulnerabilities**
  - Use-after-free (UAF)
  - Double-free
  - Heap overflow
  - Off-by-one errors
  
- **Exploitation Techniques**
  - Fastbin attack
  - Unlink exploitation
  - House of Spirit
  - Tcache poisoning (glibc 2.26+)

### Afternoon Coding (4 hours)
- **Lab 9.1: Heap Visualization**
  ```
  Tasks:
  1. Write program with various heap operations
  2. Visualize heap layout with GEF
  3. Trigger different bin usage
  4. Observe consolidation
  5. Create controlled heap state
  ```

- **Lab 9.2: UAF Exploitation**
  ```
  Provided: Vulnerable program with UAF
  Tasks:
  1. Trigger the UAF condition
  2. Craft heap layout for exploitation
  3. Gain arbitrary read/write
  4. Escalate to code execution
  ```

### Evening Challenge (2 hours)
- **Challenge 9: "Heap Horror"**
  - Provided: Binary with heap vulnerability
  - Goal: Exploit to get shell
  - Tools: Your choice
  - Hints: Type of vulnerability mentioned only
  - Expected time: 2-3 hours

### Resources
- "Understanding glibc malloc" article
- Heap exploitation techniques database
- GEF heap commands guide

---

## Day 10: Firmware Extraction & Analysis
**Hand-Holding Level: 60%**

### Morning Theory (3-4 hours)
- **Firmware Formats**
  - Raw binary
  - Intel HEX, Motorola S-record
  - UF2, BIN, ELF for embedded
  - Compressed/encrypted firmware
  
- **Extraction Techniques**
  - UART/Serial dumping
  - JTAG/SWD extraction
  - Flash chip reading (SPI, I2C)
  - OTA/Update mechanisms
  - Binwalk for filesystem extraction
  
- **Filesystem Analysis**
  - SquashFS, JFFS2, YAFFS
  - Cramfs, UBIFS
  - Extracting and modifying
  - Repacking firmware

### Afternoon Coding (3-4 hours)
- **Lab 10.1: Firmware Extraction**
  ```
  Provided: Router firmware image
  Tasks:
  1. Use binwalk to analyze
  2. Extract filesystem
  3. Identify key binaries
  4. Find web interface files
  5. Locate configuration files
  6. Search for hardcoded credentials
  ```

- **Lab 10.2: ESP32 Firmware Dump**
  ```
  Tasks (if hardware available):
  1. Connect to ESP32 via serial
  2. Dump firmware using esptool
  3. Analyze partition table
  4. Extract application binary
  5. Open in Ghidra (Xtensa processor)
  
  Alternative: Use provided firmware dump
  ```

### Evening Challenge (2 hours)
- **Challenge 10: "IoT Backdoor"**
  - Provided: IoT device firmware
  - Goal: Find hardcoded backdoor credentials
  - Tools: Binwalk, Ghidra, strings, grep
  - Hints: Know the firmware structure
  - Expected time: 1.5-2 hours

### Resources
- Binwalk documentation
- Firmware analysis toolkit (FAT)
- Common IoT device architectures

---

## Day 11: Hardware Debugging & JTAG
**Hand-Holding Level: 55%**

### Morning Theory (3-4 hours)
- **Debug Interfaces**
  - JTAG protocol and signals (TDI, TDO, TCK, TMS)
  - SWD (Serial Wire Debug) for ARM
  - UART for bootloader access
  - Identifying debug pins
  
- **Hardware Tools**
  - ST-Link, J-Link usage
  - Bus Pirate for protocol analysis
  - Logic analyzers
  - Multimeter basics for pin identification
  
- **Debug Access Levels**
  - Debug locks and security fuses
  - Readout protection levels
  - Bypassing debug locks (techniques)

### Afternoon Coding (3-4 hours)
- **Lab 11.1: JTAG/SWD Debugging** (Hardware Required)
  ```
  Tasks:
  1. Identify SWD pins on STM32/similar board
  2. Connect ST-Link debugger
  3. Dump flash memory
  4. Set breakpoints in firmware
  5. Step through code
  6. Modify memory on-the-fly
  
  Alternative: OpenOCD with virtual target
  ```

- **Lab 11.2: UART Bootloader Access**
  ```
  Tasks:
  1. Identify UART pins (TX, RX, GND)
  2. Determine baud rate
  3. Access bootloader menu
  4. Dump memory via UART
  5. Upload modified firmware
  ```

### Evening Challenge (2 hours)
- **Challenge 11: "Locked Board"**
  - Scenario: Device with unknown debug interface
  - Goal: Identify pins and extract firmware
  - Tools: Logic analyzer, multimeter, datasheets
  - Hints: Pinout patterns provided
  - Expected time: 2-3 hours

### Resources
- JTAG/SWD protocol specifications
- OpenOCD documentation
- Pin identification guide

---

## Day 12: Cryptography & Side-Channel Attacks
**Hand-Holding Level: 50%**

### Morning Theory (4 hours)
- **Cryptography Fundamentals**
  - Symmetric: AES, DES, ChaCha20
  - Asymmetric: RSA, ECC
  - Hashing: SHA family, MD5
  - Common mistakes in implementation
  
- **Crypto Vulnerabilities**
  - Weak random number generation
  - ECB mode issues
  - Padding oracle attacks
  - Timing attacks
  - Poor key management
  
- **Side-Channel Attacks**
  - Power analysis (SPA, DPA)
  - Timing analysis
  - Electromagnetic analysis
  - Acoustic cryptanalysis
  - Cache timing attacks

### Afternoon Coding (4 hours)
- **Lab 12.1: Breaking Crypto**
  ```
  Provided: Various crypto implementations
  Tasks:
  1. Identify ECB mode - exploit pattern
  2. Timing attack on password comparison
  3. Break weak random number generator
  4. Padding oracle attack
  5. Extract key from poor implementation
  ```

- **Lab 12.2: Power Analysis Simulation**
  ```
  Tasks:
  1. Set up ChipWhisperer simulator
  2. Capture power traces during AES
  3. Perform simple power analysis
  4. Correlate power consumption with operations
  5. Extract key bytes
  
  Alternative: Software simulation with trace files
  ```

### Evening Challenge (2 hours)
- **Challenge 12: "Crypto Casino"**
  - Provided: Binary using weak crypto
  - Goal: Predict/forge authentication tokens
  - Tools: Your choice + crypto libraries
  - Hints: Type of crypto used revealed
  - Expected time: 2 hours

### Resources
- Cryptopals challenges (reference)
- ChipWhisperer tutorials
- Common crypto weaknesses database

---

## Day 13: Network Protocol Analysis
**Hand-Holding Level: 50%**

### Morning Theory (3 hours)
- **Protocol Fundamentals**
  - TCP/IP stack review
  - Application layer protocols
  - IoT protocols: MQTT, CoAP, Zigbee
  - Custom protocol reverse engineering
  
- **Traffic Analysis**
  - Wireshark deep dive
  - TLS/SSL interception
  - Protocol fuzzing basics
  - Man-in-the-middle attacks

- **Embedded Network Security**
  - Lack of encryption
  - Authentication bypass
  - Command injection via protocols
  - Firmware update security

### Afternoon Coding (4 hours)
- **Lab 13.1: Protocol Reverse Engineering**
  ```
  Provided: PCAP file of unknown protocol
  Tasks:
  1. Identify protocol structure
  2. Parse messages
  3. Find authentication mechanism
  4. Recreate client in Python
  5. Send crafted packets
  ```

- **Lab 13.2: MQTT Security Analysis**
  ```
  Tasks:
  1. Set up MQTT broker
  2. Analyze MQTT traffic
  3. Subscribe to all topics (#)
  4. Publish malicious messages
  5. Exploit lack of authentication
  6. Implement mitigation
  ```

### Evening Challenge (2 hours)
- **Challenge 13: "Smart Home Hack"**
  - Provided: Traffic capture from IoT device
  - Goal: Understand protocol and send unauthorized commands
  - Tools: Wireshark, Python, scapy
  - Hints: Protocol type mentioned
  - Expected time: 2 hours

### Resources
- Wireshark protocol analysis guide
- Scapy documentation
- IoT protocol specifications

---

## Day 14: Week 2 CTF & Integration
**Hand-Holding Level: 45%**

### Morning (2 hours)
- Week 2 concept review
- Independent study time
- Tool experimentation

### All-Day CTF (6-8 hours)
- **Intermediate CTF: "Breaking Barriers"**
  - 12 challenges:
    1. ROP exploitation (2 challenges)
    2. Heap exploitation (2 challenges)
    3. Firmware analysis (2 challenges)
    4. Hardware debugging (1 challenge)
    5. Cryptography (2 challenges)
    6. Network protocols (2 challenges)
    7. Mixed/integration (1 challenge)
  
- **Difficulty**: Intermediate
- **Hints**: Limited, available after 1 hour
- **Writeups**: Self-written required

### Evening (2 hours)
- Write detailed writeups
- Identify weak areas
- Plan Week 3 focus

---

# WEEK 3: Advanced Topics & Minimal Guidance

## Day 15: Advanced ARM Exploitation
**Hand-Holding Level: 35%**

### Morning Theory (3 hours)
- **ARM-Specific Exploitation**
  - ARM ROP gadgets
  - Cache and MMU exploitation
  - Thumb/ARM mode switching tricks
  - ARM shellcode development
  
- **Embedded OS Exploitation**
  - FreeRTOS internals
  - Zephyr OS security
  - Task scheduling exploitation
  - Memory protection bypasses

### Afternoon (5 hours)
- **Self-Directed Lab: ARM Exploitation**
  ```
  Provided: Multiple ARM binaries with vulnerabilities
  Goal: Exploit them using techniques learned
  
  No step-by-step guide - research and apply knowledge
  Resources: Documentation links only
  ```

### Evening Challenge (2 hours)
- **Challenge 15: "ARM Fortress"**
  - Provided: Hardened ARM binary
  - Goal: Find and exploit vulnerability
  - Hints: None for first 2 hours
  - Expected time: 3-4 hours

---

## Day 16: Real-Time OS Security
**Hand-Holding Level: 35%**

### Morning Theory (2-3 hours)
- **RTOS Concepts**
  - Task management
  - Inter-process communication
  - Memory management
  - Security models
  
- **Common RTOS Vulnerabilities**
  - Task priority manipulation
  - Queue overflow
  - Semaphore/mutex issues
  - Stack overflow in tasks

### All-Day Project (6-7 hours)
- **Project: RTOS Exploitation**
  ```
  Provided: FreeRTOS/Zephyr application
  Tasks:
  1. Set up development environment
  2. Analyze task structure
  3. Find vulnerability
  4. Develop exploit
  5. Test on hardware/emulator
  6. Document findings
  
  Minimal guidance - mostly self-directed
  ```

### Resources
- RTOS documentation
- Example vulnerabilities (CVE references)

---

## Day 17: Automotive & CAN Bus Security
**Hand-Holding Level: 30%**

### Morning Theory (2-3 hours)
- **Automotive Architectures**
  - ECU basics
  - CAN, LIN, FlexRay protocols
  - UDS diagnostic protocol
  - OBD-II interface
  
- **Attack Vectors**
  - CAN bus injection
  - Replay attacks
  - Fuzzing ECUs
  - Flash manipulation

### Afternoon Project (5-6 hours)
- **Self-Guided: CAN Bus Analysis**
  ```
  Setup: Virtual CAN interface or hardware CAN adapter
  Tasks:
  1. Capture CAN traffic
  2. Reverse engineer messages
  3. Identify critical commands
  4. Craft injection attacks
  5. Implement fuzzer
  6. Document protocol
  
  Research required - minimal examples given
  ```

### Evening Challenge (2 hours)
- **Challenge 17: "Car Hacking"**
  - Provided: CAN bus capture
  - Goal: Identify and exploit vulnerability
  - Expected time: 2-3 hours

---

## Day 18: Wireless & RF Security
**Hand-Holding Level: 30%**

### Morning Theory (2 hours)
- **Wireless Protocols**
  - Bluetooth/BLE
  - WiFi security (WPA2/3)
  - Zigbee, Z-Wave
  - LoRa/LoRaWAN
  - Sub-GHz protocols
  
- **RF Attack Techniques**
  - Replay attacks
  - Jamming
  - Protocol analysis with SDR
  - Bluetooth spoofing

### All-Day Project (7-8 hours)
- **Independent Research Project**
  ```
  Choose one:
  1. BLE device security analysis
  2. WiFi deauth and evil twin
  3. RF replay attack implementation
  4. SDR-based protocol reverse engineering
  
  Requirements:
  - Full setup from scratch
  - Documented methodology
  - Working proof-of-concept
  - Mitigation recommendations
  
  Very minimal guidance provided
  ```

---

## Day 19: Bootloader & Secure Boot
**Hand-Holding Level: 25%**

### Morning Theory (2 hours)
- **Boot Process Security**
  - Boot ROM
  - Bootloader stages
  - Secure boot mechanisms
  - Chain of trust
  - Verified boot (Android)
  
- **Attack Techniques**
  - Bootloader vulnerabilities
  - Secure boot bypass
  - Cold boot attacks
  - DMA attacks

### All-Day Challenge (8 hours)
- **Research Challenge: Break Secure Boot**
  ```
  Provided: Device with secure boot enabled
  Goal: Bypass or break the chain of trust
  
  Tasks:
  1. Understand the boot process
  2. Identify weak points
  3. Research known vulnerabilities
  4. Attempt bypass
  5. Document approach
  
  Completely self-directed
  Resources: Research papers and CVE database
  ```

---

## Day 20: Fuzzing & Automated Vulnerability Discovery
**Hand-Holding Level: 25%**

### Morning Theory (2 hours)
- **Fuzzing Concepts**
  - Mutation-based fuzzing
  - Generation-based fuzzing
  - Coverage-guided fuzzing
  - Symbolic execution
  
- **Tools**
  - AFL/AFL++
  - LibFuzzer
  - Honggfuzz
  - Radamsa

### All-Day Project (8 hours)
- **Build Your Own Fuzzer**
  ```
  Tasks:
  1. Choose target (embedded or desktop)
  2. Set up fuzzing environment
  3. Create harness
  4. Implement or configure fuzzer
  5. Run extended fuzzing campaign
  6. Analyze crashes
  7. Triage findings
  8. Write exploits for valid bugs
  
  Completely independent work
  Documentation and tools provided as references only
  ```

---

## Day 21: Week 3 Advanced CTF
**Hand-Holding Level: 20%**

### All-Day Advanced CTF (10+ hours)
- **Advanced CTF: "Security Expert Challenge"**
  - 15 challenges:
    1. Advanced ARM exploitation (3)
    2. RTOS vulnerabilities (2)
    3. Automotive/CAN (2)
    4. Wireless security (2)
    5. Bootloader attacks (2)
    6. 0-day finding (2)
    7. Multi-stage attack (2)
  
- **Difficulty**: Advanced
- **Hints**: Very limited, no step-by-step
- **Format**: Real-world scenarios
- **Documentation**: Required writeups for all

### Evening
- Comprehensive writeups
- Self-assessment
- Identify research topics for Week 4

---

# WEEK 4: Expert Level & Specialization

## Day 22: Advanced Reverse Engineering Techniques
**Hand-Holding Level: 15%**

### Research Topics (Self-Directed)
- **Anti-Reverse Engineering**
  - Anti-debugging techniques
  - Obfuscation methods
  - Packing/unpacking
  - VM-based protection
  - Defeating anti-RE measures
  
- **Advanced Analysis**
  - Binary diffing
  - Symbolic execution with angr
  - Dynamic binary instrumentation (DBI)
  - Frida for runtime manipulation

### All-Day Project
- **Independent Challenge: Protected Binary**
  ```
  Provided: Heavily obfuscated/protected binary
  Goal: Full analysis and exploit development
  
  No guidance - pure research and application
  Time: Unlimited
  ```

---

## Day 23: Exploit Development Automation
**Hand-Holding Level: 15%**

### Topics (Research-Based)
- **Automated Exploit Generation**
  - Symbolic execution for exploit gen
  - Constraint solving
  - Automatic ROP chain generation
  - Exploit reliability improvement
  
- **Tooling**
  - angr framework
  - Triton DBI framework
  - Manticore
  - Custom tool development

### Project
- **Build Automated Exploit Framework**
  ```
  Create tool that:
  1. Takes binary as input
  2. Finds vulnerabilities automatically
  3. Generates exploit
  4. Tests reliability
  5. Provides report
  
  Completely self-designed and implemented
  ```

---

## Day 24: Hardware Hacking Advanced
**Hand-Holding Level: 10%**

### Research Areas
- **Physical Attacks**
  - Glitching (voltage, clock)
  - Fault injection
  - Chip decapping
  - Side-channel attacks in practice
  
- **Advanced Extraction**
  - Reading flash chips directly
  - EEPROM extraction
  - Bypassing chip security

### Project
- **Choose Your Challenge**
  ```
  Options:
  1. Implement voltage glitching attack
  2. Build ChipWhisperer-based attack
  3. Bypass hardware security feature
  4. Extract firmware from protected device
  
  Full research and implementation required
  ```

---

## Day 25: Malware Analysis Basics
**Hand-Holding Level: 10%**

### Self-Study Topics
- **Static Malware Analysis**
  - Identifying packing
  - String analysis
  - API calls and behaviors
  
- **Dynamic Malware Analysis**
  - Sandboxing
  - Behavioral analysis
  - Network traffic analysis
  - Registry/file modifications
  
- **Embedded Malware**
  - IoT botnets (Mirai, etc.)
  - Firmware implants
  - Rootkits for embedded systems

### Challenge
- **Analyze Real Malware Samples**
  ```
  Provided: Collection of malware (in safe environment)
  Tasks:
  1. Set up analysis lab
  2. Static analysis
  3. Dynamic analysis
  4. Write indicators of compromise
  5. Develop detection signatures
  6. Create removal tool
  
  Fully independent
  ```

---

## Day 26-27: Specialization Project (Part 1 & 2)
**Hand-Holding Level: 5%**

### Choose Your Path
Pick one major project:

**Option A: IoT Device Complete Assessment**
```
Full security assessment of IoT device:
1. Firmware extraction
2. Binary analysis
3. Network protocol analysis
4. Hardware analysis
5. Vulnerability discovery
6. Exploit development
7. Full report with mitigations
```

**Option B: Embedded System from Scratch**
```
Build and secure embedded system:
1. Design hardware
2. Write firmware
3. Implement security features
4. Attempt to break your own system
5. Iterate and improve
6. Documentation
```

**Option C: Automotive Security Research**
```
Deep dive into vehicle security:
1. ECU firmware analysis
2. CAN bus protocol reverse engineering
3. Diagnostic protocol abuse
4. Vulnerability discovery
5. Exploit development
6. Research paper
```

**Option D: Custom Exploitation Framework**
```
Build comprehensive tool:
1. Binary analysis automation
2. Vulnerability detection
3. Exploit generation
4. Works for both embedded and desktop
5. Full documentation
6. Test suite
```

### Deliverables
- Working code/proof-of-concept
- Comprehensive documentation
- Presentation-ready materials
- Full technical writeup

---

## Day 28: OSINT, Web Security & Bug Bounty
**Hand-Holding Level: 5%**

### Morning: OSINT (Open Source Intelligence)
- **OSINT Fundamentals**
  - Information gathering techniques
  - Search engine dorking (Google, Shodan, Censys)
  - Social media reconnaissance
  - Domain/subdomain enumeration
  - Email harvesting
  - Metadata extraction
  
- **OSINT Tools**
  - theHarvester
  - Maltego
  - Recon-ng
  - Shodan
  - WHOIS/DNS enumeration
  - GitHub dorking

### Afternoon: Web Application Security
- **Common Web Vulnerabilities**
  - SQL Injection basics
  - Cross-Site Scripting (XSS)
  - Command injection
  - IDOR (Insecure Direct Object Reference)
  - SSRF (Server-Side Request Forgery)
  - XXE (XML External Entity)
  
- **Web Security Tools**
  - Burp Suite
  - SQLmap
  - OWASP ZAP
  - Directory bruteforcing (gobuster, ffuf)

### Evening: Bug Bounty & Responsible Disclosure
- **Bug Bounty Programs**
  - Finding programs (HackerOne, Bugcrowd, Intigriti)
  - Scope understanding
  - Report writing
  - Triage process
  
- **Responsible Disclosure**
  - Ethics and legality
  - CVE process
  - Working with vendors
  - Public disclosure timing

### Practical Exercise
- **Real-World Target Analysis**
  ```
  Choose a bug bounty program or open-source project:
  1. OSINT Phase:
     - Enumerate subdomains
     - Find exposed services (Shodan)
     - Gather employee info (LinkedIn)
     - Find leaked credentials (GitHub)
  
  2. Web Security Assessment:
     - Test for SQL injection
     - Check for XSS vulnerabilities
     - Test authorization (IDOR)
     - API security testing
  
  3. Report & Disclose:
     - Write professional report
     - Submit (if appropriate)
     - Document methodology
  
  Fully independent, real-world practice
  ```

---

## Day 29: Red Teaming & Final CTF
**Hand-Holding Level: 0%**

### Morning: Red Team Techniques (3-4 hours)
- **Red Team Methodology**
  - Reconnaissance (OSINT)
  - Initial access techniques
  - Lateral movement
  - Privilege escalation
  - Persistence mechanisms
  - Data exfiltration
  - Covering tracks
  
- **Red Team Tools & Tactics**
  - Phishing simulation
  - Social engineering basics
  - C2 frameworks (Metasploit, Cobalt Strike concepts)
  - Living off the land (LOLBins)
  - Evasion techniques
  
- **Practical Exercise: Mini Red Team Engagement**
  ```
  Scenario: Compromised IoT device → Network pivot → Data extraction
  
  Tasks:
  1. Exploit embedded device (Week 1-3 skills)
  2. Use device as pivot point
  3. Enumerate internal network
  4. Escalate privileges
  5. Exfiltrate sensitive data
  6. Clean logs
  7. Write engagement report
  
  Time: 3-4 hours
  ```

### Afternoon/Evening: Ultimate Challenge CTF (8-10 hours)
- **Expert CTF: "Cyber Gauntlet"**
  - 25+ challenges covering ALL topics:
    - Binary exploitation (5)
    - Reverse engineering (4)
    - Embedded/IoT (4)
    - Web security (3)
    - Cryptography (2)
    - Network/protocols (2)
    - OSINT/reconnaissance (2)
    - Red team scenarios (3)
  
- **Multi-stage attack chains**
  - OSINT → Web exploit → Binary exploit → Root
  - Embedded device → Network pivot → Privilege escalation
  
- **Difficulty**: Expert to very hard
- **Format**: Competition-style
- **Scoring**: Quality + speed
- **Writeups**: Mandatory for all attempts
- **No hints available**

---

## Day 30: Capstone Presentation & Future Path
**Hand-Holding Level: 0%**

### Morning: Capstone Presentation
- Present specialization project
- Demonstrate technical skills
- Discuss challenges overcome
- Show learnings

### Afternoon: Course Review
- Review all major topics
- Self-assessment across areas
- Identify strengths and weaknesses

### Evening: Future Planning
- **Career Paths Discussion**
  - Security researcher
  - Penetration tester
  - Embedded security engineer
  - Reverse engineer
  - Bug bounty hunter
  
- **Continuing Education**
  - Advanced certifications (OSCP, OSCE, etc.)
  - Research areas
  - Open-source contribution
  - CTF participation
  
- **Resource Compilation**
  - Books to read
  - Papers to study
  - Communities to join
  - Tools to master

---

## Appendix A: Daily Time Commitment

**Week 1**: 8-10 hours/day
**Week 2**: 8-10 hours/day  
**Week 3**: 10-12 hours/day
**Week 4**: 10-14 hours/day

**Total**: ~280-320 hours over 30 days

---

## Appendix B: Hardware Shopping List (Optional)

**Essential (~$100-150)**
- Arduino Uno or Nano: $20-30
- ESP32 DevKit: $10-15
- USB-to-Serial adapter: $5-10
- Breadboard and jumper wires: $10
- Basic multimeter: $15-25
- RTL-SDR dongle: $25-35

**Recommended (~$200-300 additional)**
- ST-Link V2 debugger: $20-30
- Logic analyzer (8-channel): $10-20
- STM32 development board: $15-25
- CAN bus adapter: $30-50
- HackRF One or similar SDR: $100-300
- Raspberry Pi 4: $50-75

**Advanced (~$500+ additional)**
- ChipWhisperer Lite: $300
- Proper logic analyzer (16+ channels): $100+
- Oscilloscope: $400+
- Hot air station for rework: $50-100

---

## Appendix C: Software & Tools List

### Essential (Free)
- Ghidra
- GDB with GEF/PEDA
- Radare2/Cutter
- Python 3 + pwntools
- QEMU
- Wireshark
- Binwalk
- Arduino IDE/PlatformIO
- Git
- Docker
- Burp Suite Community
- IDA Free
- HxD or similar hex editor
- Virtual machines (VirtualBox/VMware)

### Recommended (Free/Open Source)
- angr
- Frida
- Triton
- ROPgadget
- AFL++
- Volatility
- OpenOCD
- GNU Radio
- Inspectrum
- Universal Radio Hacker
- can-utils
- Burp Suite Community
- OWASP ZAP
- SQLmap
- theHarvester
- Recon-ng
- Maltego Community
- Gobuster/ffuf
- Nikto

### Commercial (Optional)
- IDA Pro ($$$)
- Binary Ninja ($$)
- Hopper ($)

---

## Appendix D: Learning Resources

### Books
- "The Art of Exploitation" by Jon Erickson
- "Practical Reverse Engineering" by Bruce Dang et al.
- "The Shellcoder's Handbook" by Chris Anley et al.
- "Practical IoT Hacking" by Fotios Chantzis et al.
- "The Car Hacker's Handbook" by Craig Smith
- "Hacking: The Art of Exploitation" by Jon Erickson

### Online Resources
- Exploit Education challenges
- PicoCTF (archived challenges)
- Microcorruption (embedded CTF)
- Cryptopals
- ROP Emporium
- Azeria Labs (ARM assembly)
- LiveOverflow YouTube channel

### Papers & References
- Phrack Magazine archives
- PoC||GTFO
- USENIX Security papers
- IEEE S&P papers
- BlackHat/DEF CON presentation archives

---

## Appendix E: Assessment Rubric

### Week 1 (Foundations)
- Tool proficiency: 25%
- Concept understanding: 35%
- Challenge completion: 25%
- Documentation quality: 15%

### Week 2 (Intermediate)
- Advanced techniques: 30%
- Independent problem-solving: 30%
- Challenge completion: 25%
- Code quality: 15%

### Week 3 (Advanced)
- Research skills: 35%
- Original approaches: 30%
- Project complexity: 20%
- Documentation: 15%

### Week 4 (Expert)
- Specialization depth: 40%
- Innovation: 25%
- Practical application: 20%
- Presentation: 15%

---

## Appendix F: Common Pitfalls & Tips

### Week 1
- Don't skip assembly practice - foundation is critical
- Take notes in Ghidra - build the habit early
- Master GDB before moving on
- Understand the theory before challenges

### Week 2
- Don't rely on automation without understanding
- Practice manual exploitation before scripting
- Hardware labs require patience
- Network captures need careful analysis

### Week 3
- Research is key - Google is your friend
- Read source code of tools you use
- Don't give up on challenges too early
- Collaboration with others can help

### Week 4
- Focus on depth in your specialization
- Real-world targets require ethics and care
- Document everything for your portfolio
- Network with the security community

---

## Appendix G: AI Agent Integration

### Agent Role
The AI agent should:
- Answer questions when stuck (but encourage research first)
- Provide hints progressively
- Review code and exploits
- Suggest resources
- Explain complex concepts
- Debug issues
- Grade challenges (where applicable)

### Agent Limitations
- Should not give full solutions immediately
- Must encourage independent thinking
- Reduces help as weeks progress
- Can refuse to help if not enough effort shown

### Interaction Guidelines
- Ask specific questions
- Show what you've tried
- Provide error messages
- Share your analysis
- Request specific help areas

---

## Final Notes

This bootcamp is intensive and demanding. It requires:
- **Commitment**: 8-14 hours daily
- **Persistence**: Challenges will be frustrating
- **Curiosity**: Constant learning and research
- **Ethics**: Always practice responsible disclosure
- **Community**: Engage with others learning

By the end of 30 days, you should be capable of:
✅ Reverse engineering complex binaries
✅ Exploiting various vulnerability classes
✅ Analyzing embedded firmware
✅ Hardware-level debugging
✅ Network protocol analysis
✅ Automating security tasks
✅ Independent security research
✅ Contributing to the security community

**Remember**: Security is a journey, not a destination. This bootcamp is just the beginning.

Good luck! 🔒🔓

---

*Course Version: 1.0*
*Last Updated: November 2025*
