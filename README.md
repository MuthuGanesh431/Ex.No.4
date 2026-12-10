# Ex.No.4-EXP 4 Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting
### DATE: 10/12/2026                                                                           
### REGISTER NUMBER : 212225040267
### Aim: 
To write the prompt for the following prompt types and compare that with different AI tools and evaluate that using any one evaluation method (Ex. Rubrics). Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting 

### Scenario: AI-Based Drone Navigation and Obstacle Avoidance

An autonomous drone needs to travel from a starting point to a destination while avoiding obstacles such as trees and buildings. The system uses GPS, cameras, sensors and Artificial Intelligence to detect obstacles, monitor battery levels and select suitable navigation routes.

### Main Objectives
- Improve drone navigation accuracy.
- Detect obstacles during navigation.
- Enable autonomous navigation.
- Monitor battery levels and environmental conditions.
- Improve navigation safety through intelligent route planning.

## 1. Zero-Shot Prompting

Definition
Zero-shot prompting is a technique in which an AI model is given a task without providing any examples.

### Prompt
```text
You are helping a company develop an AI-based drone navigation system.

An autonomous drone needs to travel from Point A to Point B
while avoiding obstacles such as trees and buildings.

Design a drone navigation solution that detects obstacles,
monitors flight conditions and selects a suitable route.

Explain the required sensors, working process and benefits.
```

Chatgpt:

An AI-based drone navigation system helps an autonomous drone travel from Point A to Point B while avoiding obstacles such as trees and buildings. It uses sensors like cameras to identify obstacles, LiDAR to measure distance, GPS to identify location, IMU to monitor speed and direction, and battery sensors to check battery level. First, GPS identifies the starting point and destination. Cameras and LiDAR detect obstacles, while AI analyses the collected information and monitors flight conditions. Based on this information, AI selects a suitable safe route and updates it whenever obstacles are detected. Finally, the drone follows the selected route and reaches its destination. This system improves flight safety, avoids collisions, saves time and battery power, and reduces human intervention.


Copilot:

An AI-based drone navigation system uses sensors such as LiDAR, cameras, GPS, and IMU to safely travel from Point A to Point B. The sensors continuously detect obstacles like trees and buildings, monitor flight conditions such as wind and battery level, and send data to an AI processor. Using path-planning algorithms, the system selects the safest and most efficient route and can automatically reroute when new obstacles are detected. This improves safety, reduces collisions, saves energy, and enables reliable autonomous flight.

Purpose
To test how AI generates a solution without any examples or additional guidance.

## 2. Few-Shot Prompting

Definition
Few-shot prompting provides a few examples before asking AI to solve a new problem.

### Prompt
```text
You are a drone navigation consultant.

Example 1:
Problem: A drone encounters a tree.
Solution: Use obstacle detection sensors to identify
the tree and select an alternative route.

Example 2:
Problem: A drone has a low battery level.
Solution: Monitor battery status and recommend returning
to a suitable landing location.

Example 3:
Problem: A drone loses accurate location information.
Solution: Use GPS and navigation sensors to improve
location estimation.

Now solve this problem:

An autonomous drone needs to travel from Point A to Point B.
It encounters obstacles and has limited battery capacity.

Suggest a suitable drone navigation solution.
```

ChatGPT:

Problem: An autonomous drone needs to travel from Point A to Point B while encountering obstacles and having limited battery capacity.

Solution: Use AI-based obstacle detection sensors such as cameras and LiDAR to identify obstacles and select a safe alternative route. Monitor battery levels continuously using battery sensors. AI should select an energy-efficient route and recommend returning to a suitable landing location if the battery becomes low. This improves flight safety, saves battery power and ensures reliable navigation.

Copilot:

Problem: An autonomous drone needs to travel from Point A to Point B. It encounters obstacles and has limited battery capacity.

Solution: Use LiDAR, cameras, and ultrasonic sensors to detect obstacles such as trees and buildings and automatically select a safe alternative route. Continuously monitor the battery level and calculate an energy-efficient path to the destination. If the battery becomes too low, the system should recommend returning to the nearest safe landing location or charging station. This ensures safe navigation, avoids collisions, and maximizes flight efficiency.


Purpose
To evaluate how providing examples improves the relevance and consistency of AI responses.


## 3. Chain of Thought Prompting

Definition
Chain of Thought prompting encourages AI to approach a problem through a sequence of logical steps.

### Prompt
```text
Analyse the following drone navigation problem.

An autonomous drone needs to travel from Point A to Point B.
It encounters obstacles such as trees and buildings.

Develop a drone navigation solution.

Organize your answer into these steps:

1. Identify the main navigation problems.
2. Identify the required sensors.
3. Explain how data is collected.
4. Explain how obstacles are detected.
5. Describe how an alternative route is selected.
6. Suggest methods to monitor battery levels.

Provide a final solution.
```

ChatGPT:

AI-Based Drone Navigation Solution
1. Main Navigation Problems:
- Trees and buildings as obstacles.
- Difficulty selecting a safe route.
- Limited battery capacity.
2. Required Sensors:
- Camera – Detects obstacles.
- LiDAR – Measures distance.
- GPS – Tracks location.
- IMU – Monitors movement.
- Battery Sensor – Checks battery level.
3. Data Collection:

Sensors continuously collect location, movement, obstacle and battery information.

4. Obstacle Detection:

AI analyses camera images and LiDAR data to identify trees and buildings.

5. Alternative Route Selection:

AI selects a safe alternative route to avoid obstacles and updates the route when needed.

6. Battery Monitoring:

Battery sensors monitor power levels and recommend returning to a safe landing location when the battery is low.

Final Solution:

The AI-based drone navigation system detects obstacles, monitors battery levels and selects a safe, energy-efficient route to travel from Point A to Point B.

Copilot:

An autonomous drone can navigate from Point A to Point B by using GPS, LiDAR, cameras, and battery sensors. These sensors continuously collect location, obstacle, and battery data. The LiDAR and cameras detect obstacles such as trees and buildings, while GPS tracks the drone's position. An AI system processes this information to identify obstacles and automatically calculate a safe alternative route. At the same time, battery sensors monitor the remaining power and provide alerts if the battery becomes low, allowing the drone to return to a safe landing location if necessary. This ensures safe, efficient, and reliable navigation.



Purpose
To evaluate the ability of AI to organize a complex engineering problem into logical steps.

## 4. Persona Pattern

Definition
Persona Pattern assigns a specific role or identity to AI so that it responds from that professional perspective.

### Prompt
```text
Act as a senior drone navigation engineer.

A company wants to develop an autonomous drone
that can travel between different locations
while avoiding obstacles such as trees and buildings.

Design an AI-based drone navigation system.

Explain the hardware components, sensors, onboard controllers,
obstacle detection system, route planning and battery monitoring.
```


ChatGPT:

An AI-based drone navigation system uses hardware components such as motors, propellers, batteries and flight controllers to operate the drone. It uses sensors like cameras to detect trees and buildings, LiDAR to measure obstacle distance, GPS to track location, IMU to monitor movement and battery sensors to check power levels. The onboard controller processes sensor data and controls the drone's movement. AI analyses the surroundings, detects obstacles and selects a safe alternative route from Point A to Point B. Battery monitoring helps estimate remaining power and recommends returning to a safe landing location when the battery is low. This system improves flight safety, avoids collisions and provides efficient autonomous navigation.

Copilot:

An AI-based drone navigation system uses a flight controller, onboard computer, GPS, LiDAR, cameras, and battery sensors to enable autonomous flight. The sensors collect real-time location and environmental data, while AI algorithms detect obstacles such as trees and buildings and create safe alternative routes. The flight controller executes navigation commands, and battery monitoring continuously tracks power levels to ensure the drone can reach its destination safely or return to a landing point when necessary. This results in safe, efficient, and reliable navigation between locations.


Purpose
To evaluate how assigning a professional role influences the technical quality and relevance of AI responses.

## 5. Reverse Prompting

Definition
Reverse prompting is a technique in which AI is given a desired output and asked to generate a suitable prompt to achieve that output.

### Prompt
```text
I want to develop an AI-based Drone Navigation System.

The desired output should contain:

- Suitable navigation sensors.
- GPS-based location monitoring.
- Real-time obstacle detection.
- Autonomous route planning.
- Battery level monitoring.
- Environmental condition monitoring.
- Navigation safety methods.

Generate a detailed and well-structured prompt
that can produce this complete drone navigation solution.
```

ChatGPT:

Generated Prompt:

"Act as an autonomous drone navigation specialist.

Design an AI-based drone navigation system.

Include:
1. Suitable GPS modules and obstacle detection sensors.
2. Onboard controllers and processing technologies.
3. Real-time navigation architecture.
4. Computer vision for obstacle detection.
5. AI-based route planning.
6. Battery and environmental monitoring.
7. Navigation safety methods.

Present the solution with architecture, components,
working principles and expected benefits."

Copilot:

Act as an AI drone navigation expert. Design an AI-based Drone Navigation System that enables autonomous flight from Point A to Point B. Include suitable sensors (GPS, LiDAR, cameras, IMU, and battery sensors), GPS-based location monitoring, real-time obstacle detection, autonomous route planning, battery level monitoring, environmental condition monitoring (wind, temperature, and weather), and navigation safety methods. Explain how the sensors collect data, how AI detects and avoids obstacles, how routes are optimized, and how battery and environmental conditions are monitored to ensure safe, efficient, and reliable drone navigation.

Purpose
To evaluate the ability of AI to generate effective prompts from desired engineering requirements.


## 6. Graph Prompting

Definition
Graph Prompting represents information using nodes and relationships. It helps AI understand how different components are connected.

### Prompt
```text
Consider the following graph representation
of an AI-based Drone Navigation System.

Nodes:
N1: Drone
N2: GPS Module
N3: Camera
N4: Obstacle Detection Sensors
N5: Onboard Controller
N6: AI Navigation System
N7: Route Planning Module
N8: Battery Monitoring System
N9: Navigation Controller

Relationships:
Drone -> GPS Module
Drone -> Camera
Drone -> Obstacle Detection Sensors
GPS Module -> Onboard Controller
Camera -> Onboard Controller
Obstacle Detection Sensors -> Onboard Controller
Onboard Controller -> AI Navigation System
AI Navigation System -> Route Planning Module
Battery Monitoring System -> Navigation Controller
Route Planning Module -> Navigation Controller
Navigation Controller -> Drone

Explain how these components work together
to support autonomous drone navigation.
```

ChatGPT:

1. Drone: Main flying platform.
2. GPS Module: Provides location information.
3. Camera: Captures surrounding images.
4. Obstacle Detection Sensors: Identify nearby objects.
5. Onboard Controller: Processes sensor information.
6. AI Navigation System: Analyses collected information.
7. Route Planning Module: Selects a suitable path.
8. Battery Monitoring System: Tracks battery capacity.
9. Navigation Controller: Controls drone movement.

Copilot:

The Drone collects location and obstacle data through the GPS, Camera, and Obstacle Detection Sensors. This information is processed by the Onboard Controller and analyzed by the AI Navigation System to detect obstacles and plan a safe route. The Route Planning Module generates the best path, while the Battery Monitoring System tracks power levels. The Navigation Controller combines route and battery information and sends commands to the drone, enabling safe and autonomous navigation to the destination.

Purpose
To evaluate how AI understands relationships and information flow between different engineering components.


## 7. Active Prompting

Definition
Active Prompting is an interactive technique in which AI identifies missing information and asks relevant questions before generating a final solution.

### Prompt
```text
You are a drone navigation consultant.

A company wants to implement an AI-based
drone navigation system.

Before suggesting a solution, ask five questions about:

1. Type and purpose of the drone.
2. Required navigation distance.
3. Existing GPS, cameras and sensors.
4. Battery capacity and flight duration.
5. Environmental conditions and obstacle types.

Wait for my answers before designing the final solution.

Based on my answers, recommend suitable sensors,
onboard controllers and route planning methods.
```

ChatGPT:

Please answer these five questions before I design the drone navigation system.

1. Drone Type: Delivery, surveillance, agricultural or rescue drone?

2. Navigation Distance: Short (1–2 km), medium (2–10 km) or long (10+ km)?

3. Available Sensors: GPS, camera, LiDAR, ultrasonic or IMU?

4. Battery: What is the battery capacity and required flight duration?

5. Environment: Urban areas, forests, agricultural fields or mixed environments?

Based on your answers, I'll recommend suitable sensors, onboard controllers and AI route-planning methods.


Copilot:

Please answer these 5 questions:

What is the drone's purpose (delivery, surveillance, agriculture, etc.)?
What distance will it travel?
What sensors are already available (GPS, camera, LiDAR, etc.)?
What is the battery capacity or flight time?
What environment will it operate in, and what obstacles must it avoid?

Based on your answers, I will recommend suitable sensors, controllers, and route-planning methods.


Purpose
To evaluate how AI collects missing information and generates solutions based on user requirements.

### Result Analysis

- Zero-shot Prompting provides direct answers without examples.
- Few-shot Prompting improves responses using examples.
- Chain of Thought helps solve problems step by step.
- Persona Pattern generates role-based responses.
- Reverse Prompting helps create effective prompts.
- Graph Prompting represents information visually.
- Active Prompting collects missing information before generating a solution.

### Comparison of AI Tools

| Prompt Technique | ChatGPT | Microsoft Copilot |
|---|---|---|
| Zero-shot | ChatGPT provided a clear and detailed explanation of the Smart Irrigation system. | Copilot provided a concise explanation with relevant examples. |
| Few-shot | ChatGPT followed the given examples and identified the correct pump action. | Copilot applied the examples correctly and gave a direct answer. |
| Chain of Thought | ChatGPT explained the water management process in a logical sequence. | Copilot provided practical steps with a focus on saving water. |
| Persona | ChatGPT suggested suitable sensors and explained their functions clearly. | Copilot gave practical sensor recommendations with real-world applications. |
| Reverse Prompting | ChatGPT generated a well-structured prompt covering all the required report sections. | Copilot generated a short and organized prompt with the main requirements. |
| Graph Prompting | ChatGPT presented the irrigation process in a clear flowchart structure. | Copilot provided a simple flow with understandable decision steps. |
| Active Prompting | ChatGPT asked relevant questions to understand the project requirements. | Copilot asked practical questions to collect information before suggesting a solution. |



### Evaluation:

| Evaluation Criteria | ChatGPT | Microsoft Copilot |
|---|---|---|
| Reasoning | Provided detailed explanations and logical step-by-step answers. | Provided practical reasoning and concise solutions. |
| Correctness | Gave technically relevant information and suitable suggestions. | Gave relevant information with practical recommendations. |
| Token Usage | Used more tokens when providing detailed explanations. | Generally used fewer tokens with shorter responses. |

# Result: 
The various types of Prompts are executed successfully with generated the report.
