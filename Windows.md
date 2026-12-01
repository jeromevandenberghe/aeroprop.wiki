# Windows

The following instructions describe how to install AeroProp on Windows using Python and PowerShell.

## 1. Install system dependencies

Before installing AeroProp, make sure the following tools are available:

- **Python 3.10 or later:** https://www.python.org/downloads/windows/
- **Git:** https://git-scm.com/downloads/win
- **Microsoft C++ Build Tools:** https://visualstudio.microsoft.com/visual-cpp-build-tools/

When installing Python, make sure to enable **Add Python to PATH**.

Microsoft C++ Build Tools are required when compiling the BEMT solver. During installation, select the **Desktop development with C++** workload.

## 2. Clone the repository

Open **PowerShell** and run:

```powershell
git clone https://github.com/jeromevandenberghe/aeroprop.git
cd aeroprop
```

## 3. Create a virtual environment

Create a Python virtual environment to isolate the project's dependencies:

```powershell
python -m venv aeroprop_env
```

Activate the environment:

```powershell
.\aeroprop_env\Scripts\Activate.ps1
```

Once activated, `(aeroprop_env)` should appear at the beginning of your terminal prompt.

If PowerShell prevents the activation script from running, execute:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Then activate the environment again.

## 4. Install Python dependencies

Upgrade pip:

```powershell
python -m pip install --upgrade pip
```

Install the required Python libraries:

```powershell
python -m pip install -r requirements.txt
```

## 5. Install AeroProp

Install AeroProp in editable mode:

```powershell
python -m pip install -e .
```

Editable mode allows modifications to the Python source code without reinstalling the package.

## 6. Verify the installation

Run the following command:

```powershell
python -c "import aeroprop; print('AeroProp installed successfully')"
```

If the installation is successful, the message should appear without an import error.

## 7. Install external solvers

AeroProp provides interfaces to external aerodynamic and propulsion solvers. These are not included in `requirements.txt` and must be installed separately when needed.

### BEMT

BEMT is used for propeller performance calculations and the evaluation of propeller-induced velocity fields.

Installation instructions are available in the [[BEMT Wiki](https://github.com/jeromevandenberghe/BEMT/wiki/Build)](https://github.com/jeromevandenberghe/BEMT/wiki/Build).

To install BEMT in the same Python environment:

```powershell
cd ..
git clone https://github.com/jeromevandenberghe/BEMT.git
cd BEMT
python -m pip install -r requirements.txt
python -m pip install -e .
```

### SDPM

SDPM is a Source and Doublet Panel Method solver used for aerodynamic calculations.

Installation instructions are available in the [[SDPM Wiki](https://gitlab.uliege.be/am-dept/sdpm/-/wikis/home)](https://gitlab.uliege.be/am-dept/sdpm/-/wikis/home).

The BEMT–SDPM coupling requires the `jerome` branch of the SDPM repository.