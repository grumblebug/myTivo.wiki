# Color Selection
There are several color schemes available with this project. At the moment, users can select the scheme they want by copying it to main.css

**Example:** `cp content/midnight.css content/main.css`

The following schemes are available:
* midnight.css
* daybreak.css
* sunset.css
* forest.css
* steel.css
* dusk.css
* sunshine.css

I am working on a way to select the color scheme from the settings page. The current plan is to implement a cgi script in python to copy the selected css on top of main.css.  This is a little hacky but it's the easiest way to achieve the desired result. If it turns out the pyTivo server supports php, I might use that instead.

Please let me know if you have any ideas.
