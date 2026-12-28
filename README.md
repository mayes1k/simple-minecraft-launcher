# Simple Minecraft Launcher

A lightweight Minecraft launcher built with Python and [minecraft-launcher-lib](https://github.com/PrismLauncher/PrismLauncher).

Simple Minecraft Launcher allows users to download and launch different Minecraft versions through a straightforward command-line interface.

## Features

- **Version Selection** – Choose any supported Minecraft version.
- **Automatic Installation** – Downloads the required game files automatically.
- **Direct Launching** – Launch Minecraft directly from Python.
- **Custom Username** – Set a custom Minecraft nickname.
- **Lightweight** – Minimal dependencies and a simple CLI interface.

## Requirements

- Python 3.8 or higher
- pip
- An active internet connection

## Installation

Clone the repository:

    git clone https://github.com/mayes1k/simple-minecraft-launcher.git

Navigate to the project directory:

    cd simple-minecraft-launcher

Install the dependencies:

    pip install minecraft-launcher-lib

## Usage

Start the launcher:

    python main.py

The application will ask you to provide:

1. **Minecraft Username** – Enter your preferred in-game nickname.
2. **Minecraft Version** – Specify the version you want to install (e.g. `1.20.1`).

Once the information is provided, the launcher will automatically:

- Download the required Minecraft files if they are not already installed.
- Install the selected Minecraft version.
- Generate the launch command.
- Start the game.

## Installation Directory

Minecraft files are stored in the default Windows Minecraft directory:

    %APPDATA%\.minecraft

## Technologies

- **Python** – Main programming language.
- **minecraft-launcher-lib** – Minecraft installation and launch management.
- **subprocess** – Process execution.

## Limitations

- Microsoft account authentication is not currently implemented.
- The launcher currently uses offline-mode player configuration.
- Authenticated multiplayer features may require a valid Microsoft account.
- The application currently provides a command-line interface only.

## Project Structure

    simple-minecraft-launcher/
    │
    ├── main.py
    ├── requirements.txt
    └── README.md

## Disclaimer

Simple Minecraft Launcher is an independent project and is not affiliated with, endorsed by, or associated with Mojang Studios or Microsoft.

Minecraft is a trademark of Mojang Studios.

## License

This project is provided for educational and personal use.
