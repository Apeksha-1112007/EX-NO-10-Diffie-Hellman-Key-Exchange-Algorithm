# EX-NO-10-Diffie-Hellman-Key-Exchange-Algorithm

## AIM:
To Implement Diffie Hellman Key Exchange Algorithm 

## Algorithm:

1. Diffie-Hellman Key Exchange is used for securely sharing a secret key between two parties over an insecure channel.

2. Initialization: Agree on a large prime number \( p \) and a primitive root \( g \) modulo \( p \) (both are public values).

3. Key Exchange Process: 
   - Each party selects a private key and calculates their public key using the formula \( g^{\text{private key}} \mod p \).
   - Each party then shares their public key with the other.

4. Secret Key Computation: 
   - Each party computes the shared secret key using the received public key and their own private key.

5. Security: The difficulty of computing discrete logarithms ensures that the shared key remains secure even if public values are intercepted.

## Program:
```

#include <stdio.h>

// Function to calculate (base^exp) % mod
int power(int base, int exp, int mod)
{
    int result = 1;

    for (int i = 0; i < exp; i++)
    {
        result = (result * base) % mod;
    }

    return result;
}

int main()
{
    int p, g;
    int privateA, privateB;
    int publicA, publicB;
    int keyA, keyB;

    // Public values
    printf("Enter prime number (p): ");
    scanf("%d", &p);

    printf("Enter primitive root (g): ");
    scanf("%d", &g);

    // Private keys
    printf("Enter private key of Apeksha: ");
    scanf("%d", &privateA);

    printf("Enter private key of Bob: ");
    scanf("%d", &privateB);

    // Calculate public keys
    publicA = power(g, privateA, p);
    publicB = power(g, privateB, p);

    // Calculate shared secret keys
    keyA = power(publicB, privateA, p);
    keyB = power(publicA, privateB, p);

    // Display results
    printf("\nApeksha's Public Key: %d", publicA);
    printf("\nBob's Public Key: %d", publicB);

    printf("\n\nApeksha's Shared Secret Key: %d", keyA);
    printf("\nBob's Shared Secret Key: %d", keyB);

    if (keyA == keyB)
        printf("\n\nKey Exchange Successful!");
    else
        printf("\n\nKey Exchange Failed!");

    return 0;
}
```


## Output:
<img width="1521" height="735" alt="image" src="https://github.com/user-attachments/assets/66790eb6-5dad-4eae-a8df-ff706a7faaab" />



## Result:

  The program is executed successfully

