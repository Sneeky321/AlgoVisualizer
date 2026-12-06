# AlgoVisualizer

AlgoVisualizer is a Java desktop application that visualizes popular algorithms through interactive animations. It helps users understand how sorting, graph traversal, and searching algorithms work step by step.

## Features

### Sorting Algorithms

Visualize the following sorting algorithms:

- **Bubble Sort**
- **Insertion Sort**
- **Selection Sort**
- **Merge Sort**

Features:
- Generate random arrays.
- Adjust animation speed.
- Visualize comparisons, swaps, and writes.
- Track the number of comparisons, swaps, writes, and execution time.

### Graph Algorithms

Visualize graph traversal algorithms:

- **Breadth-First Search (BFS)**
- **Depth-First Search (DFS)**

Features:
- Generate random connected graphs.
- Adjust the number of vertices.
- Watch the traversal process step by step.
- Highlight visited, currently visited, and unvisited vertices.

### Search Algorithms

Visualize searching algorithms:

- **Linear Search**
- **Binary Search**

Features:
- Generate arrays with random values.
- Choose the array size.
- Enter a custom target value.
- Watch the search process step by step.
- Track the number of comparisons and execution time.

Binary Search automatically sorts the array before starting the search.

### Algorithm Guide

The application also includes an information panel with descriptions of the implemented algorithms and their time complexities.

## Screenshots

### Main Menu
![Main Menu](screenshots/Menu.png)

### Sorting Algorithms

![Sorting Algorithms](screenshots/sort.png)

### Graph Algorithms
![Graph Algorithms](screenshots/graph.png)

### Search Algorithms
![Search Algorithms](screenshots/search.png)

## Technologies

- Java 21
- Java Swing
- Apache Maven
- Object-Oriented Programming
- Event-driven animations using Swing Timer

## Requirements

- JDK 21 or later
- Apache Maven

## Running the Application

1. Clone the repository:

```bash
git clone https://github.com/Sneeky321/AlgoVisualizer.git
```

2. Navigate to the project directory.

3. Build the project using Maven:

```bash
mvn clean compile
```

4. Run the `Main.java` class located in the `algovisualizer` package using your IDE.

## Purpose

This project was created to practice implementing algorithms and data structures in Java, explore event-driven programming, and develop a graphical user interface using Java Swing.
