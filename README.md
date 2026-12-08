# What I did

just a small 32-bit x86 assembly code i wrote to count cpu clock cycles with 

## What did this code do?

a simple test to determine the speed of ram (random access memory) was conducted because the main memory was slow i found its duration to be between approximately 300 and 500 cycles in my research. however, i tested the cache memory and got a result of only 28 cycles.

## Code review

the first thing i'll review in my code: i used nop to make the process smooth, warm up, and prepare the processor to start working.

secondly, i used the mov ecx, esp instruction to copy the stack top address without any other registers touching it.

i also started the time calculation with the rdtsc instruction, so the result was immediately placed in the eax register and then transferred to the esi register (mov esi, eax).

after that, i copied those bytes from the same register but placed them in the stack address [ecx] so that it wouldn't touch esi; that way, it wouldn't be affected because it already had something to touch.

then i rewrote the same rdtsc calculation command but subtracted the result from the esi register from the eax register.

then i loaded the result from eax and placed it in ebx so that the bytes wouldn't be mixed up in the registers and everything would stay in its place. then i reset the ecx and eax registers to delete any existing bytes and leave only the result, and another command to close is ret (or hlt in the code).

## How did you get the result?

when i compiled the code in notepad and opened it in x32dbg, the result appeared in the register we discussed earlier before resetting it and erasing the bytes. i set a breakpoint at address 00401010 and redirected the command cursor to the first one using ctrl+* to go back and perform the operation line by line. some operations started changing in the registers in front of me, and then the result i was looking for appeared in the eax register. i read it and found 0x1c, which in hexadecimal means 28, indicating that the operation was successful.

## my observation
another point i've made is that this code itself is ordinary code, and the processor is known to not accept kernel commands or sensitive commands that literally extract hardware information. in another project i tested it and added some deceptive elements, and it worked normally without any warnings. windows defender didn't detect or recognize the code this is the first point not the second. in another project i don't mean this but it was supposed to block or warn me but it did nothing. also the deception isn't in the number of lines but in the order of the commands because the order is very important.

## screenshots

these are the screenshots you see, covering the entire process from the first to the last stage, from compilation to running it on x32dbg, to tracking and displaying the result.

### Starting to write code
<img width="1680" height="1050" alt="1" src="https://github.com/user-attachments/assets/12c26224-82aa-429a-bfaf-21413f9db14c" />

this is the program's code but i've slightly modified it. the version in this image is not the original it's an older version. if you want to see it go to its dedicated file in the repository.

### Search for it inside Terminal
<img width="1680" height="1020" alt="2" src="https://github.com/user-attachments/assets/49d2fc99-e41e-4d8a-bb8d-73f69f93a6fa" />

we entered through terminal windows to search for it and find its path all stages from the first to the fifth are just the beginning of the search for it.

### Search for it inside Terminal 2
<img width="1680" height="1020" alt="3" src="https://github.com/user-attachments/assets/ece20239-3c43-43bc-90fc-c26f3ea2a2f2" />


### Here we are, finally we have found him and discovered his path.
<img width="1680" height="1020" alt="4" src="https://github.com/user-attachments/assets/31b0a216-048b-442d-a08d-239a4fce63fe" />


### we activated it within the program x32dbg
<img width="1680" height="1020" alt="5" src="https://github.com/user-attachments/assets/c951328b-5365-4add-afc1-da4a2f5535db" />


###  hitting the system breakpoint
<img width="1680" height="1020" alt="6" src="https://github.com/user-attachments/assets/9954c027-1935-458a-85cf-57ad779e2e3d" />



###  checking initial registers
<img width="1680" height="1020" alt="7" src="https://github.com/user-attachments/assets/beec6731-8830-4519-9b98-ab838218b36f" />


###  checking the stack
<img width="1680" height="1020" alt="8" src="https://github.com/user-attachments/assets/bd67fbfc-9b44-4515-98b6-961771629225" />


###   viewing module symbols
<img width="1680" height="892" alt="9" src="https://github.com/user-attachments/assets/c9abee98-dd83-4d0b-becc-1b09cccd6f16" />



###  finding the entry point address
<img width="1680" height="892" alt="10" src="https://github.com/user-attachments/assets/05517bf3-2c18-4160-8413-e458449e8e48" />



###   jumping to the assembly code
<img width="1680" height="1020" alt="11" src="https://github.com/user-attachments/assets/4ecf4a3b-ab71-4875-a7b2-7791bd81253d" />



###  viewing the instructions in memory
<img width="1680" height="1020" alt="12" src="https://github.com/user-attachments/assets/267cae69-197b-4b0d-af7c-cebac3d06e26" />



###  setting a breakpoint on sub
<img width="1680" height="1020" alt="13" src="https://github.com/user-attachments/assets/e7725ecd-aef4-45f2-a7a2-072fb33d5aa9" />



### running until the breakpoint hits
<img width="1680" height="1020" alt="14" src="https://github.com/user-attachments/assets/128fb514-2178-4b3e-8880-928170c69e16" />



###  checking the cycle count in eax
<img width="1680" height="1020" alt="15" src="https://github.com/user-attachments/assets/75ce6280-e183-486e-b1a3-59f120a362d7" />



###  confirming the 28 cycles result
<img width="1680" height="1020" alt="16" src="https://github.com/user-attachments/assets/06bde459-3d7a-4e82-99c7-e14e7e4b6405" />



