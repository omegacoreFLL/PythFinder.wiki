
# **PythFinder's Extended Documentation**


***
*Wellcome to the full-explanation of Omega Core's motion profiling library!*

***

We covered the basic functionalities provided by PythFinder in our 'README.md' file, but we still have some tricks up our sleeves.

The scope of this documentation is to explain in detail each part of our code, discussing both the actual implementation and the logic behind,
because, building these **roadrunner-inspired** features, we couldn't find any research online explaining the process necessary to accomplish such
a complex trajectory generator.

<br/>

In the next few pages we'll take each component piece by piece.

<br/>

# **Inspiration for this Project**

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