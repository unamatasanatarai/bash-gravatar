# Bash Gravatar

[![Bash](https://img.shields.io/badge/Language-Bash-4EAA25.svg)](https://www.gnu.org/software/bash/)
[![Gravatar](https://img.shields.io/badge/API-Gravatar-00ADEF.svg)](https://gravatar.com/)
[![License](https://img.shields.io/badge/License-GPL-yellow.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-macOS%20|%20Linux-lightgrey.svg)](#)
[![Version](https://img.shields.io/badge/Version-1.0.0-blue.svg)](#)
[![Maintained](https://img.shields.io/badge/Maintained%3F-possibly-green.svg)](#)

A high-performance, Pure Bash toolset for interacting with the Gravatar API. This utility allows users to generate Gravatar URLs and download avatar images directly from the command line.

## Features

- **Master Wrapper**: Unified `gravatar` entry point with subcommand delegation.
- **URL Generation**: Create SHA256-hashed Gravatar URLs with customizable size and default fallbacks.
- **Image Downloader**: Automated download of Gravatar images with custom output filenames.
- **Pure Bash Core**: Optimized for performance with minimal external dependencies.
- **Robust Installation**: Automated setup script with XDG compliance.

## Tech Stack

- **Bash**: Core logic and parameter expansion.
- **sha256sum**: Secure email hashing for Gravatar compatibility.
- **curl**: Reliable network requests for image retrieval and installation.

## Project Structure

- `gravatar`: Master script that routes commands to specialized utilities.
- `gravatar-url`: Generates Gravatar URLs based on email and parameters.
- `gravatar-get`: Downloads the Gravatar image to a local file.
- `install.sh`: Automated installation script.

## Installation Instructions

To install the utilities to your local bin directory (`~/.local/bin`):

1. Clone the repository or download the `install.sh` script.
2. Run the installer:
   ```bash
   ./install.sh
   ```
3. Ensure `~/.local/bin` is in your `PATH`.

## Usage

### Basic URL Generation
The `url` command is the default action.
```bash
./gravatar user@example.com
```

### Advanced URL Generation
Customize size and default image type:
```bash
./gravatar url user@example.com --size 400 --default mp
```

### Download an Image
Download a Gravatar image to a specific file:
```bash
./gravatar get user@example.com --filename profile.jpg
```

### Help
Access detailed help for any command:
```bash
./gravatar help
./gravatar get help
```

## API Documentation

The tools interface with the Gravatar Avatar API:
- **Base URL**: `https://www.gravatar.com/avatar/`
- **Hash Algorithm**: SHA256 (lowercase email).
- **Parameters**: `s` (size in pixels), `d` (default fallback type).
