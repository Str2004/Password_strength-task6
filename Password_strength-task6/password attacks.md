##  Common password attacks — what they are & how to defend against them
- Here’s a compact, practical rundown of the most common password attacks, a one-line description of how each works, a short example, and effective defences you can apply.
---
1. Brute-force attack
- How it works: An attacker tries every possible combination of characters until the password is found.
- Example: Trying a, b, ... aa, ab, ... up to the correct string.
- Defences: Rate limiting, account lockout after failed attempts, enforce long/complex passwords, slow hashing (bcrypt/Argon2) for stored hashes.

2. Dictionary attack
- How it works: The attacker tests passwords from a list of common words, leaked passwords, and predictable variants.
- Example: password, Password123, qwerty and common replacements like p@ssw0rd.
- Defences: Block common passwords, require passphrases or longer passwords, use password strength checks, add MFA.

3. Password spraying
- How it works: Attacker tries a small number of very common passwords across many accounts (avoids lockouts).
- Example: Trying Welcome2024! against thousands of usernames.
- Defences: Monitor for unusual failed attempts across many accounts, MFA, detect and throttle distributed login attempts.

4. Credential stuffing
- How it works: Using username/password pairs obtained from previous breaches to attempt logins on other sites (relying on reuse).
- Example: Using an email/password leaked from Site A to log into Site B.
- Defences: Encourage unique passwords, use password managers, implement MFA, detect login anomalies and block known-breached credentials.

5. Rainbow-table attack (precomputed hashes)
- How it works: Uses precomputed tables mapping plaintext to hash values to reverse weakly-salted hashes quickly.
- Example: Looking up the hash of 123456 in a table instead of computing it.
- Defences: Use strong, unique salts per password and slow, memory-hard hashing algorithms (Argon2, bcrypt, scrypt).