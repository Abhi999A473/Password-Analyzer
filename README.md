🔐 Password Analyzer

A lightweight Python tool that evaluates password strength and generates custom wordlists for cybersecurity learning, auditing, and password awareness.
Designed for ethical use only.

🚀 Features
Password Strength Analyzer

Uses zxcvbn scoring

Detects weak patterns (keyboard sequences, names, dates, substitutions)

Estimates crack times (online & offline attacks)

Provides warnings + improvement recommendations

Custom Wordlist Generator

Build targeted wordlists based on:

Names

Pets

Birth years

Custom keywords

Includes leetspeak variations and numeric patterns

Exports clean .txt files

Compatible with Hashcat & John the Ripper

Easy CLI Tool

Once installed, run anywhere:

passwordtool

📦 Installation (Kali Linux)
1. Clone the repo
git clone https://github.com/Abhi999A473/password-analyzer.git
cd password-analyzer

2. Create virtual environment
python3 -m venv venv
source venv/bin/activate

3. Install dependencies
pip install -r requirements.txt

4. Install global command
chmod +x install.sh
./install.sh

🧪 Usage
Analyze a password:
passwordtool --analyze "MySecurePass@123"

Generate a custom wordlist:
passwordtool --name Alex --pet Max --birth 2003 --custom gamer python --export list.txt

📁 Directory Structure
password-analyzer/
│── analyzer.py
│── install.sh
│── requirements.txt
│── README.md
│── venv/

🛠 Tech Stack

Python

zxcvbn

NLTK

Bash

Kali Linux

🔒 Disclaimer

This project is created for educational and ethical cybersecurity purposes only.
Do not use on systems or accounts without permission.

✨ Author

Abhimanew 
Cybersecurity Enthusiast | Python Developer
