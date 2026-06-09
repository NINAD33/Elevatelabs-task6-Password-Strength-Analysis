# Elevatelabs-task6-Password-Strength-Analysis

## Objective
To evaluate how structural variations—such as character diversity, length, and predictable patterns—affect a password's structural entropy and overall resilience against automated cryptographic attacks (e.g., brute-force and dictionary attacks).

---

## Password Complexity Evaluation Matrix
The following data was compiled by testing varying password configurations using the online Password Meter tool:

| Test Case | Password Evaluated | Entropy (Bits) | Strength Rating | Time to Crack (Leaked Database — Fast) | Vulnerability & System Feedback |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | `password123` | ~Undefined | **Very Weak** | **Instantly** | One of the most commonly used passwords. High vulnerability to dictionary attacks. |
| **2** | `Secure2026` | ~52 bits | **Weak** | **3 Hours** | Less than 12 characters. Contains a predictable date or year pattern that is easily guessed. |
| **3** | `K#p9!mX2@vT` | ~72 bits | **Fair** | **582 Years** | Uses all four character types, but falls short of the recommended 12+ character minimum. |
| **4** | `Purple-Elephant-Dance-2026!` | ~169 bits | **Very Strong** | **> 1 Trillion Years** | Features excellent length and uses all four character types. Flagged for containing a year pattern, but offset by high overall entropy. |

---

## Visual Evidence & Evaluation Breakdown

### Test Case 1: Base Baseline (Very Weak)
* **Analysis:** Utilizing common terms and sequential numbers offers zero security. Automated tools compromise this instantly regardless of the encryption strength.
* **Evidence:**
  ![Test Case 1](./screenshots/scrrenshot-1.png)

### Test Case 2: Predictable Pattern (Weak)
* **Analysis:** Capitalization and a current year do not protect a short string. While an online system throttling guesses can delay an attacker, an offline attack against a leaked database can crack this in a mere 3 hours.
* **Evidence:**
  ![Test Case 2](./screenshots/screenshot-2.png)

### Test Case 3: High Random Alphanumeric (Fair)
* **Analysis:** Mixing uppercase, lowercase, numbers, and symbols vastly scales the search space. This boosts the offline crack time to 582 years despite being under the recommended 12-character limit.
* **Evidence:**
  ![Test Case 3](./screenshots/screenshot-3.png)

### Test Case 4: Long Passphrase (Very Strong)
* **Analysis:** Demonstrates the ultimate defense: **length**. By combining 4 random words with symbols and numbers, entropy reaches ~169 bits, moving the crack horizon out to greater than a trillion years.
* **Evidence:**
  ![Test Case 4](./screenshots/screenshot-4.png)

---

## Key Security Concepts & Interview Q&A

### 1. What makes a password strong?
A password's strength is a factor of high mathematical entropy. It should feature a minimum of 12 to 16 characters and a diverse mix of character types (uppercase, lowercase, integers, and special characters) while staying entirely free of predictable dictionary words or sequential patterns.

### 2. What are common password attacks?
* **Brute-Force Attack:** An automated cryptographic attack where software systematically tests every possible combination of characters until it hits the correct one.
* **Dictionary Attack:** A targeted attack using pre-compiled lists of real words, common phrases, names, and leaked past passwords rather than completely random guesses.

### 3. Why is password length important?
Length increases the geometric scale of potential combinations exponentially. As seen between Test Case 3 and Test Case 4, increasing length drastically multiplies the total character pool permutations, raising the computational work required by an attacker to impossible timelines.

### 4. What is a dictionary attack?
It is a refined execution of a brute-force attack that preys on human psychology. Because humans naturally favor words they can easily remember, dictionary attacks run highly optimized lists of dictionary words, common variations, and l33tspeak substitutions to crack accounts fast.

### 5. What is Multi-Factor Authentication (MFA)?
MFA is an essential defense-in-depth security mechanism. It requires verification from two or more independent credentials across separate categories before granting access:
1. **Something you know:** A password or passphrase.
2. **Something you have:** A hardware security key, a cell phone app token, or an authenticator seed.
3. **Something you are:** Biometric signatures like fingerprints or facial scans.

### 6. How do password managers help?
Password managers completely remove human bad habits. They securely generate, store, and auto-fill long, cryptographically random, unique passwords for every single application inside an encrypted local or cloud vault. This leaves the user with only needing to memorize one secure master passphrase.

### 7. What are passphrases?
A passphrase is a security string comprised of multiple random words linked together (e.g., `Purple-Elephant-Dance-2026!`). They offer massive structural length and sky-high entropy—making them nearly impossible for automated mathematical algorithms to solve—while remaining vastly easier for human brains to remember than random garbled strings.

### 8. What are common mistakes in password creation?
* **Credential Reuse:** Using the exact same password across several distinct accounts (making a user vulnerable to credential stuffing if one site leaks).
* **Predictable Context:** Including easily guessable biographical info like birthdays, names of family members, pets, or hobbies.
* **Short Lengths & Patterns:** Opting for simple keyboard lines like `qwerty` or basic alphanumeric strings like `password123`.

---

## Technical Takeaways & Summary

* **Length Defeats Complexity:** Complex shorthand random strings are strong, but long passphrases are completely unbreakable by today's computing standards.
* **Entropy Rules Security:** Password strength tools measure the unpredictability of a string. To stay safe, passwords must steer clear of simple temporal contexts (like adding the current year `2026`) that can easily match automated rule patterns.
