# myTivo
![pyTivo screen capture](http://4.bp.blogspot.com/-O1t6aXXghu4/VOA8O0vIIVI/AAAAAAAAnqQ/DJtzbVenykU/s1600/Screenshot%2B2015-02-15%2Bat%2B1.21.48%2BAM.png)

This project is based off the Wmcbrine fork of pyTivo [here](https://github.com/wmcbrine/pytivo). This project enhances the standard CSS to enable pyTivo to display nicely on almost any modern browser in a desktop, laptop or mobile device. Also, some minor tweaks to the now playing list and server message pages are included. However, there are no significant changes to the python code. These changes are entirely cosmetic. Please see my log for details on the types of changes made.

### Bugs
While this project is mostly for my own personal enjoyment, I hope others might find it useful. This is an unofficial project,though, and is not supported by the pyTivo community. Any bugs found here should _not_ be reported to the pyTivo community _unless_ they also exist in the wmcbrine fork. If unsure, please enter a bug in my github. I will do my best to look at it.

## pyTivo
Similar to TiVo Desktop software, pyTivo allows you to stream movies and music from your computer to your TiVo. However, pyTivo supports many more media encodings than TiVo Desktop. It also runs on almost any platform which will run Python and ffmpeg. People typically run pyTivo on NAS boxes, Windows, Mac, Linux, etc... Personally, I use it on an Intel Atom running Windows 7.

To get started with pyTivo, please see the pyTivo page on [sourceforge](http://pytivo.sourceforge.net/).

## ffmpeg
You will need ffmpeg to run. You can get ffmpeg [here](https://www.ffmpeg.org/). Like pyTivo, ffmpeg runs on almost any platform. It has multi-threaded support for multicore processors to increase transcoding performance. Please see the pyTivo documentation for information on how to enable multicore support.

### ffmpeg for Windows
It can be difficult to find Windows builds of ffmpeg. You can roll your own but _very_ stable builds can be found [here](http://ffmpeg.zeranoe.com/builds/).

## New Features
While it was not an original intent of this project, some minor features are added.

### Color Selection
There are several color schemes available with this project. At the moment, users can select the scheme they want by copying it to main.css

**Example:** `cp content/midnight.css content/main.css`

Symbolic links may work, too. But they're untested.

The following schemes are available:
* midnight.css
* daybreak.css
* sunset.css
* forest.css
* steel.css
* dusk.css
* sunshine.css
* blizzard.css

![midnight.css](http://2.bp.blogspot.com/-_msW5Xr-G8o/VOA-BXzm2mI/AAAAAAAAnqk/jLJWXX8mSbk/s1600/Screenshot%2B2015-02-15%2Bat%2B1.30.38%2BAM.png)
![steel.css](http://2.bp.blogspot.com/-zghBzybiw5I/VOA-BdPLmyI/AAAAAAAAnqc/2EqbguL4FIA/s1600/Screenshot%2B2015-02-15%2Bat%2B1.33.27%2BAM.png)
![forest.css](http://4.bp.blogspot.com/-4RPr5LytJ1U/VOA-Bc3RzlI/AAAAAAAAnqg/Vn_ae8M4Ma4/s1600/Screenshot%2B2015-02-15%2Bat%2B1.34.04%2BAM.png)

I am working on a way to select the color scheme from the settings page. The current plan is to implement a cgi script in python to copy the selected css on top of main.css.  This is a little hacky but it's the easiest way to achieve the desired result. If it turns out the pyTivo server supports php, I might use that instead.

Please let me know if you have any ideas.
