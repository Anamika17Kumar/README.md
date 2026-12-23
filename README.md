# README.md
Water Storage Management System
A C++ console application for viewing water tank records, updating available water volumes, and reporting critical storage levels.
Files
`main.cpp`: menu, user input, and program entry point.
`WaterTank.cpp`: loading, updating, calculations, and reports.
`WaterTank.h`: tank data types and function declarations.
`water.txt`: input data file you must provide separately (not included in the corrected code ZIP).
Setup in Dev-C++
Extract `WaterTank\_Corrected.zip` into a folder, for example `WaterTankManagement`.
Put `main.cpp`, `WaterTank.cpp`, and `WaterTank.h` in the same folder. Confirm that the header is named `WaterTank.h`, not `WaterTank.h.txt`.
Create a C++ Console Application project in Dev-C++, saved in that folder.
Remove the default generated `main.cpp` from the project, if present.
Add the extracted `main.cpp`, `WaterTank.cpp`, and `WaterTank.h` to the project. Both `.cpp` files must be compiled.
Choose Execute > Rebuild All, then run the application.
Place `water.txt` in the program's working directory. If the program cannot open it, check the working directory in your run settings; it may differ from the source folder.
Do not remove `#include "WaterTank.h"` from either source file. If you see `WaterTank.h: No such file or directory`, check the actual file locations and capitalization. Adding a file to the project alone does not configure the header search path.
Compile from a terminal (alternative)
From the folder containing the three source files:
```sh
g++ -std=c++11 -Wall -Wextra main.cpp WaterTank.cpp -o WaterTankManagement
```
Run `WaterTankManagement` (or `WaterTankManagement.exe` on Windows) from the directory containing `water.txt`.
Input format
Each line of `water.txt` contains four comma-separated fields:
```text
TankID,Location,Capacity,WaterAvailable
101,Suva,1000,450
102,Lautoka,500,100
```
The first line above is a field description, not a CSV header to include in the file. The actual file should contain only data rows such as the last two lines. IDs must be unique nonnegative integers; capacities must be positive integers; available water must be between zero and capacity. Invalid rows are skipped with a warning. At most 100 tanks are loaded.
Menu
`1` Print water storage report, including total capacity, available water, overall percentage, lowest-percentage tank, and critical statistics.
`2` Update water volume by tank ID. Enter an absolute new volume between 0 and the tank's capacity.
`3` Print critical water storage list.
`0` Exit.
Storage status thresholds:
Critical: below 30% remaining.
Low: 30% to below 60% remaining.
Adequate: 60% or above.
Note: Updates affect the current program session only; the program does not save modified values back to `water.txt`.
Troubleshooting
`WaterTank.h: No such file or directory`: Place the header beside both `.cpp` files and verify the exact filename and include line.
`undefined reference`: Make sure `WaterTank.cpp` is included in the project build; choose Rebuild All.
`Source file not compiled`: Open the Compile Log and resolve the first compiler error, then rebuild.
`Could not open file 'water.txt'`: Put the data file in the program's working directory.
`No water tank records loaded`: Check the data file location and format.
Verification
The corrected code was compiled using GCC and exercised with sample data for reports, updates, critical listing, and exit. Your actual `water.txt` was not supplied for testing.
