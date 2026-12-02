# Pyster — sobhanaz Edition

![Pyster banner](banner.png)

Pyster is a utility for checking whether a hash, email address, IPv4 address, URL or domain is malicious and for aggregating related OSINT (Open Source Intelligence) information from multiple sources. This repository contains both a command-line tool and GUI-related sources (Python GUI and a C++/Qt project).

## Contents

- `Command Line/` — command-line tool and Python entrypoint `pytster-cmd.py` plus `requirements.txt` for the CLI.
- `GUI/` — GUI-related artifacts:
  - `GUI/Python File/` — a Python GUI frontend (`Main.py`) and `requirements-python.txt` for Python GUI dependencies.
  - `GUI/IOC_Project/` — a Qt/C++ project (CMake files, UI and source files) for a native desktop UI.
- `install.bat` — convenience script for Windows.
- `LICENSE` — project license.

## Features

- Check malicious/benign status for: hashes, emails, IPv4 addresses, URLs and domains.
- Aggregate results from multiple OSINT/APIs and return consolidated output.
- Outputs: JSON, plain text and PDF (where supported).
- Two GUI options: a Python-based GUI and a native Qt/C++ project.

## Quick Start

1. Clone the repository:

```bash
git clone https://github.com/sobhanaz/pyster.git
cd pyster
```

2. Install command-line dependencies (recommended in a virtual environment):

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r "Command Line/requirements.txt"
```

3. Run the command-line tool:

```bash
python "Command Line/pytster-cmd.py"
```

4. Python GUI (optional):

```bash
pip install -r "GUI/Python File/requirements-python.txt"
python "GUI/Python File/Main.py"
```

5. Build the native Qt/C++ GUI (optional):

- Open `GUI/IOC_Project/CMakeLists.txt` in Qt Creator or use CMake in the `GUI/build-IOC_Project-Desktop_Qt_6_5_1_MinGW_64_bit-Debug/` tree to configure and build the project.

## Project structure (short)

- `Command Line/pytster-cmd.py` — primary Python CLI entrypoint.
- `Command Line/requirements.txt` — Python packages for CLI.
- `GUI/Python File/Main.py` — optional Python GUI implementation.
- `GUI/Python File/requirements-python.txt` — Python GUI dependencies.
- `GUI/IOC_Project/` — Qt/C++ GUI sources and UI files (CMake-based).

## Configuration & APIs

Pyster interacts with third-party OSINT/APIs via HTTP requests. Some API providers require API keys — search the code for configuration variables or environment variables to supply keys. Do not commit secret keys into the repository.

## Known limitations

- The Qt/C++ project in `GUI/IOC_Project/` launches the Python GUI through a hardcoded Windows path (`C:/IOC project/...` in `widget.cpp`). Change it to the location of `GUI/Python File/Main.py` on your machine before building.
- API keys are placeholders (`<YOUR_API_KEY>`). Add your own keys for the services you want to use; never commit them.

## Output formats

The tool can emit results in JSON, text and PDF formats. See the CLI code to choose output formatting and output file paths.

## Contributing

If you'd like to contribute, please:

1. Fork the repository
2. Create a feature branch
3. Open a pull request with a clear description of changes

For issues or questions, open a GitHub Issue on the repository.

## Author & Links

Maintained by Sobhan Azimzadeh — see the GitHub profile: https://github.com/sobhanaz

## License

See the `LICENSE` file at the repository root for license details.

---

If you want, I can also:

- add screenshots or the existing app image into the `README.md` header,
- add explicit examples of CLI commands and sample outputs,
- or create a small `docs/` folder with a usage guide and build steps for the Qt project.

