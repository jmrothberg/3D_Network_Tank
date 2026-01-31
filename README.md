# 3D Network Tank Battle

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Pygame](https://img.shields.io/badge/Pygame-2.0+-green.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)
![Platform](https://img.shields.io/badge/Platform-macOS%20%7C%20Windows%20%7C%20Linux-lightgrey.svg)

A 3D wireframe tank battle game featuring both single-player AI combat and networked two-player multiplayer. Built with Python and Pygame.

<p align="center">
  <em>Battle enemy tanks in a 3D arena with multiple weapons, power-ups, and tactical gameplay!</em>
</p>

---

## Features

- **3D Wireframe Graphics** - Classic vector-style 3D rendering
- **Single Player Mode** - Battle against AI-controlled enemy tanks
- **Networked Multiplayer** - Host or join two-player battles over LAN
- **Multiple Weapons**
  - Cannon (balanced damage and speed)
  - Minigun (rapid fire, lower damage)
  - Rockets (high damage, slow reload)
- **Power-Up System**
  - Health restoration
  - Speed boost
  - Cooldown reduction
  - Weapon pickups
- **Tactical Views**
  - Scope view with range finder
  - Minimap with enemy tracking
- **Three Difficulty Levels**
  - Woke (Easy)
  - Medium
  - Based (Hard)

---

## Installation

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)

### Quick Start

1. **Clone the repository**
   ```bash
   git clone https://github.com/jmrothberg/3D_Network_Tank.git
   cd 3D_Network_Tank
   ```

2. **Create a virtual environment (recommended)**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the game**
   ```bash
   python 3D_Network_Tank_Feb_4_25.py
   ```

### Dependencies

```
pygame
python-nmap
```

> **Note:** `python-nmap` requires nmap to be installed on your system for network scanning in multiplayer mode.
> - macOS: `brew install nmap`
> - Ubuntu/Debian: `sudo apt install nmap`
> - Windows: Download from [nmap.org](https://nmap.org/download.html)

---

## How to Play

### Game Modes

| Mode | Description |
|------|-------------|
| **Single Player** | Battle against AI tanks. Destroy all enemies to win! |
| **Two Player (Host)** | Start a server and wait for another player to join |
| **Two Player (Join)** | Connect to a hosted game using the host's IP address |

### Controls

| Key | Action |
|-----|--------|
| `↑` / `↓` | Move forward / backward |
| `←` / `→` | Rotate tank left / right |
| `Q` / `Z` | Raise / lower barrel |
| `Space` | Fire weapon |
| `H` | Toggle help screen |
| `Esc` | Exit game |

### HUD Elements

- **Scope View** (top-left) - Zoomed targeting view with crosshair and range finder
- **Minimap** (top-right) - Overhead view showing your position, enemies, and power-ups
- **Stats** (bottom-right) - Health, weapon, cooldown, speed, and score

### Power-Ups

| Color | Type | Effect |
|-------|------|--------|
| 🟠 Orange | Health | Restores HP |
| 🟣 Magenta | Cooldown | Faster firing rate |
| 🔵 Cyan | Speed | Increased movement speed |
| 🟣 Purple | Minigun | Rapid-fire weapon |
| 🩷 Pink | Rocket | High-damage launcher |
| ⚪ White | Cannon | Balanced standard weapon |

---

## Multiplayer Setup

### Hosting a Game

1. Select **"Two Player Host"** from the menu
2. Share your IP address (displayed on screen) with the other player
3. Wait for the other player to connect

### Joining a Game

1. Select **"Two Player (Join)"** from the menu
2. Enter the host's IP address
3. The game will automatically scan for available servers on your network

### Network Requirements

- Both players must be on the same local network (LAN)
- Port **65432** must be accessible (check firewall settings)
- Host's IP address is displayed when hosting

---

## File Structure

```
3D_Network_Tank/
├── 3D_Network_Tank_Feb_4_25.py      # Latest version (recommended)
├── 3D_Network_Tank_July_21_rockets.py # Alternative version
├── 3D_Network_Tank_July_19_doommaze.py # Experimental maze version
├── requirements.txt                  # Python dependencies
├── mixkit-arcade-game-explosion-2759.wav  # Sound effect
├── mixkit-explosive-impact-from-afar-2758.wav # Sound effect
└── README.md
```

---

## Difficulty Levels

| Setting | Woke (Easy) | Medium | Based (Hard) |
|---------|-------------|--------|--------------|
| Enemy Tanks | 3 | 5 | 10 |
| Enemy Speed | 0.5 | 1.0 | 2.0 |
| Enemy Health | 1000 | 2000 | 5000 |
| Player Health | 5000 | 2000 | 500 |
| Player Speed | 3.0 | 2.0 | 1.0 |

---

## Web Version

A browser-playable HTML5 version is also available:

**[Play Online](https://raw.githack.com/jmrothberg/Games/main/3D_Tank_Battle.html)** - No installation required!

The web version includes touch controls for mobile devices.

---

## Troubleshooting

### "No module named 'pygame'"
```bash
pip install pygame
```

### "No module named 'nmap'"
```bash
pip install python-nmap
# Also install nmap system package (see Installation section)
```

### Sound not working
Ensure the `.wav` files are in the same directory as the Python script.

### Can't connect in multiplayer
- Verify both players are on the same network
- Check that port 65432 is not blocked by firewall
- Try disabling VPN if active

---

## Contributing

Contributions are welcome! Feel free to:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Author

**Jonathan M. Rothberg**

- GitHub: [@jmrothberg](https://github.com/jmrothberg)

---

## Acknowledgments

- Sound effects from [Mixkit](https://mixkit.co/)
- Built with [Pygame](https://www.pygame.org/)

---

<p align="center">
  <strong>Destroy all enemy tanks and claim victory!</strong>
</p>
