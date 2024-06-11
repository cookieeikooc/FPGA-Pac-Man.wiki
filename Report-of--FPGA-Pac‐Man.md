# Introduction
You may not heard of this name, but you must have seen this game before. A Yellow PacMan eating dots, and four ghosts chasing after, with the signature "Wakka wakka" sound. Pac-Man is one of the most famous and best-selling video game in history. Pac-Man first appeared in 1980, Japan, as an arcade game. As the game started it's journey in America, it quickly went viral across the states, and became the most popular game in the 80s. We are now trying to simulate the original 80s arcade version of Pac-Man on the Nexys 4 DDR, which is a development board using the Artix-7™ FPGA from Xilinx®. The whole development process is very tough. With irresponsible and unproductive group members, it's barely possible to make every thing done all by myself, even though I've put all my effort, sacrificing my sleep time and my mental health.

# Design Process
## Materials
Hardware:
- [Nexys 4 DDR](https://digilent.com/reference/programmable-logic/nexys-4-ddr/start)
- Screen
- VGA cable

Software:
- [AMD Vivado](https://www.xilinx.com/products/design-tools/vivado.html) (RTL design in Verilog)
- [Xcode](https://developer.apple.com/xcode/) (C++ for data management)

## Work Assignment and Design Structure
Just two days before the demonstration day, one group member told me that he hasn't finish the code (only half finished), and the other said that he has done nothing on the last day. I have to reassign the whole process and pick up some of the undone tasks, contacting the TA for overdue request. Eventually a group member just disappear and the task was left undone though I've tried to cover up all their tasks. The design structures and the work assignment of the project is shown below:

![original design structures](https://github.com/cookieeikooc/FPGA-Pac-Man/assets/160454617/9e7d9567-fc3e-43dc-aa58-98fca87ce2da)
> Original

![reassigned design structures](https://github.com/cookieeikooc/FPGA-Pac-Man/assets/160454617/53d25ec1-ac90-442e-b6d0-9735f26b206a)
> Reassigned

Even with the new assignment and some tasks discarded, we still cannot present a playable game on screen. The one last piece of the project, PacMan was given four days before due day, I don't have enough time to fix all synthesis errors which had never shown before as I connect all modules together. The synthesis errors and debug details is provided at Synthesis Errors.

## Modules
### VGA
Unlike those 4:3 CRT monitor that had been widely used from 70s to early 2000, most of the monitors nowadays are 16:9, and mostly FHD or 4K. Due to the clock speed limit (1080p need the clock speed of 148.5 MHz, Which exceed the 100 MHz clock speed of the FPGA) and limited RAM size, we discover that the 720p (HD) is the most suitable choice for us, since it uses the clock speed at 74.25 MHz.
