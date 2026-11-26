# TOWER-BLOXX-FOR-ARM64
PORT OF THE JAVA PHONE GAME TOWER BLOXX MEANT FOR ARM64 DEVICES. 
Tower Bloxx — Native ARM64 Port
A native, high-performance ARM64 reimplementation of the classic one-button skyscraper puzzler Tower Bloxx (Digital Chocolate Helsinki, 2005).
No emulators. No wrappers. Just pure, compiled-for-ARM64 code stacking floors, chasing combos, and building a megalopolis directly on your device.

https://via.placeholder.com/800x400?text=Replace+with+your+Tower+Bloxx+screenshot

📖 About the Game
Tower Bloxx is the award-winning mobile puzzle game that proved a single button could carry an entire obsession. Developed by Digital Chocolate’s Helsinki studio—the team formerly known as Sumea—and released in December 2005, it went on to win the 2005 Mobie Award for Best Puzzle Game. On certain Nokia phones it shipped under the alternate title City Bloxx, but the swinging crane and the skyline were unmistakable.

Described by its own creators as “Tetris meets Sim City,” Tower Bloxx asks you to do two things: drop floors with perfect timing, then puzzle out where those finished towers belong in a growing city.

This project is a ground-up native ARM64 port of that mobile classic. It preserves the deceptively simple crane-dropping rhythm and the spatial logic of the city grid, while replacing the J2ME runtime with a lean native engine built for ARM64 hardware.

🎮 Gameplay Explained
The goal of Tower Bloxx is to build the tallest, straightest towers possible—then use them to grow the most populated city you can manage.

Mechanic	How it works
The Drop	Each floor swings from a crane, back and forth. You press one button to release it. Better alignment means a taller, more stable tower; poor drops make the tower sway and the next placement harder.
Combo & Population	Stack floors accurately and quickly to trigger combos, which attract more Tower Toons—the little residents who move into your building.
Quick Game	Pure survival stacking: build the tallest tower you can. The run ends after three missed drops.
City-Building Mode	Finished towers are placed onto a city grid. This is the real puzzle: fit as many high-value buildings into limited slots as possible.
Tower Types & Placement Rules	You unlock 10-, 20-, 30-, and 40-floor towers. Each has stricter placement requirements: 10-floor towers go anywhere, while higher tiers must sit next to lower-level buildings—the 40-floor tower needs the full set surrounding it.
The Roof	A tower isn’t finished until you drop the roof on top. That completed building is then yours to place in the city.
Failure State	Drop floors too close to the edge and the tower may collapse, potentially taking finished floors down with it. Too many bad drops and construction is aborted for safety.
The magic is in the tension between the two layers: the reflex-driven crane drop feeds the slow, thoughtful city puzzle.

⚡ Why a Native ARM64 Port?
This is not an emulator or a compatibility layer. The game logic has been recompiled and optimized to run directly on ARM64 CPUs (Apple Silicon, modern Android devices, ARM64 Linux handhelds, etc.).

What that means for you:

Frame-perfect timing — the crane’s swing and the drop window are tied to native frame pacing, not an emulator’s best effort.

Instant one-button response — no Java ME input lag between your press and the floor release.

Crisp skyline at any resolution — from a phone screen to a desktop monitor, the towers and Tower Toons render sharply.

Native save system — your city layout and quick-game bests are stored locally in a modern, portable format.

Touch, keyboard, and gamepad ready — the one-button design translates beautifully to any input method.

🕹️ Controls
Action	Touch / Mouse	Keyboard	Gamepad
Drop floor / Confirm	Tap	Space / Enter	A / Cross
Place tower in city	Tap grid slot	Arrow keys + Enter	D-pad / Left stick
Pause / Menu	On-screen button	Esc	Start / Options
Retry (Quick Game)	On-screen button	R	Y / Triangle
(Keyboard shortcuts are remappable in the settings menu.)

🛠️ Building from Source
Prerequisites
A C/C++ toolchain targeting ARM64 (e.g., aarch64-linux-gnu-gcc, Clang with --target=aarch64-linux-gnu, or Xcode for Apple Silicon).

CMake 3.20+ (or your preferred build system).

SDL2 or a comparable native windowing/input library.

Quick build (Linux ARM64)
bash
git clone https://github.com/yourusername/tower-bloxx-arm64.git
cd tower-bloxx-arm64
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release
make -j$(nproc)
./tower-bloxx
Cross-compiling for Apple Silicon (macOS)
bash
cmake .. -DCMAKE_OSX_ARCHITECTURES=arm64 -DCMAKE_BUILD_TYPE=Release
make -j$(sysctl -n hw.ncpu)
Note: Replace yourusername with your actual GitHub username. If you use a different build system (Makefile, Meson, etc.), adjust the instructions accordingly.

📦 Downloads
Pre-built binaries are available on the Releases page.

Platform	Architecture	Format
Linux	ARM64	.tar.gz
macOS	Apple Silicon (ARM64)	.app / .dmg
Android	ARM64-v8a	.apk
🙏 Credits
Original Game: Tower Bloxx (2005) by Digital Chocolate Helsinki (formerly Sumea), published by Digital Chocolate. Executive Producer: Trip Hawkins.

Native ARM64 Port: [Your Name / Your Handle]

Special Thanks: The Digital Chocolate Helsinki team for proving that one button is enough, and the J2ME preservation community for keeping the era alive.

This is a fan-made preservation project. It is not affiliated with or endorsed by Digital Chocolate or any successor rights holders.

📄 License
The source code of this native port is released under the MIT License.
The original game assets and design remain the property of their respective copyright holders. This project is intended for educational and preservation purposes only.

⭐ Contributing
Found a bug? Want to add a city-layout editor, a replay system for perfect runs, or controller remapping?
