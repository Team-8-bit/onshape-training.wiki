# Challenge One: Swerve Drivetrain

In this challenge, you'll create a swerve drivetrain. 
This is the drivetrain that we will most likely use every season as a team, and it is a great starting point for learning top-down design in onshape.

<details>
<summary>Types of drivetrain</summary>
There are two primary types of drivetrain used in frc, swerve drive and tank/differential drive. 
Tank drive has two parallel sets of wheel (usually three on each side) and can move forwards, backwards, and turn in place. 
Swerve drive has four independently rotating modules (think the front two wheels of a shopping cart) and can move forwards, backwards, left, right, and turn in place or while driving without affecting the robot's x/y travel.
Swerve is newer to frc, but it is generally the best option due to its increased maneuverability. 
It's main weakness is when there is terrain on the field that you need to drive over, but there hasn't been a game like that for a while (which may also mean one is coming soon)
</details>


There are three levels here which should be worked through in order. If you haven't completed the steps in the [Onshape Introduction](OnshapeIntroduction) yet, make sure to do that first!

<details>
<summary>Level One</summary>
This level you will be working through another tutorial to get the base of your drivetrain setup.

Some notes while working through this:
- Do your best to name parts and assign materials!
  - Naming parts is important for making it clear to other people working on cad what each part does, and for making it easier to make a bill of materials when it comes time to build the robot.
  - Assigning materials is important for figuring out the general weight of the robot before it is built to ensure we are within the weight limit. It is also helpful for finding the center of gravity of the robot to make sure it won't be tippy.
- You don't need to do the part where you attach the 1678 superstructure
  - This is cool and all but doesn't really add learning value and it will make stuff harder in later sections

<details>
<summary>How to assign materials</summary>

Right-click on a part and find the `Assign material for <part name>` option and click it

![](media/challengeone/PartMenuMaterialHighlight.png)

When the material window appears, search for the desired material (almost certainly 6061 aluminum for this project)

![](media/challengeone/MaterialMenu6061.png)

</details>

Here is the link to the tutorial, have fun and remember to ask questions if something doesn't make sense!

https://www.frcdesign.org/learning-course/stage1/1C-designMethodology/ (don't worry about 1b, we'll get to that later)

![](media/challengeone/FinalLevelOne.png)
</details>





<details>
<summary>Level Two</summary>
Now that you have a drivetrain to work off of, it's time to add in the details! 
There aren't right and wrong ways to do most of these things, so feel free to stray from the instructions and be creative!

Some ideas of details you might want to add:
- Battery mount
- Electronics
- Bumpers
  - Bumper mounting
  - Bumper numbers
  - Swerve corner supports
- Holes in the crossbar for wire passthrough
- Pocketing to reduce robot weight (this is mostly for fun, I don't know if we'd actually want to do this in-season)

As usual, there are step-by-step examples of a lot of these things here: https://www.frcdesign.org/learning-course/stage2/2A-drivebaseFullDetail/
<details>
<summary>Direct links</summary>

- [Battery Mounting](https://www.frcdesign.org/learning-course/stage2/2A-drivebaseFullDetail/#battery-mounting)
- [Electronics Mounting](https://www.frcdesign.org/learning-course/stage2/2A-drivebaseFullDetail/#electronics-mounting)
- [Bellypan Pocketing](https://www.frcdesign.org/learning-course/stage2/2A-drivebaseFullDetail/#bellypan-pocketing)
- [Bumpers](https://www.frcdesign.org/learning-course/stage2/2A-drivebaseFullDetail/#bumpers) (model and mounting)
</details>

There aren't examples there on how to do some of the things I listed, so I made a reference document that can be used as inspiration where I tried to do everything listed (based on the tutorials where possible  for clarity).
If there's something not on the list that you want to know how to do, feel free to ask and I'd be happy to help work through the best way to add it.

[Reference document](https://cad.onshape.com/documents/ae6c159016d3bcd979663b7d/w/aef9cbb882b29826e5d04f57/e/3dc068f4b2c7029b6634ec03) (to make it load faster you can use simplified electronics by checking the box in the upper left, but it won't look as pretty)

[Master Sketch](https://cad.onshape.com/documents/c3b468e5162430199a0ad6e1/w/f6a64959e3f5742752703075/e/5ff9f7af6dd710a40f481a0d) (traditionally this is done in a different document, but it doesn't really matter when there's only one mechanism)

Also while adding electronics, here's a general list of what would be good to add (everything should be searchable in the mkcad app):

<details>
<summary>Electronics List</summary>

Electronics you should add:
- Radio (new vividhosting one, see their docs for mounting [instructions](https://frc-radio.vivid-hosting.net/getting-started/usage/mounting-your-radio) and [examples](https://frc-radio.vivid-hosting.net/getting-started/usage/mounting-your-radio/mounting-examples))
- RoboRIO
- Power Distribution Hub
- CANivore
- Battery connector
- Main breaker
- Pigeon 2
- Robot Status Light

Electronics you could add:
- Whatever I forgot in the first list
- Mini power module
- Voltage regulator module
- Anything else you might want (Leds?)

Electronics you shouldn't add:
- Radio power module (the new radio doesn't need this if I remember correctly)
</details>


That's all, happy cadding!

![](media/challengeone/FinalLevelTwo.png)
</details>




<details>
<summary>Level Three</summary>
Uh

good job! (or shame on you for peeking)

there isn't really a lot else to do here, the drivetrain is pretty complete

instead you can learn how to make some cool robot pictures:

![](media/challengeone/FinalDrivetrainLines.png)

<details>
<summary>Settings</summary>

Go to `Camera and render options` (under the view cube) and change `Shaded with edges` to `Unshaded`
</details>

![](media/challengeone/FinalDrivetrainMonochrome.png)


<details>
<summary>Settings</summary>

Go to analysis tools in the very bottom right and click `Zebra stripes`

![](media/challengeone/AnalysisTools.png)

When the window pops up, change `Stripe count` to 2 (flip stripes is also cool)
</details>

To export the pictures in high quality with no background go to the three bars next to the document name, then go to `Print` and `Download image`

![](media/challengeone/PrintLocation.png)


--- 

If you actually want more things to do, here are some ideas:

- Add camera mounts
  - I'd look at [6328's 2024 drivetrain](https://cad.onshape.com/documents/3377aeb4f934febff9d3a00f/v/089392ee5dd4af5a66d4d660/e/a96bd9a80407d5960e60598a) for some examples on how to do this
- Switch the swerve drives out for either different sds ones, or some from another company
- Add more detail to the bumpers
  - Corner brackets and/or making the corners slot together
- Change the drivetrain to use a different crossbar layout, maybe two 2x1 going the opposite direction as the 2x2 is now
- If you're like really _really_ bored and have infinite time you could try to design a swerve module
</details>


---

![swervin](media/challengeone/swervin.gif)