# Ex-4 Rail-Fence-Program

# IMPLEMENTATION OF RAIL FENCE – ROW & COLUMN TRANSFORMATION TECHNIQUE

# AIM:

# To write a C program to implement the rail fence transposition technique.

# DESCRIPTION:

In the rail fence cipher, the plain text is written downwards and diagonally on successive "rails" of an imaginary fence, then moving up when we reach the bottom rail. When we reach the top rail, the message is written downwards again until the whole plaintext is written out. The message is then read off in rows.

# ALGORITHM:

STEP-1: Read the Plain text.
STEP-2: Arrange the plain text in row columnar matrix format.
STEP-3: Now read the keyword depending on the number of columns of the plain text.
STEP-4: Arrange the characters of the keyword in sorted order and the corresponding columns of the plain text.
STEP-5: Read the characters row wise or column wise in the former order to get the cipher text.

# PROGRAM

```
#include <stdio.h>
#include <string.h>
int main() {
 char text[100], rail[2][100];
 int i, j = 0, k = 0;
 printf("Enter plain text: ");
 scanf("%s", text);
 for (i = 0; i < strlen(text); i++) {
 rail[j][k++] = text[i];
 j = 1 -j;
 }
 printf("Cipher text: ");
 for (i = 0; i < 2; i++)
 for (j = 0; j < k; j++)
 if (rail[i][j] != '\0')
 printf("%c", rail[i][j]);
 return 0;
}
```

# OUTPUT

<img width="547" height="370" alt="Screenshot 2026-12-08 101210" src="https://github.com/user-attachments/assets/0902c829-8fa2-4688-bc06-684e48178837" />


# RESULT

The program is executed successfully
