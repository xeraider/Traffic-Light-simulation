# Traffic Light Simulation

A Python-based traffic intersection simulation developed as part of **ENGEN103**. The project models a four-way intersection with traffic entering from the North, East, South and West roads. Cars are generated with random entry roads and intended directions, while traffic-light objects represent the signals controlling each approach.

The simulation displays the traffic lights, cars waiting in each lane, elapsed time and total number of cars generated in the terminal.

## Features

- **Four-way intersection** – Models North, East, South and West approaches.
- **Random car generation** – Creates cars with a randomly selected entry road and intended direction.
- **Multiple travel directions** – Cars can be assigned to turn left, turn right or travel straight.
- **Traffic-light representation** – Tracks red, orange and green signals, including corresponding turning signals.
- **Terminal display** – Shows the traffic-light states and cars in each lane.
- **Thread-based simulation structure** – Uses Python threads for display, car processing, timer and traffic-signal tasks.
- **Automatic car replenishment** – Generates another random group of cars when all four lanes are empty.
- **Simulation statistics** – Displays elapsed time and the total number of cars generated.

## Technologies Used

- **Python 3** – Main programming language.
- **threading** – Runs separate simulation tasks concurrently.
- **termcolor** – Adds colour to traffic-light output in the terminal.
- **random** – Generates random cars, entry roads, directions and group sizes.
- **time** – Controls delays and tracks elapsed simulation time.

## Project Structure

```text
Traffic-Light-simulation/
│
├── cars.py          # Car class and car direction representation
├── controllers.py   # Traffic-light controller class
├── lights.py        # Traffic-light states and display methods
├── simulator.py     # Main simulation, car generation and display
└── README.md        # Project documentation
```

## Requirements

- Python 3 installed.
- `termcolor` Python package.
- A terminal that supports ANSI colour output.

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/xeraider/Traffic-Light-simulation.git
cd Traffic-Light-simulation
```

### 2. Install dependencies

```bash
python -m pip install termcolor
```

### 3. Run the simulation

```bash
python simulator.py
```

On some systems, use `python3` instead:

```bash
python3 simulator.py
```

## How It Works

### 1. Car generation

The `generateCars()` function creates cars and assigns each one:

- A name.
- An entry road (North, South, East or West).
- A travel direction (Left, Right or Straight).

Each car is added to the corresponding road's lane.

### 2. Traffic-light management

The `Traffic` class in `lights.py` stores the state of the standard and turning signals. It provides methods to switch individual lights on or off, reset all signals and retrieve the current signal states.

The `Controller` class in `controllers.py` associates a traffic-light object with one of the four road directions.

### 3. Car movement

The simulator checks the traffic-light state and processes cars in each lane. Depending on the active signals, cars are removed from the lane according to their intended direction.

### 4. Terminal display

The simulation displays the traffic-light layout, the cars currently waiting in each lane, elapsed time and total cars generated.

### 5. Automatic replenishment

When all four lanes become empty, the simulator generates a new random group of cars.

## Current Development Status

The repository contains the main simulation structure, car and traffic-light classes, terminal display and threaded task setup.

**Traffic-light sequencing is not yet fully implemented.** In the current source code, `lightSignals()` contains a placeholder, and the controller's `allCycle()` method is only a partial example. As a result, the complete automated traffic-light cycle should not be considered finished.

The simulation also uses `os.system('clear')` to refresh the terminal, which is intended for Unix-like environments. Windows users may need to adapt this command to `cls`.

## Course Project

Developed as part of **ENGEN103**.

## License

No licence is currently specified in this repository.
