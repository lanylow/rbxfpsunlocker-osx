# rbxfpsunlocker-osx

[![GitHub license](https://img.shields.io/github/license/lanylow/rbxfpsunlocker-osx?color=informational)](https://github.com/lanylow/rbxfpsunlocker-osx/blob/main/LICENSE)
[![Github All Releases](https://img.shields.io/github/downloads/lanylow/rbxfpsunlocker-osx/total.svg?color=informational)]()
[![Discord](https://img.shields.io/badge/chat-discord-informational)](https://discord.gg/MrtJvV5tKv)

The first roblox fps unlocker compaitbale with any operating system, including the GOAT GNU LINUX
## Table of Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [Credits](#credits)
- [License](#license)

## Features

- Unlocks FPS cap on Roblox for macOS
- Works on both Intel and Apple Silicon Macs
- Option to use Vulkan renderer for complete FPS cap removal
- Easy installation via command line

## Requirements

- macOS (version 10.14 Mojave or later recommended)
- Terminal access
- Roblox installed on your Mac

## Installation

1. Open Terminal on your Mac.
2. Download the installation script by running:
   ```
   curl -sfLO https://raw.githubusercontent.com/lanylow/rbxfpsunlocker-osx/script/install_fps_unlocker
   ```
3. Run the installation script:
   ```
   sh install_fps_unlocker 
   ```
4. Follow the on-screen prompts to complete the installation.

## Usage

After installation, the FPS unlocker will be active the next time you launch Roblox. 

**Note:** You must re-run the installation script after each Roblox update to ensure the FPS unlocker remains effective.

## Troubleshooting

- **FPS not increasing:** If you're using macOS Ventura or newer and your display doesn't support more than 60 Hz, you won't see the effect unless you use the Vulkan renderer. Select 'yes' when prompted about using the Vulkan renderer during installation.

- **Script not running:** Ensure you have the necessary permissions to execute scripts. You may need to run `chmod +x install_fps_unlocker` before running the script.

- **Roblox crashes:** If Roblox crashes after installation, try reinstalling Roblox and then re-run the FPS unlocker script.

If you encounter any other issues, please check the [Issues](https://github.com/lanylow/rbxfpsunlocker-osx/issues) page on GitHub or join our [Discord](https://discord.gg/MrtJvV5tKv) for support.

## Contributing

Contributions are welcome! If you'd like to contribute:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## Credits

- [lanylow](https://github.com/lanylow) - Script development and maintenance
- [SeizureSaladd](https://github.com/SeizureSaladd) - Testing of earlier versions
- [fjij](https://github.com/fjij) - Original concept

## License

This project is licensed under the MIT License - see the [LICENSE](https://github.com/lanylow/rbxfpsunlocker-osx/blob/main/LICENSE) file for details.