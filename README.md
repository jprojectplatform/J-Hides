# J-Hides: Steganography Tool

![J-Hides Banner](https://via.placeholder.com/800x200/000000/FFFFFF/?text=J-Hides+Steganography+Tool)

A powerful Python-based steganography tool that allows you to hide and execute programs within image or PDF files. Developed by security professionals for ethical hacking and digital forensics purposes.

## Features

- Hide executable payloads within image files (JPG, PNG, BMP, GIF)
- Embed files within PDF documents
- Automatic execution of extracted payloads
- Multiple output formats (VBS, BAT, HTA) for stealth execution
- Cross-platform compatibility (Windows, Linux, macOS)
- Support for various payload types:
  - Python scripts (.py)
  - Executables (.exe)
  - Batch files (.bat)
  - PowerShell scripts (.ps1)
  - Shell scripts (.sh)
  - Text files (.txt)
  - VBS scripts (.vbs)
  - JavaScript files (.js)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/JH4CK3R/J-Hides.git
cd J-Hides
```

2. Create and activate a virtual environment:
```bash
python3 -m venv j-hides-venv
source j-hides-venv/bin/activate
```

3. Install required dependencies:
```bash
pip install -r requirements.txt
```

## Usage

```bash
# Embed payload into carrier file
python J-Hides.py -e image.jpg payload.exe output.jpg

# Embed and create auto-execution helpers
python J-Hides.py -a image.jpg payload.exe output.jpg

# Create a self-extracting dropper
python J-Hides.py -d image.jpg payload.exe output.jpg

# Extract and execute payload
python J-Hides.py -x output.jpg

# Extract payload without executing
python J-Hides.py -o output.jpg
```

## Tutorial

For a complete video tutorial, please watch our YouTube guide:
[![J-Hides Tutorial](https://via.placeholder.com/480x360/ff0000/ffffff?text=YouTube+Video+Placeholder)](https://youtube.com)

## Author

**JH4CK3R** - Security Researcher and Developer

## Platform

**J PROJECT PLATFORM** - Hands With Universal Technology

We specialize in developing cutting-edge security tools and solutions for the cybersecurity community. Our mission is to advance digital security through innovative research and open collaboration.

---

**Disclaimer**: This tool is intended for educational and ethical security testing purposes only. Always ensure you have proper authorization before using this tool on any system.

Enjoy With J Project Platform!
