
# JumpLang

Nexus is a programming language made for everyone
From easy to advvanced, this language will be useful for anyone

**Benefits:**
3d visualiser and advanced math solving made as an application inside the language
Auto installs dependencies

**Notice**
This language is still in the works, so this is an early release. Bevy will be required. I am going to fix so that Bevy will be auto installed soon.

**Next release features expected:**
Algebraic equation solving and exe file

```Jump
graph sin(x)
say("drew graph!")
say("making it as 3d...")

say "=============================="
say "      JumpLang 3D"
say "=============================="

language python {
    launch_3d_graph(
        z= sin(x)
    )
}
```
![Static Badge](https://img.shields.io/badge/JumpLang-Made_with_vs_code-%3Cred%3E)
![Static Badge](https://img.shields.io/badge/Programming_made_easy-green)

## Quality


| Language | Execution Speed | Syntax Simplicity | Lines of Code | Use Case |
| :--- | :--- | :--- | :--- | :--- |
| JumpLang  | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | Very Low | Speed coding / Machine automation / Scripting / Data / app launching / Mouse movement |
| **Python 3** | ⭐ | ⭐⭐⭐⭐ | Low | Data / AI / Scripting |
| **C++** | ⭐⭐⭐⭐ | ⭐ | Very High | Engines / Systems |
| **Rust** | ⭐⭐⭐⭐ | ⭐⭐⭐ | High | Safety / Systems |
| **C** | ⭐⭐⭐⭐ | ⭐ | High | Embedded / Kernel |
| **Julia**|⭐⭐|⭐⭐|Medium| Advanced Math|

## Install VSIX
VSIX is not added yet, but it will soon be
## How to execute
run meep Path\To\Script.nex
 
## NEW FEATURES!!!!
Added virtual robot support
```Jump
language lua {
    -- Create the virtual robot
    robot = new("MiniTank")
    robot:set_obstacle_distance(100)

     distance = robot:ultrasonic_sensor()
     print("Obstacle distance:", distance, "cm")

     if distance < 20 then
        print("Obstacle detected!")
       robot:stop()
      else
    print("Path is clear!")
    end

    -- Mini Tank chassis
    local body = Instance.new("Part")
    body.Name = "TankBody"
    body.Size = Vector3.new(3.2, 1.2, 4.8)
    body.Position = Vector3.new(0, 2, 0)
    body.Color = Color3.new(0.2, 0.2, 0.2)
    body.Parent = workspace

    -- Left track
    local leftTrack = Instance.new("Part")
    leftTrack.Name = "LeftTrack"
    leftTrack.Size = Vector3.new(1.2, 1.4, 6)
    leftTrack.Position = Vector3.new(-2.2, 1.5, 0)
    leftTrack.Color = Color3.new(0.1, 0.1, 0.1)
    leftTrack.Parent = workspace

    -- Right track
    local rightTrack = Instance.new("Part")
    rightTrack.Name = "RightTrack"
    rightTrack.Size = Vector3.new(1.2, 1.4, 6)
    rightTrack.Position = Vector3.new(2.2, 1.5, 0)
    rightTrack.Color = Color3.new(0.1, 0.1, 0.1)
    rightTrack.Parent = workspace

    -- Top control board
    local board = Instance.new("Part")
    board.Name = "ControlBoard"
    board.Size = Vector3.new(2.5, 0.3, 3)
    board.Position = Vector3.new(0, 2.8, 0)
    board.Color = Color3.new(0, 0.5, 0.2)
    board.Parent = workspace

    -- Front sensor mount
    local sensor = Instance.new("Part")
    sensor.Name = "UltrasonicSensor"
    sensor.Size = Vector3.new(1.2, 0.5, 0.4)
    sensor.Position = Vector3.new(0, 2.2, 2.5)
    sensor.Color = Color3.new(0.1, 0.4, 1)
    sensor.Parent = workspace

    -- Movement only when the path is clear
    if distance >= 20 then
       robot:forward(100, 4.5)
       robot:turn_left(70, 2)
       robot:stop()
    end

    print("Parts attached to robot:", robot.part_count())

    -- Generate Arduino-style C++
    robot.generate_cpp("MiniTank")
}
```

 **Tip:** Contribute to this project to make it stronger!
 
 ```mermaid
 flowchart TD
     A[App/software] -->B{Language}
     B -->|JumpLang| C[Good]
     B -->|Other language| D[Confusing]
 ```
 ```mermaid
pie title Speed
    "JumpLang" : 8
    "Python" : 7
    "C" : 5
```
```mermaid
flowchart TD
    Nexus["<b>JumpLang</b><br/>• Fast execution & easy syntax<br/>• Very new, optimized language<br/>• Difficulty: Easy"]
    
    Python["<b>Python</b><br/>• Execution: Mid & medium syntax<br/>• Slowly becoming older"]
    
    JS["<b>JavaScript</b><br/>• Fast execution & easy syntax<br/>• Becoming old & only for websites<br/>• Difficulty: Mid"]

    Nexus --> Python
    Nexus --> JS

    style JumpLang fill:#2b3a4a,stroke:#4da6ff,stroke-width:2px,color:#ffffff
    style Python fill:#262626,stroke:#888888,stroke-width:1px,color:#e0e0e0
    style JS fill:#262626,stroke:#888888,stroke-width:1px,color:#e0e0e0
```

<!-- Live Star Tracker -->
![GitHub Stars](https://shields.io/github/stars/zackdebono11-ux/JumpLang)

<!-- Live Download Tracker -->
![GitHub Downloads](https://shields.io/github/downloads/zackdebono11-ux/JumpLang/total)

<!-- Live Repo Views Tracker -->
![Repo Views](https://gitviews.com/repo/zackdebono11-ux/JumpLang.svg)

<!-- Live Profile Views Tracker -->
![Profile Views](https://komarev.com/ghpvc/?username=zackdebono11-ux)
<details>
<summary><b> Click to view the new hmmm support </b></summary>

```hmmm
language hmmm {
    0 setn r1, 42
    2 write r1
    3 halt

}
```

</details>

## Looking for contributors to help
Please contribute to this project, or else fork it.


## Note:
This program automatically installs Julia and Python 3.14.7
Thanks developers of Julia and Python, because without those languages, my programming language will definetly not work

# LOOKING FOR MAC, LINUX OR CHROMEOS USERS
I am a windows user, so once you run Meep contribute, build the dmg / .pkg for mac, and .elf for Linux and .deb for ChromeOS
