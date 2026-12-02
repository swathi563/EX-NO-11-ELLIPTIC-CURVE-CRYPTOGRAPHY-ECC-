# EX-NO-11-ELLIPTIC-CURVE-CRYPTOGRAPHY-ECC

## Aim:
To Implement ELLIPTIC CURVE CRYPTOGRAPHY(ECC)


## ALGORITHM:

1. Elliptic Curve Cryptography (ECC) is a public-key cryptography technique based on the algebraic structure of elliptic curves over finite fields.

2. Initialization:
   - Select an elliptic curve equation \( y^2 = x^3 + ax + b \) with parameters \( a \) and \( b \), along with a large prime \( p \) (defining the finite field).
   - Choose a base point \( G \) on the curve, which will be used for generating public keys.

3. Key Generation:
   - Each party selects a private key \( d \) (a random integer).
   - Calculate the public key as \( Q = d \times G \) (using elliptic curve point multiplication).

4. Encryption and Decryption:
   - Encryption: The sender uses the recipient’s public key and the base point \( G \) to encode the message.
   - Decryption: The recipient uses their private key to decode the message and retrieve the original plaintext.

5. Security: ECC’s security relies on the Elliptic Curve Discrete Logarithm Problem (ECDLP), making it highly secure with shorter key lengths compared to traditional methods like RSA.

## Program:
```

#include <stdio.h>

#define P 17
#define A 2

typedef struct {
    int x, y;
    int infinity;
} Point;

Point add(Point p1, Point p2)
{
    Point r;
    int m, numerator, denominator;

    if (p1.infinity)
        return p2;

    if (p2.infinity)
        return p1;

    if (p1.x == p2.x && (p1.y + p2.y) % P == 0) {
        r.infinity = 1;
        return r;
    }

    if (p1.x == p2.x && p1.y == p2.y) {
        numerator = (3 * p1.x * p1.x + A) % P;
        denominator = (2 * p1.y) % P;
    } else {
        numerator = (p2.y - p1.y + P) % P;
        denominator = (p2.x - p1.x + P) % P;
    }

    int inverse = 0;

    for (int i = 1; i < P; i++) {
        if ((denominator * i) % P == 1) {
            inverse = i;
            break;
        }
    }

    if (inverse == 0) {
        r.infinity = 1;
        return r;
    }

    m = (numerator * inverse) % P;

    r.x = (m * m - p1.x - p2.x + 2 * P) % P;
    r.y = (m * (p1.x - r.x) - p1.y + 2 * P) % P;

    r.infinity = 0;

    return r;
}

Point multiply(int k, Point g)
{
    Point result;
    result.infinity = 1;

    while (k > 0) {
        if (k % 2 == 1)
            result = add(result, g);

        g = add(g, g);
        k = k / 2;
    }

    return result;
}

void display(Point p)
{
    if (p.infinity)
        printf("Point at Infinity\n");
    else
        printf("(%d, %d)\n", p.x, p.y);
}

int main()
{
    Point G = {5, 1, 0};

    int privateKey = 7;
    int recipientPrivate = 5;

    Point publicKey = multiply(privateKey, G);
    Point recipientPublic = multiply(recipientPrivate, G);

    Point sharedSecret = multiply(privateKey, recipientPublic);

    printf("ELLIPTIC CURVE CRYPTOGRAPHY\n");

    printf("\nBase Point: ");
    display(G);

    printf("\nPrivate Key: %d\n", privateKey);

    printf("Public Key: ");
    display(publicKey);

    printf("\nRecipient Private Key: %d\n", recipientPrivate);

    printf("Recipient Public Key: ");
    display(recipientPublic);

    printf("\nShared Secret: ");
    display(sharedSecret);

    return 0;
}
```

## Output:

ELLIPTIC CURVE CRYPTOGRAPHY

Base Point: (5, 1)

Private Key: 7
Public Key: (0, 6)

Recipient Private Key: 5
Recipient Public Key: (9, 16)

Shared Secret: (10, 11)





<img width="1037" height="448" alt="image" src="https://github.com/user-attachments/assets/97a095f7-0caa-426f-930c-2f572372b4b6" />


## Result:
The program is executed successfully

