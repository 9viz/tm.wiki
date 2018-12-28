Welcome to the `tm` wiki!

Start reading this page where you will learn how to use `tm` to its fullest.

# Color files
Color files are used by `tm` to write templates. Passing a color file to `tm` is easy, launch `tm -c /path/to/color/file`.
The way color files should be laid out is simple. They are a raw text file containing 16 colors separated with a new line.

A sample color file is given below. (It's viking for those who're wondering)

```
#2b2c2b
#c86d6d
#b7c159
#e3cf78
#7094b1
#cb93c6
#7fcdb6
#d3d8de
#535555
#ba6a6a
#a8b155
#d5c271
#6587a3
#bc87b7
#76bda8
#c9ced6
```

`tm` will do its magic and create files out of it!

# Setting a wallpaper
`tm` has an optional `-w` argument which you can use to set a wallpaper! It uses feh as its backend, so make sure you have it installed on your machine. `-w` argument takes a list of path to wallpapers and selects one from random if there is more one path!

To set a wallpaper, simply do `tm -w /path/to/wallpaper /path/to/wallpaper1`.

# Storage of template and output files
By default, `tm` uses `$XDG_CACHE_HOME/tm` env to store template and output files. If not set, it falls back to `~/.cache/tm`. From now on, we will use `tm_cache` to refer `tm`'s cache.

All the templates are stored in `tm_cache/templates` and the output files are stored in `tm_cache/colors`. As of now, `tm` has st, dwm, json, shell, tabbed and dmenu template files. It is really easy to add new templates to tm. The next section highlights the process

# Adding your own template files
Add your template files to `tm_src/templates` or `$XDG_CONFIG_HOME/tm/templates`. If `$XDG_CONFIG_HOME` is not set, it falls back to `$HOME/.config`. I prefer adding the templates to the `tm` config folder

For example, if I want to add a python template, I will add the templates to `tm_config/templates/colors.py`.

And `colors.py` will look like this, where the numbers say the nth color.
```
color0 = "X0"
color1 = "X1"
color2 = "X2"
color3 = "X3"
color4 = "X4"
color5 = "X5"
color6 = "X6"
color7 = "X7"
color8 = "X8"
color9 = "X9"
color10 = "X10"
color11 = "X11"
color12 = "X12"
color13 = "X13"
color14 = "X14"
color15 = "X15"
```
Things to be noted:

- Colors start with zero (they are zero indexed).
- The `X` in the template file is important as `tm` looks for the `X` character.

# Automation files
Another cool thing about `tm` is that it can select random colorscheme and a random wallpaper from a selection of wallpapers corresponding to the aforementioned colorscheme.

The syntax is simple and its in `json`. In a typical automation file, the keys are the path of the colorscheme file and the value is a list of path of wallpapers. You can have more than one of these and `tm` will select a random colorscheme and a random wallpaper! Another charming thing about `tm` is that it can run a bunch of shell commands before and after making the color files. The commands to be run before is a list named `cbefore` and the commands to be run after is a list named `cafter`.

An example of an automation file is given below.
```
{
    "~/etc/colors/viking" : [ "$HOME/var/pictures/wallpapers/2d3436.png", "$HOME/var/pictures/wallpapers/bw_hills.png" ],
    "$HOME/etc/colors/twilight" : [ "$HOME/var/pictures/wallpapers/winter_tree.png", "$HOME/var/pictures/wallpapers/xmas_trees_row.png" ],
    "cafter" : [ "$HOME/bin/rice" ]
}
```
