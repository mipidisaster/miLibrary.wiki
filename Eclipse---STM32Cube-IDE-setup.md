This page will go over the steps to setup the STM32Cube/Eclipse IDE.
> Note, the steps for STM32Cube installation will not be captured here (as assumed to be on Windows machine). However initial setup and installation of additional software will be covered.

# Eclipse installation and supporting software
The following is an installation guide for Eclipse on a linux machine. The version stated in this wiki is "2020-06" as this aligns with the supported STM32CubeMax version (v6.2.1). Go to the following website https://www.eclipse.org/downloads/packages/release/2020-06/r, and install/download the 'C/C++ Developers' version.
This should put a 'tar.gz' into your downloads area (or were ever you select to download it).
Decide whether you want to install it for all users or only for the current user, by extracting the archive in a suitable location. The following steps will be putting this into the 'home' location of the current user:
```
user@machine:~/Downloads$ ls eclipse*
eclipse-cpp-2020-06-R-linux-gtk-x86_64.tar.gz

user@machine:~/Downloads$ tar -xvf eclipse* -C ..
    -x = Extract files from an archive
    -v = Verbosely list files processed
    -f = use archive file (could use --file=ARCHIVE)
    -C = Change to directory (could use --directory=DIR)
        ".." means to put it up a level (i.e. /home/user/<here>)

user@machine:~/Downloads$ cd ~/eclipse
user@machine:~/eclipse$ ./eclipse &
    & = Will run the executable in the background (i.e. not within the current shell/terminal
```
> It'll be at this point when you are likely to realise that you'll need java installed to get this to work!
> `sudo apt install default-jdk`