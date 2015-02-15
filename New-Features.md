# Color Selection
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

![midnight.css](http://2.bp.blogspot.com/-_msW5Xr-G8o/VOA-BXzm2mI/AAAAAAAAnqk/jLJWXX8mSbk/s1600/Screenshot%2B2015-02-15%2Bat%2B1.30.38%2BAM.png)
![steel.css](http://2.bp.blogspot.com/-zghBzybiw5I/VOA-BdPLmyI/AAAAAAAAnqc/2EqbguL4FIA/s1600/Screenshot%2B2015-02-15%2Bat%2B1.33.27%2BAM.png)
![forest.css](http://4.bp.blogspot.com/-4RPr5LytJ1U/VOA-Bc3RzlI/AAAAAAAAnqg/Vn_ae8M4Ma4/s1600/Screenshot%2B2015-02-15%2Bat%2B1.34.04%2BAM.png)

I am working on a way to select the color scheme from the settings page. The current plan is to implement a cgi script in python to copy the selected css on top of main.css.  This is a little hacky but it's the easiest way to achieve the desired result. If it turns out the pyTivo server supports php, I might use that instead.

Please let me know if you have any ideas.