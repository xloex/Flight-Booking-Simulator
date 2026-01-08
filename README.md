# Flight Booking Simulator

A console-based application developed in Java that simulates a flight reservation system. The project manages flights, passenger records, and bookings using Object-Oriented Programming (OOP) principles.

## System Requirements

To compile and run this project, you will need:

1. **JDK (Java Development Kit):** Version 8 or higher (OpenJDK or Oracle JDK).
2. **Git:** To clone the repository.

## How to Clone the Project
> **Disclaimer:** Before running the command below, ensure you have navigated in your terminal to the specific folder where you want this project to live (e.g., `Documents/Projects`). Use the `cd` command to change directories first.

```bash
git clone https://github.com/xloex/Flight-Booking-Simulator.git
cd Flight-Booking-Simulator
```

## Compilation
To compile the Java source files, use the following command in your terminal:
### Windows / Powershell
```Powershell
javac -d out $(Get-ChildItem -Recurse src -Filter *.java | ForEach-Object { $_.FullName })
```
### macOS / Linux
```Powershell
javac -d out $(find src -name "*.java")
```

This will create a new directory called **out** where all .class files will remain with the same folder hierarchy for a clean compilation. 

## Running the application
To run the program, use de following comand.
```Powershell
java -cp out Main
```

## Note on this fork
This repository is a fork managed by me as a **project collaborator**. I am responsible for implementing a clean up of the project and also translating the README to English.

> **Main Project:** [https://github.com/Emirq00/ProyectoFinalPOO.git](https://github.com/Emirq00/ProyectoFinalPOO.git)
