# Linux

The following instructions describe how to install AeroProp on Linux (Ubuntu).

## 1. Install system dependencies

Open a terminal and run:

```bash
sudo apt update
sudo apt install git python3 python3-pip python3-venv python3-dev build-essential
```

## 2. Clone the repository

```bash
git clone https://github.com/jeromevandenberghe/aeroprop.git
cd aeroprop
```

## 3. Create a virtual environment

Create a Python virtual environment to isolate the project's dependencies:

```bash
python3 -m venv aeroprop_env
```

Activate the environment:

```bash
source aeroprop_env/bin/activate
```

Once activated, `(aeroprop_env)` should appear at the beginning of your terminal prompt.

## 4. Install Python dependencies

Upgrade pip:

```bash
python -m pip install --upgrade pip
```

Install the required Python libraries:

```bash
python -m pip install -r requirements.txt
```

## 5. Install AeroProp

Install AeroProp in editable mode:

```bash
python -m pip install -e .
```

Editable mode allows modifications to the Python source code without reinstalling the package.

## 6. Verify the installation

Run the following command:

```bash
python -c "import aeroprop; print('AeroProp installed successfully')"
```

If the installation is successful, the message should appear without an import error.

## 7. Install external solvers

AeroProp provides interfaces to external aerodynamic and propulsion solvers. These are not included in `requirements.txt` and must be installed separately when needed.

### BEMT

BEMT is used for propeller performance calculations and the evaluation of propeller-induced velocity fields.

Installation instructions are available in the [[BEMT Wiki](https://github.com/jeromevandenberghe/BEMT/wiki/Build)](https://github.com/jeromevandenberghe/BEMT/wiki/Build).

To install BEMT in the same Python environment:

```bash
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

