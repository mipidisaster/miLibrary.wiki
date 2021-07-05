# Include paths
It is recommended that when this repository is cloned into a project that it is included within a sub-folder of the intended folder structure.
```
<project root>
  ├─ < other folders >
  └─ miLibrary root *
          ├─ include
          │     ├─ milibrary
          │     │      └─ < contents >
          │     └─ FileIndex.h
          ├─ src
          │   └─ < contents >
          └─ README.md
```
This way only the root directory of 'miLibrary' need be stated in the include path, along with source path.

# miLibrary structure
The structure of this repository, as can be seen in the layout above as the `include` and `src` folders at the top most level. It should be noted that within the `include` folder is another for `milibrary`, this is intentional and is mainly to facilitate the use of this within the ROS environment/CMakeList.

The contents of the `src` and `include\milibrary` is the same, and follows:
```
< contents >
  ├─ com
  ├─ dev
  ├─ drv
  └─ LnxCond
```

Folder name | Description
----------- | -------------
com | files which are common to all devices, i.e. data manipulation, buffers, etc.
dev | Management of external 'Devices' from the IC being programmed
drv | Drivers for the interfaces internal to the IC being programmed
LnxCond | This is to be deleted