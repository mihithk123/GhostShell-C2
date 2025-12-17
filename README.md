# GhostShell-C2 👻
A custom-built Remote Access Tool (RAT) and Command & Control framework written in Python.

**⚠️ DISCLAIMER: EDUCATIONAL USE ONLY**
This tool was developed for my Second Year Service Security studies to understand the mechanics of reverse shells, persistence, and C2 infrastructure. I do not condone the use of this code for malicious purposes.

## Key Features
* **Reverse TCP Connection:** Establishes a stable connection from victim to attacker (bypassing inbound firewalls).
* **Remote Command Execution (RCE):** Full shell control to run system commands (`dir`, `whoami`, etc.).
* **Spy Mode:** Stealthily captures screenshots of the target system and transfers them to the server.
* **Zombie Mode (Persistence):** Auto-starts on system reboot by modifying the Windows Registry (`HKCU\Run`).
* **Ghost Mode:** Runs silently in the background with no console window.

## Usage
1.  **Attacker:** Run `python server.py` to start the listener.
2.  **Victim:** Run `client.exe` (compiled via PyInstaller).
3.  **Commands:**
    * `screenshot` - Capture current screen.
    * `exit` - Close connection.
    * Any standard Windows command (e.g., `ipconfig`, `systeminfo`).

## Tech Stack
* Python 3
* Sockets (Networking)
* Subprocess (Shell interaction)
* PyAutoGUI (Surveillance)
* WinReg (Windows Registry interaction)
