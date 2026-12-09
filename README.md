# EX-8-ADVANCED-ENCRYPTION-STANDARD ALGORITHM
# Aim:
To use Advanced Encryption Standard (AES) Algorithm for a practical application like URL Encryption.

# ALGORITHM:
AES is based on a design principle known as a substitution–permutation.
AES does not use a Feistel network like DES, it uses variant of Rijndael.
It has a fixed block size of 128 bits, and a key size of 128, 192, or 256 bits.
AES operates on a 4 × 4 column-major order array of bytes, termed the state
# PROGRAM:
```
#include <string.h>
int main()
{
AES_KEY key;
unsigned chartext[1 6] = "Hello World";
unsigned char output[1 6];
unsigned Char password[16] "123456789012345";
AFS_set_encrypt_key(password, 128, &key);
AES_encrypt(text, output, &key);
printf("Encrypted Text: ");
for(inti -O; i < 16; i++)
printf("%02X", output[i]);
return O;
}

# OUTPUT:
<img width="524" height="93" alt="Screenshot 2026-12-08 230814" src="https://github.com/user-attachments/assets/85b0a1f6-fd3d-4f14-91b7-2146260bed5e" />



# RESULT:
Thus, the AES encryption program was executed successfully

