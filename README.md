# COP3003 Final Project – TipTally

### Requirements

C++ compiler supporting C++20

CMake 3.16 or newer

Qt 6 Widgets

rapidcsv library

### Installation

Install CMake and Qt 6 using Homebrew:

brew install cmake qt

The project also uses rapidcsv for CSV handling. Make sure the rapidcsv header is included in the project.

### Building and Running

Open a terminal in the project directory.

Configure the project:

cmake -S . -B build

Build the application:

cmake --build build

Run the application:

./build/cop3003final

### Debugging Evidence
<img width="1600" height="1541" alt="image" src="https://github.com/user-attachments/assets/73a3177a-f2b0-4d1e-90eb-feb5b74bf0ca" />
<img width="1560" height="876" alt="image" src="https://github.com/user-attachments/assets/631d52f8-4686-4c81-b85f-e0a7659131e3" />
investigated how TipTally handles invalid input originally would add a shift. Used the debugger and paused it in MainWindow::addShiftFromInputs() corrected and when prompted with a new test the GUI displays “Enter a valid tip out”

### AI Disclosure

We used AI during development to help debug some of the more complicated parts of the code and to better understand how to work with Qt 6 Widgets. We also used it to understand and troubleshoot issues as they came up throughout the project.
