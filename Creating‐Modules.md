### Guide for you how to create modules (exploits, aux, evasions, payloads)

### Modules in Oberon-EXT are simple Bash scripts located in the db/ directory. The engine automatically passes the Target IP as the first argument ($1) to your script.
## 1. Basic Template

Create a new file (e.g., db/exploits/my_module.sh):

**#!/bin/bash**

**#  is the Target IP passed from Oberon-EXT**
**TARGET=**

**echo "[*] Initializing custom module for $TARGET..."**

**# Your logic here**
**# Example: Check if a specific port is open**
**(timeout 2 bash -c "</dev/tcp/$TARGET/80") &>/dev/null**

**if [ $? -eq 0 ]; then**
    **echo "[!] Success: Port 80 is reachable!"**
**else**
    **echo "[-] Error: Port 80 is closed."**
**fi**

## 2. Key Rules for Developers

    Location: * Place info-gathering scripts in db/aux/.

        Place attack/vulnerability scripts in db/exploits/.

    Output: Use echo to print results. Oberon-EXT captures this output and displays it in the Console Log in real-time.

    Arguments: Always use $1 to reference the target IP.

    Dependencies: Ensure required tools (like curl, nmap, sshpass) are installed on the host system.

## 3. Permissions

Before pushing to the repository, make sure your script is executable (though Oberon calls it via bash, it's good practice):
Bash

chmod +x db/exploits/my_module.sh

## 4. Running the Module

Inside Oberon-EXT, simply type:
Plaintext

oberon@ext > target 192.168.1.10
oberon@ext > exploit exploits/my_module

## Important: Your scripts must not have interactive prompts (like read). They should be fully automated, as Oberon-EXT only displays the output, it doesn't send input back to the script yet.

See also:

