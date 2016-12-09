# Getting Started

***

frog is easy to use in my opinion, but I haven't really used any other game frameworks so I can't really compare and contrast. This tutorial assumes a decent knowledge of Java and AWT.

## Downloading

First download a Java IDE if you don't have one, I use Eclipse (https://eclipse.org/), but you can use whatever.
Then open a command prompt (on Windows: Windows Key + R, on Mac: CMD + Space, type terminal, press enter) clone frog into a directory. (git clone https://github.com/gusg21/frog/). If you don't have Git, git it here (https://git-scm.com/). Then open the directory in your IDE (usually something like File > Import...). The directory to open is the "frog" directory in the the directory you cloned to. You should now have a project called frog.

## Using

First things first, open the Launcher.java file (in the launcher/ package). To run it, press the Play button (in Eclipse at least). You should get a little block you can move around and can collide with the blue. The yellow thing is a coin, if you get it, it should go away.

### States
Now close the demo. That was what we're going to be working from. First, let's go over how the Framework works. First, you have the Launcher class. The only point of this is to make an instance of the TileGame class and start it up. Then, the TileGame class controls the rendering and update of the game's **states**. A state is a current situation the game could be in that has a different rendering and updating. For instance, you might have a state called Playing (which we do), or a state called Paused (which we don't). And then, in the Playing state, you might have your player render, and process his collisions, and so on. And then in your Paused you'd have it render text saying "Paused". That's how states work.

### `TheoreticalFigure` class
A TheoreticalFigure in the game is a component of your game. (Player, Coin, Wall). All TheoreticalFigure has these variables:

    x: The x position of the Figure
    y: The y position of the Figure
    width: The width of the Figure
    height: The height of the Figure
    destroyed: If you've destroyed the object or not
    radius: The radius of the Figure if it has a ColliderType of CIRCLE (unimplemented)

And then the Figure has these methods:

    render(Graphics2D, Color): Render the object as a solid colored rectangle at its x and y and with its width and height.
    render(Graphics2D, Image): Render the object as the specified image at its x and y and with its width and height.
    destroy(): Makes the object unrenderable and uncollidable.