# UIC Campus Navigation System

## Project Overview

This project is a campus navigation application made to help users find the shortest walking routes between buildings at the University of Illinois Chicago. The application uses real world  data from open street map to show campus buildings, walkways, and their connections.

The goal of this project was to apply data structures and algorithms to a real-world problem by creating a functional navigation system.

## Technologies Used

- C++
- OpenStreetMap
- JSON Data Processing
- Graph Data Structures
- Dijkstra's Algorithm
- Priority Queues
- Visual Studio Code
- Git and GitHub

## Development Process

The project was divided into three main stages:

1. Graph Implementation:Creating a weighted graph using an adjacency list to represent buildings, walkways, and connections across campus.

2. Data Processing: Reading JSON data containing buildings, waypoints, and footpaths, and converting the information into vertices and edges within the graph.

3. Pathfinding: Implementing Dijkstra's algorithm to calculate the shortest walking path between two locations using the distances between connected vertices.

## Challenges and Solutions

One challenge I faced during this project was connecting campus buildings to nearby walking paths. Since the buildings were not directly connected to the footpaths in the original map data, I had to create additional connections based on the distance between them.

Another challenge was implementing Dijkstra's algorithm and making sure it returned the shortest path between two locations. Breaking the problem into smaller steps and testing each part separately helped me understand the algorithm and identify errors.

## Results and Reflection

The final application lets users to pick two campus buildings and know the shortest walking route on an interactive map.

Through this project, I gained a better understanding of graphs, priority queues, and JSON data processing. 

In the future, I would like to improve the application by adding estimated walking times, alternative routes, and wheelchair-accessible paths.

## Project Screenshot

![UIC Campus Navigation System](screenshot.jpeg)

The application displaying the shortest walking route between two buildings on the UIC campus.

## Video Demonstration

A walkthrough demonstrating the navigation system and its pathfinding functionality.

[Youtube Video Demonstration](https://www.youtube.com/watch?v=Pm5Y7LCsgjI)

[Back up Video Demonstration (Google Drive)](https://drive.google.com/file/d/1xX7w8a2Npd8ReJomZdL5Smv4Now9KI1p/view?usp=sharing)




