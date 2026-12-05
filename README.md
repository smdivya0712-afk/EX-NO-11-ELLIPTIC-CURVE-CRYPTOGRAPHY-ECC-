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
#include <stdio.h>

typedef struct {
    long long x, y;
    int infinity;
} Point;

long long mod(long long n, long long p) {
    return (n % p + p) % p;
}

long long modInverse(long long a, long long p) {
    for (long long i = 1; i < p; i++)
        if (mod(a * i, p) == 1) return i;
    return -1;
}

Point add(Point P, Point Q, long long a, long long p) {
    Point R;
    long long l;

    if (P.infinity) return Q;
    if (Q.infinity) return P;

    if (P.x == Q.x && mod(P.y + Q.y, p) == 0)
        return (Point){0, 0, 1};

    if (P.x == Q.x && P.y == Q.y)
        l = mod((3 * P.x * P.x + a) * modInverse(2 * P.y, p), p);
    else
        l = mod((Q.y - P.y) * modInverse(Q.x - P.x, p), p);

    R.x = mod(l * l - P.x - Q.x, p);
    R.y = mod(l * (P.x - R.x) - P.y, p);
    R.infinity = 0;
    return R;
}

Point multiply(Point P, long long k, long long a, long long p) {
    Point R = {0, 0, 1};

    while (k > 0) {
        if (k % 2) R = add(R, P, a, p);
        P = add(P, P, a, p);
        k /= 2;
    }
    return R;
}

void printPoint(Point P) {
    if (P.infinity) printf("Point at infinity\n");
    else printf("(%lld, %lld)\n", P.x, P.y);
}

int main() {
    long long p, a, b, privateA, privateB;
    Point G, publicA, publicB, sharedA, sharedB;

    printf("Enter p: ");
    scanf("%lld", &p);

    printf("Enter a and b: ");
    scanf("%lld %lld", &a, &b);

    printf("Enter base point G (x y): ");
    scanf("%lld %lld", &G.x, &G.y);
    G.infinity = 0;

    printf("Enter Alice's private key: ");
    scanf("%lld", &privateA);

    printf("Enter Bob's private key: ");
    scanf("%lld", &privateB);

    publicA = multiply(G, privateA, a, p);
    publicB = multiply(G, privateB, a, p);

    printf("Alice's public key: ");
    printPoint(publicA);

    printf("Bob's public key: ");
    printPoint(publicB);

    sharedA = multiply(publicB, privateA, a, p);
    sharedB = multiply(publicA, privateB, a, p);

    printf("Shared secret computed by Alice: ");
    printPoint(sharedA);

    printf("Shared secret computed by Bob: ");
    printPoint(sharedB);

    if (sharedA.infinity == sharedB.infinity &&
        (sharedA.infinity || (sharedA.x == sharedB.x && sharedA.y == sharedB.y)))
        printf("Key exchange successful. Both shared secrets match!\n");
    else
        printf("Key exchange failed. Shared secrets do not match.\n");

    return 0;
}


## Output:

<img width="1218" height="572" alt="image" src="https://github.com/user-attachments/assets/2a9ab6b5-79a8-4dca-aa0b-e39e6f63f9be" />

## Result:
The program is executed successfully

