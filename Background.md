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