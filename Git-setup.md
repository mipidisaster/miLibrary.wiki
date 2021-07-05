This page describes how to get started with using this library

# Clone Repository
To clone this repository, use the following command:

    git clone https://github.com/mipidisaster/Library.git

If you want it in the current directory, add ` .` to the end of the string

# Change Control
    git add .
    git add <directory>
Above will add any changes from the "workspace" (local area) to the "index"

    git commit -m "some changes have been made"
Will move the contents of the "index" to the "local repository"

    git tag -a <tag number> -m "my tagged version"
Will add a tag to the current commit within the "local respository"...i think

    git push
    git push origin <tag number>
Will move the contents of the "local repository" to the "remote repository" (in this case GitHub), account deatils would be required for this.
The push origin, will share the tag with the "remote repository"