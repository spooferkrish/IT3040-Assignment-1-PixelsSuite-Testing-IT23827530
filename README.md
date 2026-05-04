# Test Automation – UI (Playwright)

## Assignment 1 | IT3040 – ITPM | BSc (Hons) IT – Year 3

This repository contains the Playwright automation script that verifies the **image preview functionality** of the **Convert to PNG** feature on [https://www.pixelssuite.com/convert-to-png](https://www.pixelssuite.com/convert-to-png).

---

## Project Structure

```
test_automation_ui/
├── image_preview_test.py   # Main Playwright test script
├── sample.png              # Sample PNG used as test input
├── execution_results.csv   # CSV file recording the test execution result
├── results/                # Folder where screenshots are saved after execution
│   └── preview_pass.png    # Screenshot captured when preview is detected
└── README.md               # This file
```

---

## Prerequisites

Install the following before running the script (one-time setup):

- **Python 3.11 or 3.12** – [https://www.python.org/downloads/](https://www.python.org/downloads/)
- **Google Chrome** (recommended) – [https://www.google.com/chrome/](https://www.google.com/chrome/)

---

## Installation

### 1. Clone or Extract the Project

If cloning from Git:
```bash
git clone <your-repo-url>
cd test_automation_ui
```

Or extract the ZIP file to `D:\test_automation_ui` and open Command Prompt, then navigate to the folder:
```bash
cd /d D:\test_automation_ui
```

### 2. Install Python Dependencies

Run the following commands from the project directory:
```bash
pip install -U pip
pip install playwright openpyxl
playwright install
```

---

## Configuration

The script targets the **Convert to PNG** feature by default. The target URL is set as:

```python
DEFAULT_URL = "https://www.pixelssuite.com/convert-to-png"
```

This can be overridden at runtime using the `--url` flag (see below).

---

## Running the Test

From the project directory in Command Prompt, run:

```bash
python image_preview_test.py --url "https://www.pixelssuite.com/convert-to-png" --slow-mo-ms 2000
```

**Options:**

| Flag | Description | Default |
|------|-------------|---------|
| `--url` | URL of the feature page to test | `DEFAULT_URL` in script |
| `--slow-mo-ms` | Delay between actions in milliseconds (useful for visibility) | `60000` |

---

## Checking Results

After the script completes:

1. Open `execution_results.csv` – it should contain **one data row** in addition to the column headers with:
   - `file_type`: PNG
   - `file_path`: path to `sample.png`
   - `preview_detected`: TRUE
   - `status`: PASS
   - `screenshot`: path to the screenshot in `results/`

2. Check the `results/` folder for a file named **`preview_pass.png`** – this is the screenshot taken when the preview was successfully detected.

---

## Test Scenario Automated

| Field | Detail |
|-------|--------|
| **TC ID** | Pos_0001 (Automation) |
| **Feature** | Image Format Conversion – Convert to PNG |
| **Input** | A valid PNG file (`sample.png`) |
| **Expected Output** | The uploaded image preview is displayed on the page |
| **Tool** | Playwright (Python) |
| **Result recorded in** | `execution_results.csv` |

---

## Troubleshooting

- **`playwright: command not found`** – Ensure the install step completed. Try `python -m playwright install`.
- **Browser not launching** – Make sure Google Chrome is installed, or run `playwright install chromium` to use Playwright's bundled Chromium.
- **Script exits without writing CSV** – Check that `sample.png` exists in the project folder and is a valid PNG file.
- **Preview not detected (FAIL result)** – The website's DOM may have changed. Inspect the preview element selector in `image_preview_test.py` and update if needed.

---

## Dependencies

| Package | Purpose |
|---------|---------|
| `playwright` | Browser automation |
| `openpyxl` | (Available for Excel operations if needed) |

---

## Notes

- The script runs in **headed mode** (browser window is visible) to allow visual verification.
- All results are appended to `execution_results.csv`; delete or clear the file before re-running if a fresh result is needed.
- This automation covers **one positive test scenario** as required by the assignment. The remaining 35 scenarios are documented manually in `Manual_Test_Cases_Option2.xlsx`.
