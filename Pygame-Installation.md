# For Mac #
- [http://florian-berger.de/en/articles/installing-pygame-for-python-3-on-os-x/](http://florian-berger.de/en/articles/installing-pygame-for-python-3-on-os-x/)
- https://jamesfriend.com.au/installing-pygame-python-3-mac-os-yosemite
- http://pygame.org/wiki/macintosh

# For Mac (Benjamin's method) #
run `pip3.5 install pygame`
Look at [this](http://pygame.org/wiki/MacCompile#Install Universal build libjpeg & libpng) for an important dependancy.

# For PC #
(This is assuming you have Python 3.5 (32-bit only!!!) already installed)

1. Download the appropriate wheel from here: (Use the 32-bit one) [http://www.lfd.uci.edu/~gohlke/pythonlibs/#pygame](http://www.lfd.uci.edu/~gohlke/pythonlibs/#pygame)
2. Open the run dialog (Win key+R) and run "cmd" to open the command line.
3. run `pip3.5 install path_to_the_whl_you_downloaded` in the command line.
3. Confirm that it installed correctly by running `import pygame` in IDLE.