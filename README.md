Termux Android LLM Guide

A practical troubleshooting and documentation project for running local AI/LLM environments on Android using Termux.

About This Project

This project documents real-world troubleshooting, solutions, and compatibility issues encountered while setting up Python environments and local LLM tools on Android devices.

The goal is to make these solutions easier for other Android and Termux users to find, understand, and reproduce.

Topics Covered

- Termux environment setup
- Python package compatibility
- Cryptography library installation and troubleshooting
- Rust-based Python extension compatibility
- Dependency management
- Local LLM environment configuration

Known Issue: Python Cryptography Compatibility

During setup, an error occurred when importing the Rust-based cryptography bindings:

"ModuleNotFoundError" or related import errors involving:

"cryptography.hazmat.bindings._rust"

This project will document the investigation, environment details, and verified resolution.

Our Approach

1. Identify the problem.
2. Record the device and software environment.
3. Investigate dependency conflicts.
4. Test possible solutions.
5. Document the verified fix.
6. Share the results with the community.

Why This Project Exists

Android devices are capable of much more than many people realize.

This project aims to help make running local AI tools on Android more accessible through practical documentation and shared troubleshooting experience.

Contributions

Suggestions, corrections, and improvements are welcome.

If you've encountered similar problems with Termux, Python, or cryptography, your experience may help someone else.

Verified Workaround: Cryptography on Termux

Environment

- Android
- Termux
- Python 3.13
- Cryptography 48.0.1

The Problem

Importing the Rust-based cryptography bindings was failing in the Termux Python environment.

The Working Command

LD_PRELOAD=$PREFIX/lib/libpython3.13.so python -c "from cryptography.hazmat.bindings._rust import exceptions; print('CRYPTOGRAPHY OK')"

Verified Result

CRYPTOGRAPHY OK

The following import test also succeeded:

LD_PRELOAD=$PREFIX/lib/libpython3.13.so python -c "import cryptography; print(cryptography.__version__)"

Output:

48.0.1

Status: Both import tests successfully completed using the LD_PRELOAD workaround.

Note: This workaround has been verified for the environment described above. It has not yet been established as a permanent system-wide fix or tested across other Android devices and Termux configurations.

---

Project status: Initial documentation in progress.

