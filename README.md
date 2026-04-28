# URSim Docker Environment (UR5e)

This project provides a Dockerized environment for the Universal Robots Simulator (URSim), specifically configured for the **UR5e** robot.

## Features
- **URSim e-Series**: Latest official software version.
- **Web Interface**: Built-in VNC server (noVNC) for browser access.
- **Persistence**: Your programs are saved in the local `./programs` directory.
- **Interface Exposure**: All major robot interfaces (RTDE, Dashboard, Primary/Secondary) are exposed.

## Quick Start

### 1. Start the Simulator
Run the following command in your terminal:
```bash
docker compose up -d
```

### 2. Access the Teach Pendant
Open your web browser and navigate to:
[http://localhost:6080/vnc.html](http://localhost:6080/vnc.html)

Click **Connect** to see the virtual teach pendant.

### 3. Stop the Simulator
To stop the container:
```bash
docker compose down
```

---

## "Hello World" Pick-and-Place Walkthrough

We have included a sample script `hello_world.script` in the `programs` folder. Here is how to run it:

1. **Power on the robot**: On the Teach Pendant GUI, click the red button (bottom left) and select **ON** then **START**.
2. **Load the script**:
   - Go to **Program Robot** -> **Load Program**.
   - Navigate to `/ursim/programs` (this maps to your local `./programs` folder).
   - Select `hello_world.script`.
3. **Run**: Press the **Play** button on the bottom control bar.

### Motion Types Explained
- **MoveJ (Move Joint)**: Moves the robot based on joint angles. It is the most natural way for the robot to move between two points without caring about the path shape. Use this for fast movements in "free space".
- **MoveL (Move Linear)**: Moves the Tool Center Point (TCP) in a perfectly straight line between points. Use this when you need a predictable path, such as approaching a part or avoiding obstacles close to the tool.
- **MoveP (Move Process)**: Ensures a constant TCP speed and smooth transitions (blends) between points. This is typically used for tasks like glueing, welding, or painting.

---

## How to use URScript
URScript is the low-level programming language used by Universal Robots.

### Writing a Script
You can create a `.script` file in the `./programs` folder. A basic structure looks like this:
```python
def my_program():
  # Your logic here
  movej([0,0,0,0,0,0])
end

my_program()
```

### Loading a Script
When you load a `.script` file via the UI, URSim executes it as a "one-shot" program. For more complex logic that integrates with the graphical interface (Polyscope), you would normally create a `.urp` file, but `.script` files are excellent for rapid testing and external control.

---

## Technical Port Reference
- **29999**: Dashboard Server (Remote control commands like `play`, `stop`, `load program`)
- **30001-30002**: Primary/Secondary Interface (Data stream and command input)
- **30003**: Realtime Interface (High-frequency data)
- **30004**: RTDE (Modern data exchange interface)
- **6080**: VNC Web Access
- **5900**: Standard VNC port
