# Langton's Ant MATLAB Application

An interactive MATLAB App Designer application that simulates **Langton's Ant**, a cellular automaton demonstrating how complex emergent patterns can arise from simple behavioral rules.

Developed as a collaborative academic project for **EEE 4416 – Simulation Lab** at the **Islamic University of Technology (IUT)**.

## Project Overview

This project implements an interactive simulation of Langton's Ant on a two-dimensional grid. Users can configure the grid dimensions and simulation steps while observing the ant's movement and the evolution of cell states in real time.

The application features a graphical user interface developed using MATLAB App Designer.

## Features

- Interactive two-dimensional grid simulation.
- Configurable grid size.
- User-defined simulation steps.
- Real-time visualization of ant movement.
- Start, pause, resume, stop, and refresh controls.
- Automatic boundary handling through wraparound indexing.
- Dynamic grid visualization using MATLAB's `imagesc` function.

## Langton's Ant Algorithm

Langton's Ant is a cellular automaton governed by two fundamental rules:

1. When the ant encounters one cell state, it turns 90° in one direction, flips the cell state, and moves forward.
2. When the ant encounters the other cell state, it turns 90° in the opposite direction, flips the cell state, and moves forward.

By repeatedly applying these rules, the ant generates complex spatial patterns from a simple initial configuration.

## Implementation

The application was developed using MATLAB App Designer and object-oriented programming principles.

The main application class inherits from `matlab.apps.AppBase`.

### Core Components

- Grid initialization and management.
- Ant position and direction tracking.
- Step-by-step movement simulation.
- Cell-state modification.
- Direction control.
- Boundary handling using modulo-based indexing.
- Real-time graphical visualization.
- GUI event handling and callback functions.
- Simulation pause and resume functionality.

### Initial Configuration

- The ant starts at the center of the grid.
- The initial direction is upward.
- The grid contains two possible cell states.
- Boundary crossing is handled through wraparound indexing.

## Graphical User Interface

The MATLAB application provides the following controls:

| Component | Function |
|---|---|
| UIAxes | Displays the simulation grid |
| Start | Begins the simulation |
| Pause/Resume | Pauses or resumes execution |
| Stop | Stops the simulation |
| Refresh | Resets the simulation |
| Grid Size | Configures grid dimensions |
| Number of Steps | Sets the simulation duration |

## Visualization

The simulation uses MATLAB's `imagesc` function to display the two-dimensional grid.

A custom colormap distinguishes the two cell states, while the visualization is updated during the ant's movement.

## Technologies and Concepts

**Software and Languages**
- MATLAB
- MATLAB App Designer

**Technical Concepts**
- Cellular Automata
- Object-Oriented Programming
- Matrix Manipulation
- Algorithm Design
- GUI Development
- Event-Driven Programming
- Callback Functions
- Real-Time Simulation
- Data Visualization

## Repository Structure

```text
langtons-ant-matlab-app/
│
├── README.md
├── app/
│   └── Langtons_Ant_App.mlapp
├── docs/
│   └── Langtons_Ant_Project_Report.pdf
└── screenshots/
    ├── main_interface.png
    └── simulation_result.png
```

## How to Run

1. Clone or download this repository.
2. Open MATLAB.
3. Navigate to the `app/` directory.
4. Open `Langtons_Ant_App.mlapp` using MATLAB App Designer.
5. Run the application.
6. Configure the grid size and simulation steps.
7. Start the simulation and explore the resulting patterns.

**Requirement:** MATLAB with App Designer support.

## Course Information

- **Course:** EEE 4416 – Simulation Lab
- **Institution:** Islamic University of Technology (IUT)
- **Project Type:** Collaborative Academic Project
- **Platform:** MATLAB App Designer

## Team Contributions

This project was developed collaboratively as part of the EEE 4416 Simulation Lab course.

Individual contributions and responsibilities should be acknowledged here.

## Learning Outcomes

Through this project, we explored:

- Implementation of cellular automata.
- Development of interactive MATLAB applications.
- Object-oriented programming in MATLAB.
- Real-time simulation and visualization.
- Algorithm implementation and debugging.
- GUI design and event-driven programming.

## Acknowledgment

Developed as part of the undergraduate coursework at the Islamic University of Technology (IUT).
