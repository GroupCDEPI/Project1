# Group C Scanner

Directory discovery tool based on **dirsearch** with custom branding for the Group C project.

---

## Overview

Group C Scanner is a command‑line security testing utility used to discover hidden directories and files on web servers.

This version includes:

* Custom name and banner (**Group C Scanner**)
* Same powerful scanning engine as dirsearch
* Easy command‑line execution

> ⚠️ This tool must be used **only for legal and authorized security testing**.

---

## Requirements

Make sure the following are installed on your system:

* **Python 3.9 or higher**
* Internet connection (for scanning targets)

---

## Installation Steps

### 1. Open Command Prompt

### 2. Navigate to the project folder

```
cd C:\Users\DELL\GroupC
```

### 3. Install required Python libraries

```
python -m ensurepip --upgrade
python -m pip install -r requirements.txt
```

---

## Running the Tool

### Basic scan

```
python GroupC.py -u https://example.com
```

This command will:

* Start Group C Scanner
* Display the custom banner
* Scan the target website for hidden directories

---

## Useful Options

### Scan specific file extensions

```
python GroupC.py -u https://example.com -e php,html
```

### Use a specific wordlist

```
python GroupC.py -u https://example.com -w db/common.txt
```

### Combine extensions and wordlist

```
python GroupC.py -u https://example.com -e php,html -w db/common.txt
```

---

## Project Structure

```
GroupC/
│
├── GroupC.py
├── requirements.txt
├── lib/
├── db/
└── README.md
```

---

## Legal Disclaimer

This project is created for **educational purposes only**.

The author is **not responsible** for any misuse of this tool. Always ensure you have **permission** before scanning any website.

---

## Author

**Group C**
Group C Security Project
