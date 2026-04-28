# IT3040 Assignment 1 - Transliteration Accuracy Testing

This project automates negative test cases for the Chat Sinhala transliteration feature at `https://www.pixelssuite.com/chat-translator` using Python Playwright.

## Project Files

- `test_automation.py` - runs the Playwright automation and writes actual output and status back to the Excel workbook
- `Assignment 1 - Test cases.xlsx` - negative test cases and execution results
- `requirements.txt` - Python dependencies
- `git_repository_link.txt` - add your public Git repository URL before submission

## Prerequisites

- Python 3.10 or newer
- Google Chrome or Playwright Chromium support
- Internet access to open the live website

## Setup

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m playwright install chromium
```

## Run the Automation

```powershell
python test_automation.py
```

To watch the browser while the test runs, use the default mode above. To run headless:

```powershell
python test_automation.py --headless
```

## Output

The script reads inputs and expected outputs from `Assignment 1 - Test cases.xlsx`, opens the chat translator page, enters each Singlish input, captures the actual Sinhala output, and writes:

- `Actual output`
- `Status`

back into the same workbook.

## Notes

- The script is scoped to the chat transliteration UI only.
- Performance, security, API, and standard Sinhala transliteration testing are outside scope for this assignment.
- Before submission, replace the placeholder in `git_repository_link.txt` with your public repository URL.
