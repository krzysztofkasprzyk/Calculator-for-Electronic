# E-calc · Number System Calculator

A Windows console calculator for working with binary, octal, hexadecimal and floating-point values. The code separates the menu, input handling, numeric representation and calculations.

**Technology stack** · C++, Visual Studio 2019, MSBuild, Windows console

## How it works

The menu captures the operation, the reader handles input and the number class represents values for the calculator. Following one conversion through those classes shows where input handling ends and the calculation begins.

## Build in Visual Studio

Open [E-calc.sln](E-calc.sln) in Visual Studio 2019 with the C++ desktop workload. Build the solution and launch the console application.

The solution selects [E-calc/E-calc.vcxproj](E-calc/E-calc.vcxproj). Follow [the entry point](E-calc/E-calc.cpp) into [Menu](E-calc/Menu.cpp), [Reader](E-calc/Reader.cpp), [Number](E-calc/Number.cpp) and [Calculator](E-calc/Calculator.cpp). The [standalone copy](archive/standalone/) preserves the alternative project files.

## Project photos and diagrams

![image](https://github.com/kkkasprzyk/Calculator-for-Electronic-/assets/56090710/91097b1c-2cb9-4f3b-beea-aca4b5a1986a)

![image](https://github.com/kkkasprzyk/Calculator-for-Electronic-/assets/56090710/15686fee-ff9c-427e-aa30-3be70828bd69)

![image](https://github.com/kkkasprzyk/Calculator-for-Electronic-/assets/56090710/e2f00c1e-28b5-4097-8c74-1926bd43da3e)
