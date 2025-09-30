#   🔒 Password Strength Testing Report - Cyber Security Internship (Task 6)

##  📌 This report summarizes the results of evaluating different sample passwords using the Bitwarden Password Strength Testing Tool. The analysis was conducted to assess typical password choices and recommend best practices.

---

##  🛠 Tools Used
- **bitwarden** (Paasword strength checker)

---



##  📊  Password Samples and Results
--------------------------------------------------
| Password Tested        | Strength     | Estimated Time to Crack         |
|------------------------|--------------|---------------------------------|
| password123            | Very weak    | Less than a second              |
| pa$$word@2025          | Weak         | 17 minutes                      |
| G7x!@92Lm#qT           | Strong       | 3 years                         |

---


## 🔎 Observations

- password123: Considered very weak. Cracked in less than a second. This password uses a common word and simple sequence, making it highly vulnerable.
- pa$$word@2025: Despite incorporating symbols and numbers, the use of a predictable base word ("password") results in only a weak classification. Estimated to be crackable in 17 minutes.
- G7x!@92Lm#qT: This password is rated strong and expected to take approximately 3 years to crack. It contains a random mix of uppercase and lowercase letters, numbers, and special characters, greatly enhancing security.

---


## 💡 Recommendations
--------------------------------------------------
- Avoid simple or common words (e.g., "password") and predictable number patterns.
- Use a long, random mix of uppercase, lowercase, numbers, and special characters.
- Consider using a reputable password manager to generate and store strong, unique passwords for every account.

---

## 📝 Analysis and Conclusion
The tests reveal a clear correlation between password complexity, length, and overall security.
- Common Passwords are Ineffective: The password **password123** is rated "very weak" and can be cracked in "less than a second". This is because it is one of the most common passwords and is immediately vulnerable to dictionary    attacks.
- Simple Substitutions Offer Little Protection: The password **pa$$word@2025** uses common character substitutions ($ for s) but is still based on a predictable dictionary word. While stronger than the first example, it is rated "weak" and can be compromised in only "17 minutes".
- Randomness Increases Strength: The password **G7x!@92Lm#qT** is a random string of uppercase letters, lowercase letters, numbers, and symbols. This lack of a predictable pattern significantly increases its strength, with an estimated crack time of "3 years".
- Length and Complexity Create the Strongest Passwords: The passphrase **MyD0gRunsF@st!2025** is the most secure of the set, with an estimated crack time of "centuries". Its strength comes from its significant length combined with a mix of character types (uppercase, lowercase, symbols, and numbers). This demonstrates that a long, complex, and memorable passphrase is an excellent security strategy.

