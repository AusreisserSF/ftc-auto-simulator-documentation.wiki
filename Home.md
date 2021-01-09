Welcome to the ftc-auto-simulator-documentation wiki!

# Documentation for the FTCAutoSimulator

This is the documentation repository for an IntelliJ/JavaFX simulation of the Autonomous period of the FTC 2020-2021 game Ultimate Goal. This Github wiki  contains a description of the features and usage of the Simulator.

In the Simulator, the movements and actions of the robots on the field are controlled by three editable XML files. The real-time scoreboard shows the points scored by each robot as well as points unintentionally scored for the opposing alliance.

The next step is the release of an executable and associated data files, particularly the XML files that control the configuration of the game and the action of the robots.

The final step is the release of the source code.

The focus of this wiki is on the FTC 2020 – 2021 game Ultimate Goal, but the project is designed with a combination of generic and game-specific components that will aid in the development of simulations for other games, past and future.

The first screenshot shows the end state of a run of the Simulator. If you click on the image you can see a video of the run on YouTube.

[![ultimate-goal-run](./Files/screenshots/Good_run.png)](https://youtu.be/IcHdQf3uH_Y "Ultimate Goal Autonomous Simulator")

## Features

### 1.	Ultimate Goal Field and Scoreboard

The simulation is played on a 2D representation of the Ultimate Goal field. The scale is approximately 1 pixel per millimeter; the tiles are 100x100 pixels. 
A single robot or two robots from the same alliance can be placed on the field.

The next screenshot shows the initial state of a simulation with the Ultimate Goal field and two robots on the red alliance in their starting positions. Each robot’s Wobble Goal is represented by a dot in the upper left-hand corner of the robot’s body in the color of the alliance. There is one “starter stack area” in front of each alliance, initialized in this case with a single gold ring.

![ready-to-play](./Files/screenshots/Ready_to_play.png)

The starting position, angle, and color of each robot is configured in the file StartingPositions.xml. This file also contains the simulated randomized target zone for the next run, in this case Target Zone B. Whoever is using the Simulator can change the value in the XML file to Target Zone A or Target Zone C.
The real-time scoreboard contains a column for the opposing alliance, which shows points scored by misdirected shots, for example, a shot by the red alliance into blue’s medium tower goal. See the next screenshot for an example.

There is a Play/Pause button in the lower left corner of the field. An initial press of the Play button starts the simulation and the game timer. Play can be paused at any time; this can be useful in determining distances, turn angles, and shot trajectories. The Play/Pause button is grayed out if both robots have completed their runs, the 30-second game timer has expired, or both robots have stopped due to collisions.

If the 30-second game timer has expired, both robots are stopped immediately and the value <span style="color:red">30.00</span> is displayed in the timer window. In the screenshot below, not only did the robot score in the medium goal of the opposing alliance, it wasted time wandering about the field until the timer expired.

![timer-expiration](./Files/screenshots/Timer_expiration.png)

### 2.	Game play

A combination of command line switches and the files RobotAction.xml and TargetZones.xml determine the course of the simulation. The command line identifies the game, one or two OpModes, and the alliance. In the IntelliJ IDE, command line arguments for an application  are set via the menus Run … Edit Configurations … Program arguments.

When there are two OpModes on the command line, and therefore two robots on the field, their simulations run simultaneously. It can be helpful to use this feature to test for interference from an alliance partner. The command line for the first screenshot in this document is:

--game=ULTIMATE_GOAL –opmode_1=RED_INSIDE –opmode_2=RED_OUTSIDE --alliance=RED

The Simulator matches each OpMode in the command line with an <span style="color:blue">\<OpMode\></span> element in the files StartingPositions.xml, RobotAction.xml, and TargetZones.xml. The interrelationship between the three files is described below. Here, the XML elements in RobotAction.xml under <span style="color:blue">\<OpMode\></span> contain “commands”, which are themselves XML child elements, that direct a robot to take action. The following command line and child elements of <span style="color:blue">\<OpMode id=TEST\></span> cause the robot to advance from its starting position to a point on the field from which it can take a shot at the (in this case wrong) medium goal. The screenshot below shows the position of the robot before the shot.

--game=ULTIMATE_GOAL –opmode=TEST --alliance=RED

```xml
<OpMode id="TEST">
      <STRAIGHT_LINE>
        <distance>36.0</distance>
        <power>1.0</power>
        <angle>0.0</angle>
      </STRAIGHT_LINE>
      <STRAIGHT_LINE>
        <distance>24.0</distance>
        <power>1.0</power>
        <angle>-90.0</angle>
      </STRAIGHT_LINE>
      <!-- more commands -->
</OpMode>
```

![before-shot](./Files/screenshots/Before_shot.png)

Then the next element in the file:

```xml
<LAUNCH_RING_AT_MEDIUM_GOAL/>
 ```

causes the robot to take a shot, the result of which is in the next screenshot.

![after-shot](./Files/screenshots/After_shot.png)

For all games, the collection of commands for robot motion, each with its own set of parameters, is:
```xml
<!-- For forward (angle 0.0), reverse (angle -180.0), strafe right (angle -90.0), strafe left (angle 90.0), and strafe by angle (any other angle) -->
<STRAIGHT_LINE>
    <distance>30.0</distance>
    <power>0.5</power>
    <angle>0.0</angle>
</STRAIGHT_LINE>

<!-- For turning with FTC normalized angles: 0 to 180 (not inclusive) counter-clockwise; 0 to -180 clockwise -->
<TURN>
    <power>0.5</power>
    <angle>-45</angle>
</TURN>

<!-- To pause the robot -->
<SLEEP>
    <ms>500</ms>
</SLEEP>
```

The shooting commands are:
```xml
<DELIVER_WOBBLE_GOAL/>
<PLACE_RING_IN_LOW_GOAL/>
<LAUNCH_RING_AT_MEDIUM_GOAL/>
<LAUNCH_RING_AT_HIGH_GOAL/>
<LAUNCH_RING_AT_POWER_SHOT_GOAL/>
```

The Simulator reads the command elements and converts them into JavaFX animation. Our Team 5921, La Canada Engineering Club, uses the exactly the same XML commands for our real robot. The difference, of course, is that the motion of the real robot is carried out by calls to the FTC SDK that drive the robot’s motors and servos.

The use of the same XML commands for the Simulator and the real robot is possible because we use JAXP (Java API for XML Processing), which has been part of every Java release since 1.4, to parse, transform, validate, and query XML documents on both platforms, IntelliJ IDEA for the Simulator and Android Studio for the real robot.

### 3.	Disallowed shots

In the simulation of the Ultimate Goal game there are two kinds of disallowed shots. The Simulator indicates these by a “thumbs-down” symbol; the ring does not move in the direction of the intended target.

a.	True violations of the rules, e.g. an attempted shot at a medium, high, or power shot goal when the robot is inside the launch line.

![false-launch](./Files/screenshots/False_launch.png)

b.	A shot out-of-range or at an impossible angle. In the screenshot below the robot has attempted a shot after completing a counter-clockwise turn of 135 degrees. Since this shot is completely in the wrong direction for any scoring opportunity on the top wall, it gets the “thumbs-down”.  

![false-launch-angle](./Files/screenshots/False_launch_angle.png)

### 4.	Collisions

Any collisions in the Autonomous period, whether with another robot, one of the walls, or an object on the field,  throw the robot off-line and render the remainder of the Autonomous run useless. In all these cases the Simulator indicates a collision with an explosion at the point of impact. In the screenshot below the robot has collided with a Wobble Goal.

![collision-ring](./Files/screenshots/Robot_collides_with_ring.png)

In this screenshot the robot has collided with the side wall:

![collision-wall](./Files/screenshots/Side_wall_collision.png)

### 5.	Past and Future Games

Currently the only game for which a JavaFX Simulator has been developed is Ultimate Goal. But the architecture of the Simulator supports the implementation of past or future games. The Simulator launches a JavaFX Application based on the command line switch --game, and the outlines of the field and the common areas of the scoreboard, such as the timer and the rows for the alliances, are defined in FXML. Game-specific overlays to the field can be added via JavaFX.

### 6.	XML files

The file StartingPositions.xml contains configurable information about the state of the game at the beginning of a simulation. The XML element <span style="color:blue">\<RandomizedVisionTarget\></span> can be used to test a robot’s path to each of the three target zones: TARGET_ZONE_A, which corresponds to a ring stack height of 0, TARGET_ZONE_B, which corresponds to a ring stack height of 1, and TARGET_ZONE_C, which corresponds to a ring stack height of 4. Note that the ring stack height is displayed on the field next to the “starter stack area” in front of each alliance.

Each of the game’s OpModes must be represented by an <OpMode> element in StartingPositions.xml. The TEST OpMode is shown as an example.
The Simulator reads the command line and processes the switch –opmode=TEST by looking for an OpMode with an id of TEST here in StartingPositions.xml to find out where to place the robot on the field, what its starting angle should be, and what the color of its body should be. The names of the colors come from the JavaFX 8 Color class (https://docs.oracle.com/javase/8/javafx/api/javafx/scene/paint/Color.html).
The contents of all the XML elements may be changed. See the procedure below for entering a new OpMode.

```xml
<StartingPositions xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
                   xsi:noNamespaceSchemaLocation='StartingPositions.xsd'>
  <RandomizedVisionTarget>TARGET_ZONE_B</RandomizedVisionTarget>
  <OpMode id="TEST">
    <starting_position>
      <x>76.0</x>
      <y>100.0</y>
      <angle>0.0</angle>
    </starting_position>
    <robot_body_color>SEAGREEN</robot_body_color>
  </OpMode>
  <OpMode id="BLUE_INSIDE">
    <starting_position>
     <!-- more -->
  </OpMode>
```
StartingPositions.xml references an XML Schema, StartingPositions.xsd. The schema contains the validation rules for the XML file. For example, the schema constrains the <span style="color:blue">\<angle\></span> element to floating point values between 0 and -180 (counter-clockwise, inclusive) and 0 and +180 (clockwise, not inclusive), following the FTC convention. The advantage of using schema validation is that you can check the validity of your XML in the IDE before you run the Simulator. Just open StartingPositions.xml and validation errors will be highlighted. The screenshot shows the highlighting of an invalid x position of -76.0, i.e. off the field.

![invalid-x](./Files/screenshots/Invalid_x_position_cropped.png)

How to create a new OpMode

The controlling file for OpModes is SimulatorCommon.xsd. If, for example, you want to create a variation of RED_OUTSIDE that shoots at the Power Shot Goal instead of the Low Tower Goal, you would start with just one modification to SimulatorCommon.xsd, the addition of a schema enumeration value to the “id” attribute:

```xml
<!-- global attribute for OpMode id -->
<!-- VERY IMPORTANT: all OpModes must appear here. -->
<xs:attribute name="id">
    <xs:simpleType>
        <xs:restriction base="xs:token">
            <xs:enumeration value="RED_INSIDE"/>
            <xs:enumeration value="RED_OUTSIDE"/>
<!-- the next line is the addition -->
            <xs:enumeration value="RED_OUTSIDE_POWER"/>
            <xs:enumeration value="BLUE_INSIDE"/>
            <xs:enumeration value="BLUE_OUTSIDE"/>
            <xs:enumeration value="TEST"/>
        </xs:restriction>
    </xs:simpleType>
</xs:attribute>
```

Then you would add an <OpMode id="RED_OUTSIDE_POWER"> element and all the necessary child elements to StartingPositions.xml. They would most likely be the same as those for the RED_OUTSIDE OpMode.

Now you are ready to write the XML that will determine the motions of the robot and the goal scoring for the new OpMode.

There are two XML files that control the actions of the robot: RobotAction.xml and a game-specific file, which for Ultimate Goal is TargetZones.xml. The purpose of these XML files is to supply a collection of XML elements for the Simulator to interpret and execute. The reason there are two files is to keep the game-specific elements that are contingent upon randomized objects, such as the ring stack height in the Ultimate Goal game or the location of the Skystone with the black image in the 2019 – 2020 game, separate from the elements in RobotAction.xml. This structure enables the Simulator to select only the XML elements in the game-specific file that correspond to the randomized object. For example, if the randomized ring stack has 1 ring, the Simulator knows to select the XML elements in TargetZones.xml that match the current OpMode and Target Zone B. It’s helpful to think of the game-specific XML file as a conditional “include” file. In the following example, the contents of <span style="color:blue">\<TARGET_ZONE_A\></span> and <span style="color:blue">\<TARGET_ZONE_C\></span> have been omitted for simplicity. But the <span style="color:blue">\<TARGET_ZONE_B\></span> element contains the actual XML elements that determined the actions of the rightmost robot (RED_OUTSIDE) in the screenshot at the top of this document.

```xml
    <OpMode id="RED_OUTSIDE">
        <opmode_target_zones>
            <TARGET_ZONE_A>
            </TARGET_ZONE_A>
            <TARGET_ZONE_B>
               <TURN>
                    <angle>-30</angle>
                    <power>0.5</power>
                </TURN>
                <STRAIGHT_LINE>
                    <distance>84.0</distance>
                    <power>1.0</power>
                    <angle>0.0</angle>
                </STRAIGHT_LINE>
                <TURN>
                    <angle>45</angle>
                    <power>0.5</power>
                </TURN>
                <SLEEP>
                    <ms>500</ms>
                </SLEEP>
                <DELIVER_WOBBLE_GOAL/>
                <TURN>
                    <angle>-45</angle>
                    <power>0.5</power>
                </TURN>
                <STRAIGHT_LINE>
                    <distance>30.0</distance>
                    <power>0.5</power>
                    <angle>0.0</angle>
                </STRAIGHT_LINE>
                <STRAIGHT_LINE>
                    <distance>28.0</distance>
                    <power>0.5</power>
                    <angle>90.0</angle>
                </STRAIGHT_LINE>
                <PLACE_RING_IN_LOW_GOAL/>
                <SLEEP>
                    <ms>500</ms>
                </SLEEP>
                <STRAIGHT_LINE>
                    <distance>5.0</distance>
                    <power>0.5</power>
                    <angle>-90.0</angle>
                </STRAIGHT_LINE>
                <PLACE_RING_IN_LOW_GOAL/>
                <SLEEP>
                    <ms>500</ms>
                </SLEEP>
                <STRAIGHT_LINE>
                    <distance>5.0</distance>
                    <power>0.5</power>
                    <angle>-90.0</angle>
                </STRAIGHT_LINE>
                <PLACE_RING_IN_LOW_GOAL/>
                <STRAIGHT_LINE>
                    <distance>18.0</distance>
                    <power>0.5</power>
                    <angle>-90.0</angle>
                </STRAIGHT_LINE>
                <STRAIGHT_LINE>
                    <distance>50.0</distance>
                    <power>1.0</power>
                    <angle>-180.0</angle>
                </STRAIGHT_LINE>
            </TARGET_ZONE_B>
            <TARGET_ZONE_C>
            </TARGET_ZONE_C>
        </opmode_target_zones>
    </OpMode>
```

Both RobotAction.xml and TargetZones.xml are associated with XML Schemas for validation. As with StartingPositions.xml/xsd, the use of schemas can catch out-of-range conditions in the IntelliJ IDE, as shown with the out-of-range power value below.

![invalid-power](./Files/screenshots/Invalid_power_value_cropped.png)

### 7.	Logs

The Simulator uses the native Java logging facility to create diagnostic log entries at various levels. For example, if the robot makes a disallowed shot and the thumbs-down symbol shows on the field, log entries shows the reason.

```text
[2021-01-03 13:11:18.997] [INFO   ] TEST.RobotUltimateGoal Alliance RED 
[2021-01-03 13:11:18.998] [FINE   ] TEST.RobotUltimateGoal Processing command STRAIGHT 
[2021-01-03 13:11:18.999] [FINE   ] TEST.RobotUltimateGoal Drive straight 66.0 inches, power 1.0 
[2021-01-03 13:11:19.003] [FINE   ] TEST.RobotUltimateGoal Processing command TURN 
[2021-01-03 13:11:19.005] [FINE   ] TEST.RobotUltimateGoal Turn by 30.0 degrees FTC, turn type NORMALIZED 
[2021-01-03 13:11:19.005] [FINE   ] TEST.Headings Current heading before turn -0.0 FTC 
[2021-01-03 13:11:19.010] [FINE   ] TEST.RobotUltimateGoal Processing command LAUNCH_RING_AT_MEDIUM_GOAL 
[2021-01-03 13:11:19.010] [INFO   ] TEST.RobotUltimateGoal Finished creating the simulation steps 
[2021-01-03 13:11:19.017] [INFO   ] RobotSimulatorUltimateGoal Showing the simulation 
[2021-01-03 13:11:26.180] [FINE   ] TEST_PointScoringUltimateGoal False launch: robot is inside the launch line 
[2021-01-03 13:11:26.188] [FINE   ] TEST_PointScoringUltimateGoal Robot did not score on the launch line 
```

Here is more detail of the end of the run shown in the screenshot at the top of this document.

```text
[2021-01-03 13:00:04.942] [FINE   ] RED_OUTSIDE_PointScoringUltimateGoal Deliver wobble goal to x 486.36258315588316, y 155.8556556656488 
[2021-01-03 13:00:05.456] [FINE   ] RED_OUTSIDE RED: Score wobble goal 
[2021-01-03 13:00:06.625] [FINE   ] RED_INSIDE_PointScoringUltimateGoal Launch distance (in.) 83.10032342488421 
[2021-01-03 13:00:06.626] [FINE   ] RED_INSIDE_PointScoringUltimateGoal Attempt at medium goal: deliver ring to x 106.31731363643189, y -0.15982049155212508 
[2021-01-03 13:00:07.196] [FINE   ] RED_INSIDE_PointScoringUltimateGoal Launch distance (in.) 79.38137719856257 
[2021-01-03 13:00:07.197] [FINE   ] RED_INSIDE_PointScoringUltimateGoal Attempt at medium goal: deliver ring to x 131.7617708732555, y 0.038198848718991485 
[2021-01-03 13:00:07.758] [FINE   ] RED_INSIDE_PointScoringUltimateGoal Launch distance (in.) 76.17580877577802 
[2021-01-03 13:00:07.758] [FINE   ] RED_INSIDE_PointScoringUltimateGoal Attempt at medium goal: deliver ring to x 155.36066144960702, y 0.39594045563592317 
[2021-01-03 13:00:08.988] [FINE   ] RED_INSIDE RED: Score in medium tower goal 
[2021-01-03 13:00:09.452] [FINE   ] RED_INSIDE RED: Score in medium tower goal 
[2021-01-03 13:00:09.644] [FINE   ] RED_INSIDE RED: Score on launch line 
[2021-01-03 13:00:09.917] [FINE   ] RED_INSIDE RED: Score in medium tower goal 
[2021-01-03 13:00:10.861] [FINE   ] RED_OUTSIDE_PointScoringUltimateGoal Attempt at low goal: deliver ring to x 417.4666748046875, y 0.0 
[2021-01-03 13:00:10.892] [FINE   ] RED_OUTSIDE RED: Score in low tower goal 
[2021-01-03 13:00:11.790] [FINE   ] RED_OUTSIDE_PointScoringUltimateGoal Attempt at low goal: deliver ring to x 438.4666748046875, y 0.0 
[2021-01-03 13:00:11.820] [FINE   ] RED_OUTSIDE RED: Score in low tower goal 
[2021-01-03 13:00:12.700] [FINE   ] RED_OUTSIDE_PointScoringUltimateGoal Attempt at low goal: deliver ring to x 459.4666748046875, y 0.0 
[2021-01-03 13:00:12.731] [FINE   ] RED_OUTSIDE RED: Score in low tower goal 
[2021-01-03 13:00:16.348] [FINE   ] RED_OUTSIDE RED: Score on launch line 
[2021-01-03 13:00:16.348] [FINE   ] PlayPauseButton All robot animations are complete 
```

### 8. Future

The top items on the to-do list are:

1. Package a releae of an executable. This will require some testing and installation documentation because of dependencies (Java 14, JavaFX 15).
2. Add free-form trajectory planning. This is certainly doable in JavaFX but will require some thought about how to integrate a planning UI that uses mouse clicks for trajectory points with the current playback UI. The trajectory paths will also have to be mreged into the XML so that the robot could follow a trajectory, stop and shoot, then follow another trajectory. 
















