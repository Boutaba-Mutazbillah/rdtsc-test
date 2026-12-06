# PBMS (Pulses Behavioral Metric Software)

A dynamic x86 (32-bit) timing side-channel tool that measures CPU execution latency via `RDTSC`. By capturing a 28-cycle delta, it demonstrates a measurable L1 Data Cache hit at the hardware level.

---

## 1. Project Overview & Objective

**PBMS (Pulses Behavioral Metric Software)** is a hardware-level experiment demonstrating a **Timing Side-Channel** on the **x86 (32-bit)** architecture.

It aims to show that internal CPU storage states can be inferred by measuring execution latency in clock cycles, independent of software bugs or OS hooks.

## 2. Understanding the Attack Vector: Timing Side-Channels

Timing side-channels exploit the physical latency gaps between hardware memory tiers:

### Memory Subsystems Delay Metrics:
* **Internal CPU Cache Memory:** On-die storage (L1, L2, L3) with execution speeds typically under 50 clock cycles.
* **Main Random Access Memory (RAM):** External memory requiring hundreds of clock cycles due to bus latency.

**PBMS** measures this variance using the CPU's Time-Stamp Counter (`RDTSC`) before and after memory operations to distinguish between cache hits and RAM access.

---

## 3. Structural Analysis of the Injected Assembly Code

The assembly code running at `00401000` (compiled with **NASM**) executes in five concise phases:

* **Phase 1 (Padding):** Uses four `NOP` instructions for pipeline alignment.
* **Phase 2 (Stack Target):** `MOV ECX, ESP` caches the stack pointer.
* **Phase 3 (Initial Stamp):** `RDTSC` captures the initial 64-bit cycle count into `EAX` and `ESI`.
* **Phase 4 (Memory Write):** `MOV dword ptr [ECX], EAX` writes to the stack, followed by a second `RDTSC` call.
* **Phase 5 (Delta Extraction):** `SUB EAX, ESI` computes the elapsed cycles, stored in `EBX`.
---

## 4. Physical Interpretation and Analysis of the Captured Metric

Setting a hardware breakpoint at `00401010` in `x32dbg` shows the final delta in the registers panel:

* **Captured Output Value:** **28 Clock Cycles** (`0x1C`).

### Technical Diagnosis of the Delta:
This 28-cycle delta indicates a direct **L1 Data Cache Hit**, confirming the memory write occurred inside the processor's fastest internal cache mapped by `ESP`.

If the target address had been un-cached and routed to main RAM, the cycle count would have jumped to roughly **200 to 300+ clock cycles**.

---

## 5. Software Challenges in Modern Production Environments

Running this technique outside an isolated debugger introduces two hardware-level challenges:

1. **Out-of-Order Execution:** Modern CPUs execute instructions speculatively and can reorder `RDTSC` blocks. Serialization instructions like `LFENCE` are required to enforce strict execution order.
2. **Hardware Pre-fetching:** CPUs automatically pre-load predicted memory lines into cache. Measuring raw RAM latency requires explicit cache-flushing instructions like `CLFLUSH` to invalidate target cache lines first.

## 6. Experimental Visual Walkthrough & Screenshots

Step-by-step documentation of the execution profile captured during debugging:

### Step 1: Writing the Assembly Source Code
<img width="1680" height="1050" alt="1" src="https://github.com/user-attachments/assets/12c26224-82aa-429a-bfaf-21413f9db14c" />

*Writing the initial assembly logic.*

### Step 2: Navigating Project Workspace Directory
<img width="1680" height="1020" alt="2" src="https://github.com/user-attachments/assets/49d2fc99-e41e-4d8a-bb8d-73f69f93a6fa" />

*Locating the source files.*

### Step 3: Verification of Object Binary Compilation
<img width="1680" height="1020" alt="3" src="https://github.com/user-attachments/assets/ece20239-3c43-43bc-90fc-c26f3ea2a2f2" />

*Compiling using NASM tool.*

### Step 4: Linking Object to Standalone Executable
<img width="1680" height="1020" alt="4" src="https://github.com/user-attachments/assets/31b0a216-048b-442d-a08d-239a4fce63fe" />

*Generating executable using GCC tool.*

### Step 5: Loading Binary inside x32dbg Debugger
<img width="1680" height="1020" alt="5" src="https://github.com/user-attachments/assets/c951328b-5365-4add-afc1-da4a2f5535db" />

*Opening the program for analysis.*

### Step 6: Analyzing Thread Entry Breakpoint State
<img width="1680" height="1020" alt="6" src="https://github.com/user-attachments/assets/9954c027-1935-458a-85cf-57ad779e2e3d" />

*Debugger loading standard library modules.*

### Step 7: Checking Preliminary Processor Register Matrix
<img width="1680" height="1020" alt="7" src="https://github.com/user-attachments/assets/beec6731-8830-4519-9b98-ab838218b36f" />

*Inspecting registers layout before modification.*

### Step 8: Verifying Thread Call Stack Boundaries
<img width="1680" height="1020" alt="8" src="https://github.com/user-attachments/assets/bd67fbfc-9b44-4515-98b6-961771629225" />

*Monitoring memory stack framework initialization.*

### Step 9: Mapping Binary Export Symbols Table
<img width="1680" height="892" alt="9" src="https://github.com/user-attachments/assets/c9abee98-dd83-4d0b-becc-1b09cccd6f16" />

*Extracting module execution entry addresses.*

### Step 10: Identifying Application Entry Point Address
<img width="1680" height="892" alt="10" src="https://github.com/user-attachments/assets/05517bf3-2c18-4160-8413-e458449e8e48" />

*Pinpointing core program target code.*

### Step 11: Jumping to Assembly Injected Code
<img width="1680" height="1020" alt="11" src="https://github.com/user-attachments/assets/4ecf4a3b-ab71-4875-a7b2-7791bd81253d" />

*Navigating to base memory instruction.*

### Step 12: Locating Injected Instructions in Memory
<img width="1680" height="1020" alt="12" src="https://github.com/user-attachments/assets/267cae69-197b-4b0d-af7c-cebac3d06e26" />

*Inspecting raw code layout.*

### Step 13: Deploying Hardware Breakpoint on Code
<img width="1680" height="1020" alt="13" src="https://github.com/user-attachments/assets/e7725ecd-aef4-45f2-a7a2-072fb33d5aa9" />

*Setting breakpoint at sub instruction.*

### Step 14: Running Payload and Freezing Execution
<img width="1680" height="1020" alt="14" src="https://github.com/user-attachments/assets/128fb514-2178-4b3e-8880-928170c69e16" />

*Executing code until breakpoint triggers.*

### Step 15: Evaluating Clock Ticks via EAX
<img width="1680" height="1020" alt="15" src="https://github.com/user-attachments/assets/75ce6280-e183-486e-b1a3-59f120a362d7" />

*Opening register modification hex window.*

### Step 16: Verifying L1 Cache Hit Metric
<img width="1680" height="1020" alt="16" src="https://github.com/user-attachments/assets/06bde459-3d7a-4e82-99c7-e14e7e4b6405" />

*Confirming precise 28 cycles result.*
