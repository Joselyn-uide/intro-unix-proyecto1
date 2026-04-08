SECTION 3: Hash Analysis and Cracking with Hashcat
Author: Luis Villarreal

** MD5 Hashes Generated**
- **Password 1:** 12345678 — **Hash:** 25d55ad283aa400af464c76d713c07ad
- **Password 2:** Linux2026 — **Hash:** f2782440016ff2be26c5ccc99cdc8cce

** Entropy Calculations**
Formula: H = L * log_2(N)
- 12345678: only digits, N = 10, L = 8, H = 8 x 3.32 = 26.6 bits
- Linux2026: uppercase + lowercase + digits, N = 62, L = 9, H = 9 x 5.95 = 53.5 bits

**Comparative Table**
| Password | Entropy | Method | Speed | Time | Result |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 12345678 | 26.6 bits | Dictionary | 11,776 MH/s | < 1 second | Cracked |
| Linux2026 | 53.5 bits | Brute Force | 131.5 MH/s | ~1 year 218 days | Not cracked |

** Technical Notes**
- **Software:** Hashcat v6.2.6 was used inside a Debian 13 VM without GPU acceleration.
- **Hardware:** I assigned 8GB of RAM to the VM to ensure the program could run.
- **Flags:** The --force and -O flags were required due to limited VM memory and lack of dedicated graphics.
- **Process:** The brute force attack was stopped after 2 minutes because the process had a 1 year and 218 days to finish.
- **Wordlist:** rockyou.txt wordlist was downloaded from GitHub with 14,344,391 passwords.
