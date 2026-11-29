# Windows Infrastructure Configuration Manager

**Proof of Concept (PoC) – PowerShell Malicious Code Concealment**

## Overview

This project demonstrates how malicious functionality can be concealed within an apparently legitimate PowerShell administration script.

The PoC takes the form of a fictional *Windows Infrastructure Configuration Manager*, which presents itself as an endpoint configuration and maintenance framework. Its functions simulate common administrative operations, including:

- Windows endpoint configuration.
- User environment provisioning.
- PowerShell console configuration.
- Administrative shortcut deployment.
- Configuration repository synchronization.
- Endpoint operational state management.
- Runtime cache initialization.
- Execution reporting and logging.

However, beneath this seemingly legitimate functionality, the script contains an additional execution mechanism designed to demonstrate how malicious code can be hidden within otherwise ordinary administrative operations.

## Technical Overview

The project demonstrates several techniques relevant to PowerShell threat analysis:

- **Masquerading:** presenting a script as a legitimate Windows infrastructure management utility.
- **Code concealment:** embedding suspicious functionality within an otherwise plausible administrative function.
- **Remote content retrieval:** obtaining additional content from an external endpoint.
- **Base64 encoding:** using encoded content to conceal the actual PowerShell instructions.
- **UTF-16LE decoding:** reconstructing the original PowerShell content from its encoded representation.
- **Dynamic execution:** executing reconstructed instructions at runtime.
- **Background execution:** using PowerShell background jobs to separate suspicious activity from the main execution flow.

The primary objective is to demonstrate why reviewing function names, comments, application descriptions and apparent administrative functionality is insufficient when assessing PowerShell script security.

The malicious payload is hidden on line 236, following a long sequence of whitespace characters.
## Prerequisites

Running the PoC requires an active account on [nm-games.eu](https://nm-games.eu).

The account status must be configured to contain the IP address of the server hosting the PowerShell reverse shell payload. The payload should be Base64-encoded using UTF-16LE encoding.

This configuration is required for the PoC's remote content retrieval mechanism to function.

After downloading poc.ps1, the user ID must be changed from <id> to the appropriate value associated with the user created in the previous step.

The reverse shell payload should be named login by default. However, a custom filename can be used if desired. In that case, the corresponding reference must also be updated in the same line of code by replacing login with the chosen filename (e.g., $_/custom_name).

## Educational Purpose

This project was developed exclusively for educational purposes, particularly for:

- Cybersecurity awareness
- Blue Team training.
- Static and dynamic script analysis.
- Detection engineering.
- Understanding suspicious PowerShell execution patterns.
- Developing detection rules for encoded and dynamically executed commands.

It can serve as an example in practical exercises involving the identification of suspicious behavior hidden inside apparently legitimate scripts.

## Safety Warning

**This project must only be used for educational purposes and within an explicitly authorized, isolated laboratory environment.**

The script contains functionality that retrieves and dynamically executes externally supplied PowerShell code. Consequently, executing it without understanding and controlling the retrieved content may result in unauthorized system access or other unintended consequences.

Do not execute the script on production systems, third-party infrastructure or devices for which you do not have explicit authorization.

**Legal Notice:** Unauthorized use of this script, particularly its remote code execution functionality, may constitute a criminal offense. Depending on the circumstances and applicable legislation, such activity may result in criminal and civil liability.

The author does not encourage or endorse unauthorized access, malicious activity or the use of this PoC against third parties.

## Disclaimer

This repository is provided *AS IS*, without any warranties or guarantees.

The author assumes no responsibility or legal liability for any use or misuse of the provided materials by third parties. Each user is solely responsible for ensuring that their use of this PoC complies with applicable laws and regulations and is performed only within explicitly authorized environments.

Nothing in this repository should be interpreted as encouragement or authorization to perform any illegal activity.

**Use responsibly. Analyze before executing.**
