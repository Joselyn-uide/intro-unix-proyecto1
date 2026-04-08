SECTION 2: Secure Password Management, KeePass and Information Theory
Made by Ashley Espinoza

**Manual entropy calculations**
Shannon's formula: H = L × log2(N), where L is the length and N is the size of the alphabet. 

**100-bit password verification:** xXsnQYFBLIO##;"H7

- Step 1. Length Identification
The password contains 17 characters.
L = 17

- Step 2. Alphabet Identification
The password includes uppercase letters (A–Z), lowercase letters (a–z), numbers (0–9), and special characters.
N ≈ 59

- Step 3. Formula Application
H = L × log₂(N)
H = 17 × log₂(59)
H = 17 × 5.8826
H ≈ 100.01 bits

- Result
The generated password has an approximate theoretical entropy of 100.01 bits, indicating a strong level of security.

**Password 1:** H8WrxGa156r1lU73Oo95fie

-	Step 1. Length Identification
The password has 23 characters.
L = 23

-	Step 2. Alphabet Identification
The password is composed of uppercase letters, lowercase letters, and numbers.
N = 26 + 26 + 10 = 62
-	Step 3. Formula Application
H = L × log₂(N)
H = 23 × log₂(62)
H = 23 × 5.95
H = 136.85 bits

- Result
The password H8WrxGa156r1lU73Oo95fie has an approximate theoretical entropy of 136.85 bits.
The value displayed by KeePassXC in the program interface shows that this password had an entropy of 116.79 bits.


**Password 2:** rbdr.3.5w512Dwof$NgJash

-	Step 1. Length Identification
The password has 23 characters.
L = 23

-	Step 2. Alphabet Identification
The password consists of lowercase letters, uppercase letters, numbers, and symbols.
N = 94

-	Step 3. Formula Application
H = L × log2(N)
H = 23 × log2(94)
H = 23 × 6.55
H = 150.65 bits

- Result
The password rbdr.3.5w512Dwof$NgJash has an approximate theoretical entropy of 150.65 bits.
In the program interface, the value displayed by KeePassXC showed an entropy of 113.66 bits.

**Password 3:** q0WRj077IVcX55YXKil200och8

-	Step 1. Length Identification
The password has 26 characters.
L = 26

-	Step 2. Alphabet Identification
The password is composed of uppercase letters, lowercase letters, and numbers.
N = 26 + 26 + 10 = 62

-	Step 3. Formula Application
H = L × log₂(N)
H = 26 × log2(62)
H = 26 × 5.95
H = 154.7 bits

- Result
The password q0WRj077IVcX55YXKil200och8 has an approximate theoretical entropy of 154.7 bits.
Then I check the entropy of the generated password within the KeePassXC interface, where I get an entropy of 125.29 bits
