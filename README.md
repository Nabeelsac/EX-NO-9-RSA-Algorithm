# EX-NO-9-RSA-Algorithm

#include <stdio.h>

int gcd(int a, int b) {
    while (b != 0) {
        int temp = b;
        b = a % b;
        a = temp;
    }
    return a;
}

int modPower(int base, int exp, int mod) {
    int result = 1;
    while (exp > 0) {
        result = (result * base) % mod;
        exp--;
    }
    return result;
}

int main() {
    int p = 3, q = 11;
    int n = p * q;
    int phi = (p - 1) * (q - 1);
    int e, d = 1;
    int msg, cipher, decrypted;

    // Choose public key exponent
    for (e = 2; e < phi; e++) {
        if (gcd(e, phi) == 1)
            break;
    }

    // Calculate private key
    while ((d * e) % phi != 1)
        d++;

    printf("Public Key: (%d, %d)\n", e, n);
    printf("Private Key: (%d, %d)\n", d, n);

    printf("Enter message (0 to %d): ", n - 1);
    scanf("%d", &msg);

    if (msg < 0 || msg >= n) {
        printf("Invalid message!\n");
        return 1;
    }

    // Encryption
    cipher = modPower(msg, e, n);
    printf("Encrypted message: %d\n", cipher);

    // Decryption
    decrypted = modPower(cipher, d, n);
    printf("Decrypted message: %d\n", decrypted);

    return 0;
}
```



## Output:



<img width="837" height="236" alt="image" src="https://github.com/user-attachments/assets/5a6de299-3e91-46f9-9805-3be759c37ddb" />


## Result:


 The program is executed successfully.
