The menu is a quite complex feature, so bear with me.

***

The main building blocks of the menu are **Buttons**. Through them, users can manipulate dynamically any constant they desire (if the respective button is implemented). Let's forget about the types of buttons and what they need to do for a moment and think more abstractly. 

<br/>

## **Naive implementation** <br/>
We have buttons, but we need to navigate from one to another. How we do that?

From the start, we wanted to control the movement through ``D-Pad buttons``. They looked like arrows and were quite intuitive to work with for this purpose. Our first, naive, implementation consisted of an imaginary coordinate grid, and each button was assigned a point. Let's say that ``+X`` is the right arrow and ``+Y`` is the up arrow. We start at (0,0) and incrementing or decrementing the values would be done with the arrows.

This approach needed limiting the increments, because we don't have infinite buttons, right? Ok so let's put a ``min`` and ``max`` threshold for both X and Y dimensions. This works well, until you have a non-rectangle button pattern on the screen. We didn't want to manually limit each row and column, so, knowing the exact places with no buttons we can get to, we manually checked for each space and redirect the user to the right button. 

This works again, but we need to change the exceptions we check everytime a button is added or removed from the menu. Let's not say that it's very counter intuitive for anyone that would like to improve the menu in some way and the code needed to achieve this is just absurdly complex. To add a new button, you would need to:
1. find the portion of the code where button images are loaded ;
2. assign a new coordinate value for the button ;
3. find all the code sections in which you could arrive at that point and previously treated it as an error ;
4. change all the limits of the buttons (if necessary) ;
5. make sure you display it's value correctly, doing lot's of copy-pasted code ;
<br/>

Obviously this is bad practice, just... don't do that. So we scrapped this idea completely.

<br/>

## **Abstraction implementation**

Welcome to a new era! We started to notice the similarities in the buttons, one of them being the movement.

Let's say we have selected a button. How do we go to another button? We press one of the arrows, simple enough. Wait... so depending on what arrow we press, a different button is selected? This means that each arrow has a unique button it points to from the selected button.

And now we introduce the notion of ``button linking``. Having 4 different options, we can link a button in each of those 4 directions with 4 other buttons, and if nothing is linked to the arrow pressed, you don't move, because you don't have where to move! That's a big brain idea, so that's what we did!

And how does the user know which button is selected? Here color coding comes is. Each button is made up of it's respective quadrant surrounding it and the name, an image with just text, suggestive names for their functionalities. In our team's branding, green and white are the two main colors, so we decided to make the ``selected buttons -- light green`` and ``not selected buttons -- white``.

One more concept we want to talk about is ``link remembrance``



