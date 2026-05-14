Start up the latest Godot installation, doesn't matter much which one.

To begin with, we'll create a 'src' folder in which we'll put every game related file.

The standard window size we will be working with is 80x50 tiles. Depending on the font you use, the size of the window.

Download a PNG font, preferably with square characters. I copied an image from this page: https://strlen.com/square/?s[]=font. But you can use whatever one you like. Then, go ahead and save it under 'src/assets/font'.

If the font you're using doesn't have a transparent background, like in my case, search for color in the Project Settings menu. Under 'Rendering/Environment', you'll want to change the default color to match the font's background. Mine was #3f3f3f.

In the Project Settings, we'll navigate to 'Window' and for the 'Viewport Size' we'll enter: width = 80 * TILE_SIZE; height = 50 * TILE_SIZE. Do the math. In my case I'll use 1840x1150px.

You can optionally enable the 'Always on top' feature, so you can change variables in the Editor without losing sight of the game window.

Finally, you can also enter a size override. This is so we can see the whole window at a higher resolution, but with it fitting in our screen. Enabling 'Advanced Settings', go down up to 'Window Width Override' and 'Window Height Override'. I usually use half or a quarter of the originally set size. So we're left with 920x575px.

But, hold on a minute! You'll notice after resizing the window that it doesn't stretch properly. Creating black bars on its sides instead. To fix this, set the 'Stretch Mode' to 'canvas_items'.

And that's basically it. You can continue to tweak whichever setting you want. If there's any more to set up afterwards, I'll briefly mention it.

[Go on to the next part](https://github.com/Touff-97/Godot-4-Traditional-Roguelike-Tutorial/wiki/Part-1:-Graphics)