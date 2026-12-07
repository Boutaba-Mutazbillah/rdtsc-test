# pbms (pulses behavioral metric software)

a simple x86 (32-bit) timing side-channel test that measures cpu execution time using `RDTSC`. by capturing a 28-cycle difference, it shows a clear l1 data cache hit at the hardware level.

---

## overview

pbms is a hardware-level test showing how a timing side-channel works on x86 (32-bit). the goal is to show that we can tell where data sits inside the cpu just by measuring how many clock cycles an operation takes, without relying on software bugs or os hooks.

## how timing side-channels work

timing side-channels use the physical speed gap between different types of memory:

- **internal cpu cache:** on-chip memory (l1, l2, l3) that usually responds in under 50 clock cycles.
- **main ram:** external memory that takes hundreds of clock cycles because of bus delay.

pbms checks this gap by reading the cpu time-stamp counter (`RDTSC`) before and after a memory write to tell if it hit the cache or went to ram.

---

## how the assembly code runs

the code running at `00401000` (assembled with nasm) works in five simple steps:

- pads the start with four `NOP` instructions for alignment.
- saves the stack pointer using `MOV ECX, ESP`.
- reads the starting cycle count with `RDTSC` into `EAX` and `ESI`.
- writes to the stack with `MOV dword ptr [ECX], EAX`, then runs `RDTSC` a second time.
- subtracts `ESI` from `EAX` using `SUB EAX, ESI` to get the elapsed cycles in `EBX`.

---

## the 28 cycles result

setting a hardware breakpoint at `00401010` in `x32dbg` shows **28 clock cycles** (`0x1C`) in the registers panel.

this 28-cycle result confirms a direct **l1 data cache hit**, showing the stack write happened inside the processor's fastest internal cache mapped by `ESP`. if the address was not cached and had to go to main ram, the count would jump to around **200 to 300+ clock cycles**.

---

## real-world hardware hurdles

running this outside a debugger brings two hardware behaviors to deal with:

1. **out-of-order execution:** modern cpus reorder instructions on the fly and can move `RDTSC` blocks around. instructions like `LFENCE` are needed to keep the execution order strict.
2. **hardware pre-fetching:** cpus automatically load predicted memory lines into cache ahead of time. to measure raw ram speed, instructions like `CLFLUSH` are needed to clear those cache lines first.

## walkthrough

step-by-step screenshots of the test running inside x32dbg:

### one writing the assembly code
<img width="1680" height="1050" alt="1" src="https://github.com/user-attachments/assets/12c26224-82aa-429a-bfaf-21413f9db14c" />

*Writing the initial assembly logic.*

### two opening the project folder
<img width="1680" height="1020" alt="2" src="https://github.com/user-attachments/assets/49d2fc99-e41e-4d8a-bb8d-73f69f93a6fa" />

*Locating the source files.*

### three disassembling the object file
<img width="1680" height="1020" alt="3" src="https://github.com/user-attachments/assets/ece20239-3c43-43bc-90fc-c26f3ea2a2f2" />

*Compiling using NASM tool.*

### four linking the executable
<img width="1680" height="1020" alt="4" src="https://github.com/user-attachments/assets/31b0a216-048b-442d-a08d-239a4fce63fe" />

*Generating executable using GCC tool.*

### five loading the binary in x32dbg
<img width="1680" height="1020" alt="5" src="https://github.com/user-attachments/assets/c951328b-5365-4add-afc1-da4a2f5535db" />

*Opening the program for analysis.*

### six hitting the system breakpoint
<img width="1680" height="1020" alt="6" src="https://github.com/user-attachments/assets/9954c027-1935-458a-85cf-57ad779e2e3d" />

*Debugger loading standard library modules.*

###  seven checking initial registers
<img width="1680" height="1020" alt="7" src="https://github.com/user-attachments/assets/beec6731-8830-4519-9b98-ab838218b36f" />

*Inspecting registers layout before modification.*

###  eight checking the stack
<img width="1680" height="1020" alt="8" src="https://github.com/user-attachments/assets/bd67fbfc-9b44-4515-98b6-961771629225" />

*Monitoring memory stack framework initialization.*

###  nine viewing module symbols
<img width="1680" height="892" alt="9" src="https://github.com/user-attachments/assets/c9abee98-dd83-4d0b-becc-1b09cccd6f16" />

*Extracting module execution entry addresses.*

###  ten finding the entry point address
<img width="1680" height="892" alt="10" src="https://github.com/user-attachments/assets/05517bf3-2c18-4160-8413-e458449e8e48" />

*Pinpointing core program target code.*

###  eleven jumping to the assembly code
<img width="1680" height="1020" alt="11" src="https://github.com/user-attachments/assets/4ecf4a3b-ab71-4875-a7b2-7791bd81253d" />

*Navigating to base memory instruction.*

###  twelve viewing the instructions in memory
<img width="1680" height="1020" alt="12" src="https://github.com/user-attachments/assets/267cae69-197b-4b0d-af7c-cebac3d06e26" />

*Inspecting raw code layout.*

###  thirteen setting a breakpoint on sub
<img width="1680" height="1020" alt="13" src="https://github.com/user-attachments/assets/e7725ecd-aef4-45f2-a7a2-072fb33d5aa9" />

*Setting breakpoint at sub instruction.*

### fourteen running until the breakpoint hits
<img width="1680" height="1020" alt="14" src="https://github.com/user-attachments/assets/128fb514-2178-4b3e-8880-928170c69e16" />

*Executing code until breakpoint triggers.*

### fifteen checking the cycle count in eax
<img width="1680" height="1020" alt="15" src="https://github.com/user-attachments/assets/75ce6280-e183-486e-b1a3-59f120a362d7" />

*Opening register modification hex window.*

### sixteen confirming the 28 cycles result
<img width="1680" height="1020" alt="16" src="https://github.com/user-attachments/assets/06bde459-3d7a-4e82-99c7-e14e7e4b6405" />

*Confirming precise 28 cycles result.*
