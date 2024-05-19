<p align="right">
    <em>code found in '<a href="https://github.com/omegacoreFLL/PythFinder/blob/main/pythfinder/Components/controls.py">controls.py</a>'</em>
</p>

A neat improvement we made to pygame's already existing key system can be observed in our code. Each button in their library is associated with a specific integer, an index in the keys list. 

<br/>

We used a concept called ``edge detection``. It's a very useful tool for finding change in digital output. Graphing the output gave by a digital device (like a button) in time, gives us something like this:  

<p align="center">
  <img src="https://github.com/omegacoreFLL/PythFinder/assets/159171107/79dd39e8-9de6-4642-b78e-5afa5e4268b7" alt="ifyoufoundthiscongrats-love">
  <br>
  <em>Source: <a href="https://learn.sparkfun.com/tutorials/analog-vs-digital/all?print=1">sparkfun</a></em>
</p>

Notice the sudden change in inputs? Always analising two consecutive values, we have 4 possible configurations:
- ``0 & 0`` **--->** the line stays ``low``;
- ``0 & 1`` **--->** the line 'climbed', meaning the detector is ``rising`` ;
- ``1 & 0`` **--->** the line 'fell' back down, meaning the detector is ``falling`` ;
- ``1 & 1`` **--->** the line stays ``high``;
<br/>

Implementing an abstract class in the '[edgeDetectorEx.py][0]' file doing just that, we create a list of detectors for all keyboard and controller buttons, and update their values each loop. This allows us to change values only when the button is pressed, not everytime is pressed like we would do using the raw input.

An inner class created for a more abstract joystick use is the last important implementation we did here. It recognizes the type of joystick connected and sets the buttons accordingly.

<p align="right">
    <a href=https://github.com/omegacoreFLL/PythFinder/wiki/Buttons >next page →</a>
</p>
<p align="left">
    <a href=https://github.com/omegacoreFLL/PythFinder/wiki/Constants#explanation-of-each-non-modifiable-constant >← previous page</a>
</p>

[998]: https://github.com/omegacoreFLL/PythFinder/wiki/Constants#explanation-of-each-non-modifiable-constant
[999]: https://github.com/omegacoreFLL/PythFinder/wiki/Buttons

[0]: https://github.com/omegacoreFLL/PythFinder/blob/main/pythfinder/Components/BetterClasses/edgeDetectorEx.py