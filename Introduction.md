# **Inspiration for this project**

Having a background as a singe programmer in the **FTC** (First Tech Challenge) competition, Contraș Adrian quickly became interested in the motion planning problematic (for wheeled robots). There is a very popular open-source library used by 80% of the teams to write autonomus routines, because it incorporates a complicated infrastructure, lots of functionalities through high level math, while keeping a user-friendly interface. 

This package (**roadrunner**) installs locally on the Control Hub (main board) besides the robot code, enabling trajectory generation. They also have two separate tools: a simulator and a dashboard (connecting to the CH's network on the browser). The code is mostly written is Kotlin, but has Java parts too.

<br/>

Entering the FLL (First Lego League) competition, we saw that 90% of teams use block coding, which limits the potential complexity of the code written. This is an issue, especially because consistency and precision is very hard to achieve. Autonomus programming being the only allowed way to move the robot, those are key aspects for robots in this competition. We noticed those inconsistencies at all the teams at the **Romanian Nationals**, as most of the teams had drastically different scores from one match to another, running the same code (including our team).

Syntax-programming is so rare in this competition, that you can't even find examples online, so most of the teams don't even try using Python as their programming language. Keep in mind, **this competition is intended for children between 9 and 16 years**. For them it's impossible to learn advanced coding with no intuitive resources online.

<br/>

Lots of motion profiling libraries acually exist online on github, but there isn't one specifically designed for FLL. <br/>
We want to revolutionize coding for this competition, so we developed a plan. <br/>
This is where we came in with **PythFinder**!

<br/>

# What makes PythFinder unique?

* alike roadrunner, this library doesn't install directly on the robot, resulting in faster calculations ;
* the simulator, trajectory builder and generator are all packaged in one single library, while maintaining the friendly look, similar to roadrunner's ;
* the core logic behind the implementation is completely different (will be covered if the following sections) ;
* allows the user to manualy drive the robot on the simulator with a controller ;
* generates all necessary trajectory values into a '.txt' file, to be uploaded on the robot (an inovative solution that wasn't used until our library, from what we've seen) ;
* allows the user to change the interface without changing the code, just from the interface menu ;
* allows graph visualisation of the velocity and acceleration for better understanding of the robot's behaviour ;

<br/>

# **Future plans**

This is just the beginning of our library. We did 'a bit of everything' to show a proof of concept. Our future plans resume to gradual improvements in each area of the simulator (interface, menu, syntax, trajectory generation etc.), by us and others wanting to help. Abstraction and letting room for improvements are essential practices for achieving a continuous progress. Expect us to release little improved-versions once in a while. A feedback section is also opened to signal any issues or wanted implementations, so we know to adress them.

<br/>

# **Technology utilized**

We settled on Python for this project, as it's the main language LEGO® bricks support. For easier display of the robot, we used the most popular Python game-maker, **pygame**. It aleady had the core functionalities we needed (photo imports/exports, keyboard + controller support, and, of course, the actual display-window itself). The initial thoughts were to upload all this code onto the brick, but because of it's old processor and compatibility with python, it was a better idea to separate this tool from the actual robot. 

**Matplotlib** was an addition to help the user visualize numerical values in a more intuitive way.

<br/>

# **Library stability**

We don't expect our library to be perfect, that's why we took into account possible errors and tried to adress them before they appear. With all those in mind, we still could've miss some edge cases, knowing it's a user-input based library. 

For known wrong inputs, we alert the user through custom exceptions.

We also implemented feedback on each part of the code compilation through 'print' messages. Some of them are easter eggs, but most of them inform the user about some action being done. On occasions we can verify if an output isn't correct, we'll announce the user that a bug has been found and thus report it to us.

As we expect some to appear, unknown or unidentified errors should be given as feedback to us. We'll adress the issue in the least time possible! ;)

Memory leaks, battery power or any other ressource souldn't be abused by the library, thanks to it's simplicity and minimal resource requirement. Limitations to the user were also made in this scope, to further lower the chance of something really bad happening. This script can easily run in the backround of any other program you CPU supports.

The only legal-owner of the PyPi project is the lead programmer of Omega Core, no security issues will arise unexpectedly. The project has gone through by PyPi's antivirus protocol when firstly uploaded to the platform, it's safe for everyone to use.

<br/>

# **Extended documentation**

We covered the basic functionalities provided by PythFinder in our '[README.md][1]' file, but we still have some tricks up our sleeves.

The scope of this documentation is to explain in detail each part of our code, discussing both the actual implementation and the logic behind,
because, building these **roadrunner-inspired** features, we couldn't find any research online explaining the process necessary to accomplish such
a complex trajectory generator.

<br/>

In the next few pages we'll take each component piece by piece.

<br/>

### &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; [*<--- previous page*][998] &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp; [*next page --->*][999]

[998]: https://github.com/omegacoreFLL/PythFinder/wiki/Introduction#inspiration-for-this-project "..."
[999]: https://github.com/omegacoreFLL/PythFinder/wiki/Window-size "..."

[1]: https://github.com/omegacoreFLL/PythFinder/blob/main/README.md "readme documentation"