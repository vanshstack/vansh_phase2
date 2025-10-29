# vault-door-3
---
## Solution : 
- The challenge presented me with a VaultDoor3.java
- I used online (Java-> C) Code coverter to get a .c file
- The below is the C code I got 
`#include <stdio.h>
#include <string.h>
#include <stdbool.h>

bool checkPassword(const char *password) {
    if (strlen(password) != 32) {
        return false;
    }
    char buffer[33]; // +1 for null terminator
    int i;

    for (i = 0; i < 8; i++) {
        buffer[i] = password[i];
    }
    for (; i < 16; i++) {
        buffer[i] = password[23 - i];
    }
    for (; i < 32; i += 2) {
        buffer[i] = password[46 - i];
    }
    for (i = 31; i >= 17; i -= 2) {
        buffer[i] = password[i];
    }
    buffer[32] = '\0';

    return strcmp(buffer, "jU5t_a_sna_3lpm18gb41_u_4_mfr340") == 0;
}

int main() {
    char userInput[100];
    printf("Enter vault password: ");
    scanf("%99s", userInput);

    // Extract substring between "picoCTF{" and the last character '}'
    const char *prefix = "picoCTF{";
    size_t prefix_len = strlen(prefix);
    size_t input_len = strlen(userInput);

    if (input_len <= prefix_len + 1) {
        printf("Access denied!\n");
        return 0;
    }

    char input[100];
    size_t sub_len = input_len - prefix_len - 1;
    strncpy(input, userInput + prefix_len, sub_len);
    input[sub_len] = '\0';

    if (checkPassword(input)) {
        printf("Access granted.\n");
    } else {
        printf("Access denied!\n");
    }

    return 0;
}`

- From the code, it is pretty evident that access is granted when buffer = "jU5t_a_sna_3lpm18gb41_u_4_mfr340"
- Also, buffer is the string extracted between strings "picoCTF{" and "}"
- Analyzing how buffer is built up,
- Loop 1 : forward, 0->7 (step=1)
- Loop 2 : backward, 15->8 (step=1)
- Loop 3 : backward, 30->16 (step=-2)
- Loop 4 : backward, 31->17 (step=-2)
- Basically, input -> (function) -> jU5t_a_sna_3lpm18gb41_u_4_mfr340
- Tracing back function loop by loop : 
- Loop 1 : jU5t_a_s
- Loop 2 : 1mpl3_an
- Loop 3 : 4rm4u1b8 (index 16, 18, . . . 30)
- Loop 4 : 03f___4g (index 31, 29, . . . 17)
- Combining the above 4, **(done via hand on paper)**
  <img width="640" height="86" alt="Screenshot 2025-10-29 234808" src="https://github.com/user-attachments/assets/e5cf716e-b0b8-41a2-9d6e-2ebd7337a998" />

- => picoCTF{jU5t_a_s1mpl3_an4gr4m_4_u_1fb380}

## Reference : 
- No reference was used for this

## Flag : 
- Flag was "picoCTF{jU5t_a_s1mpl3_an4gr4m_4_u_1fb380}"
