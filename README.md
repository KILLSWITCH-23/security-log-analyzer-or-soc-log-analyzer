# 🔐 Security Log Analyzer (SOC / Blue Team Tool)

A Python-based security log analyzer designed to help detect suspicious activity
from system and application logs. This project demonstrates a blue-team and SOC
analyst mindset by identifying indicators of compromise (IOCs) and abnormal behavior.

## 🚀 Features
- Parses log files line by line
- Detects failed login attempts
- Flags suspicious IP addresses
- Highlights potential brute-force activity
- Clean, readable terminal output

## 🧠 Why This Matters
Security analysts must quickly identify threats hidden in massive log data.
This tool simulates real-world SOC tasks such as:
- Log review
- Incident triage
- Pattern recognition
- Threat detection

## 🛠️ Tech Stack
- Python 3
- Regular Expressions
- File Handling
- CLI-based execution

## ▶️ Usage
```bash
python analyzer.py sample.log
