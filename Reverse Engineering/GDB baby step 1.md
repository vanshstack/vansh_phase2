# GDB baby step 1
---
## Solution : 
- The challenge presented me with a debugger0_a file to be disassembled
- Running `strings debugger0_a | less` gives us quite a few insights into the file and its type
  <img width="448" height="281" alt="Screenshot 2025-10-29 195353" src="https://github.com/user-attachments/assets/86cc4efb-2521-4d81-b8db-1d816f9bea43" />
- there seem to be `.c` files present embedded in the file- `debugger0_a.c`, `crtstuff.c`
- After this, I ran `objdump -d -Mintel debugger0_a | less`
- In the challenge it was given that we have to find the contents of the eax register
- Since I had noticed that the file possibly contains a .c file, I thought that it'd also contain a main function
- I found a main function and there found a eax registry entry
    1138:       b8 42 63 08 00          mov    eax,0x86342
  <img width="750" height="227" alt="Screenshot 2025-10-29 200617" src="https://github.com/user-attachments/assets/3e41e93e-3188-48ab-89bb-74f0a36ef89a" />
- There I found that 0x86342 was moved to the eax registry and (and there were no other changes to the eax registry beyond this line of code)
- 0x86342 is a number in hexadeciaml format, the challenged required us to write the flag in format of picoCTF{flag}, where flag would be an integer
- converting 0x86342 to decimal, we get 549698
- Trying picoCTF{549698} gives us the flag.

## Reference : 
- https://www.youtube.com/watch?v=gh2RXE9BIN8

## Flag : 

- Flag was "picoCTF{549698}"
