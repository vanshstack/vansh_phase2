# ARMssembly1
---
## Solution : 
- The problem presented a file called chall_1.S
- It contained assembly code, given that there was a main.c function called in the code
- I decided to use an online assembly to C code coverter to convert the code
- This made the code much more readable ->
`#include <stdio.h>
#include <stdlib.h>

int func(int input) {
    int a = input;
    int b = 68;
    int c = 2;
    int d = 3;

    int temp = b << c;
    temp = temp / d;
    temp = temp - a;

    return temp;
}

int main(int argc, char *argv[]) {
    int val = atoi(argv[1]);
    int result = func(val);

    if (result == 0) {
        puts("You win!");
    } else {
        puts("You Lose :(");
    }

    return 0;
}`

- From the code, we can trace the win condition which ties to the variable `result` equivalent to func(val)
- tracing back to func(val)
- temp = 68 << 2 (= 272)
- temp = 272 / 3 (= 90)
- temp = 90 - a (This value is returned)
- we get win condition if temp = 0, meaning a = 90
- trying input a = 90 would give us the answer
- the flag format specifies that the "value" of the argument for the win condition should be in hex (without the 0x)
- it is also mentioned that the hex is in format of 32 bits, meaning 4 bytes or 8 digit padding
- This gives the flag picoCTF{0000005a}

## Reference : 
- https://www.youtube.com/watch?v=1d-6Hv1c39c

## Flag : 
- Flag was "picoCTF{0000005a}"