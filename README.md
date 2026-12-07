# pbms

a small x86 (32-bit) assembly test measuring cpu clock cycles using `rdtsc` to check if a memory write hits the l1 cache.

## idea

testing the speed difference between internal cpu cache and main ram at the hardware level using direct instructions without libraries.
- l1, l2, and l3 cache take under 50 cycles.
- main ram takes 200 to 300+ cycles.

## how it works

the code at `00401000` (built with nasm) does this:
1. adds four `nop` instructions for alignment.
2. saves the stack pointer (`mov ecx, esp`).
3. reads start cycles via `rdtsc` into `eax` and `esi`.
4. writes to the stack (`mov dword ptr [ecx], eax`) and calls `rdtsc` again.
5. subtracts `esi` from `eax` (`sub eax, esi`) for the cycle count.

## result (28 cycles)

setting a hardware breakpoint at `00401010` in `x32dbg` shows **28 clock cycles** (`0x1c`) in `eax`, confirming an l1 data cache hit.

## notes

- **out-of-order execution:** use `lfence` to keep instruction order strict.
- **hardware pre-fetching:** use `clflush` to test raw ram speed.

## screenshots

steps inside x32dbg can be followed from the original project files: writing code, compiling with nasm, linking with gcc, loading in x32dbg, hitting breakpoints, and checking register values in `eax`.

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
