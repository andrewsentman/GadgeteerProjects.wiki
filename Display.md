### Flicker
If the display flickers, it is because it is clearing the display before you redraw.
In ProgramStarted(), add:
```c#
displayTE35.SimpleGraphics.AutoRedraw = false;
```
After finishing drawing to the display, add:
```c#
displayTE35.SimpleGraphics.Redraw();
```