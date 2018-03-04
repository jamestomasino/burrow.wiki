## So you want to dig a burrow...

Getting started with Gopher and burrow is easy. Follow the steps below to get going:

1. Grab a copy of burrow.

You can either clone this repo or download a zip package from the [most recent release](https://github.com/jamestomasino/burrow/releases). 

2. Install or use locally.

If you have root access on your machine you can install burrow with `sudo make install` from inside the downloaded repo, or the folder that is created from the zip you downloaded. If you are on OSX, you may need to install a few dependencies which are all listed at the top of the README. These are to ensure you have the GNU version of common programs like `bash` `sed` and `getopt`.

If you do not have root access on your machine, you can run the burrow script from that directory as-is by typing `./burrow` or `path/to/burrow`. You won't get the extra help from the man page or the tab completion this way, though.

3. Generate a configuration file

The first thing you should run with burrow is `burrow create-config`. This will generate a configuration file at `~/.config/burrow/config`. You'll want to open and edit this file right away and change the settings to match your gopher preferences and locations.

At the minimum you will need to update these settings to match your system:

    config_dir_gopher="/absolute/path/to/your/gopherhole/"
    config_gopher_server="sdf.org"
    config_gopher_port="70" # if you don't know this, it's probably 70
    config_gopher_root="/users/tomasino/"

