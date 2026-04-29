# **Caesar Cipher Tool (Python)**

## Overview

This project is a simple command-line tool written in Python that implements the **Caesar Cipher**, a classical substitution cipher used in cryptography.
It supports encryption, decryption, and brute-force analysis by testing all possible shift values.

The tool demonstrates core programming concepts such as string manipulation, modular arithmetic, input validation, and basic cryptographic logic. It can also be used for educational purposes in cybersecurity, cryptography, and scripting practice.

---

## Features

* Encrypt text using a Caesar cipher
* Decrypt text with a specified shift value
* Brute-force attack mode (tries all 25 shifts)
* Preserves uppercase and lowercase letters
* Keeps non-alphabet characters unchanged
* Interactive command-line interface
* Input validation for shift values

---

## How the Caesar Cipher Works

The Caesar Cipher shifts each letter in the alphabet by a fixed number of positions.

Example:

Plaintext:

HELLO

Shift:

3

Ciphertext:

KHOOR

Each letter moves forward by 3 positions in the alphabet.

---

## Requirements

* Python 3.x
* No external libraries required

---

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/caesar-cipher-tool.git
cd caesar-cipher-tool
```

---

## Usage

Run the script:

```bash
python caesar_cipher.py
```

You will see a menu:

```
=============================================
        Caesar Cipher Tool
=============================================

Options:
  1. Encrypt
  2. Decrypt
  3. Brute Force (try all shifts)
  4. Exit
```

---

## Example — Encryption

Input:

```
Choose an option: 1
Enter text: hello
Enter shift: 3
```

Output:

```
--- Result ---
Mode   : Encrypt
Shift  : 3
Input  : hello
Output : khoor
```

---

## Example — Decryption

Input:

```
Choose an option: 2
Enter text: khoor
Enter shift: 3
```

Output:

```
--- Result ---
Mode   : Decrypt
Shift  : 3
Input  : khoor
Output : hello
```

---

## Example — Brute Force Mode

Input:

```
Choose an option: 3
Enter text: khoor
```

Output:

```
--- Brute Force (All Shifts) ---
Shift  1: jgnnq
Shift  2: ifmmp
Shift  3: hello
...
```

This mode is useful for:

* Cryptography learning
* CTF challenges
* Basic cipher analysis
* Security education

---

## File Structure

```
caesar-cipher-tool/
│
├── caesar_cipher.py
└── README.md
```

---

## Security / Learning Value

This project demonstrates:

* Basic cryptography concepts
* Brute-force attack methodology
* Input validation
* Python scripting fundamentals
* Command-line tool development

These skills are relevant in cybersecurity, especially in:

* Cryptography basics
* Security automation
* CTF practice
* SOC scripting tasks

---

## Future Improvements

Possible enhancements:

* Support for file encryption/decryption
* GUI interface
* Frequency analysis detection
* Support for other classical ciphers
* Logging functionality
* Unit tests

---

## Author

Shakthi
Cybersecurity / SOC Enthusiast
GitHub: https://github.com/ShakthivelB

---

## License

This project is licensed under the MIT License.
