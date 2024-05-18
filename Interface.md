# **Window size**

First element we'll discuss is the display window size. Although this may seem a simple part, we decided to do a more complicated implementation to let the user customize the size. The default window size is *1000px x 1500px*, which were the values use throughout the development. 

Limitations were introduced, so that the user doesn't give an unethical dimension. Insead of clipping the input values to the margins, we tried to keep the aspect ratio the user gave, like a downscale of the values:

```python
# snippet from 'screenSize.py'
def set(self, 
        width: int | None = None, 
        height: int | None = None):
        
    # check width
    if width is None:
        self.width = default_screen_width
    elif width > max_screen_width: # larged than max value --> resize
        self.height = int(max_screen_width * height / width) # maintain ratio
        self.width = max_screen_width
    elif width < min_screen_width: # smaller than min value --> resize again
        self.height = int(min_screen_width * height / width) # also maintain ratio
        self.width =  min_screen_width
    else: self.width = width
    
    # similar for height
```
<br/>

In extreme cases, resizing can still get one of the values out of bounds. In this case, forget about the ratio, at least get them into the interval:

```python
    # recalculate if ratio isn't maintainable
    if self.width > max_screen_width:
        self.width = max_screen_width
    elif self.width < min_screen_width:
        self.width = min_screen_width
    
    # similar for height
```

<br/>

# **Background**

To understand every element of the screen, we need to know how does pygame work?

As you may know, a video is made out of many pictures put together. Depending on how fast the picture changes, you'll see that video at a different speed. Depending on how many of these images you see in one second, you get you **FRAMES PER SECOND** (FPS). The bigger the FPS, the smoother the video looks like

The same concept applies for pygame too. The 'simulation' is's just an infinite display of images (frames), which the game developer creates with the tools provided by the library. Each new frame is drawn on top of the last one. This is the reason we have a background color. After each frame, we fill the last image with the it. On top of that, we draw, in this order, the: 
* grid
* axis
* arrows
* names for each axis

```python
# snippet from 'background.py'
def onScreen(self, screen: pygame.Surface):
    self.__drawGrid(screen)
    self.__drawAxis(screen)
    self.__drawArrows(screen)
    self.__drawXY(screen)
```
