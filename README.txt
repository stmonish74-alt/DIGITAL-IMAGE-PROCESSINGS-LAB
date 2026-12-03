DIGITAL IMAGE PROCESSING LAB
Corrected Windows setup (Python 3.11 required for the pinned NumPy/OpenCV versions)

PROJECTS
1. Salt-and-Pepper Noise Removal
2. Region Filling and Morphological Closing
3. Road Lane Marking Detection
4. Handwritten Digit Recognition (0-9)

IMPORTANT: Use Python 3.11 (64-bit). Do not use Python 3.15 for this pinned
dependency set. NumPy 1.26.4 does not provide a compatible wheel for Python 3.15,
so pip attempts a source build and metadata generation can fail. Flask then appears
missing because the dependency installation did not complete.

WINDOWS SETUP
1. Install Python 3.11 (64-bit) from https://www.python.org/downloads/release/python-3119/
   During installation, enable the Python launcher if offered.
2. Open PowerShell in this extracted project folder.
3. Confirm Python 3.11 is available:
      py -3.11 --version
4. Create a Python 3.11 virtual environment:
      py -3.11 -m venv .venv
5. Activate it:
      .venv\Scripts\Activate.ps1
   If PowerShell blocks activation, run this once in that terminal:
      Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
   Then activate again.
6. Upgrade pip tooling:
      python -m pip install --upgrade pip setuptools wheel
7. Install dependencies using prebuilt wheels:
      python -m pip install --only-binary=:all: -r requirements.txt
8. Start Flask:
      python app.py
9. Open http://127.0.0.1:5000

If step 3 says Python 3.11 is not installed, install it before continuing.
Do not run plain `pip` outside the activated .venv. Check the interpreter with:
      python --version
      python -m pip --version
Both should point to the .venv and Python 3.11.

VERCEL DEPLOYMENT
VERCEL DEPLOYMENT
The .python-version file selects Python 3.12 on Vercel. Vercel detects the Flask
application from the root-level app.py and installs packages from requirements.txt.
Upload the complete project contents: .python-version, backend/, templates/,
app.py, and requirements.txt. Do not upload .venv or your local Python environment.
In Vercel Project Settings, leave Framework Preset on Other/auto-detected, and leave
Build Command and Output Directory empty unless Vercel explicitly requests otherwise.
After deployment, test /api/health.


ROAD LANE DETECTION NOTES
The output visualizes directional line responses (horizontal, vertical, and two
diagonal directions) and combines them into a red overlay. This is a classical
image-processing demonstration, not a trained autonomous-driving lane model.
