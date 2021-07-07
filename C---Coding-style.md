The template and the format for C++ files is stored within the `_preferences` folder of this repository. The aim of this page of the wiki, is to detail the style used (or intended to be used) within this repository.
The layout follows the same style as per the ROS suggested style, found [here](http://wiki.ros.org/CppStyleGuide).

The below has been mainly copied across from the http://wiki.ros.org/CppStyleGuide, so please refer to that for more details. I've made a few changes to how variables/functions are to be used if are based locally, globally, universal.

# Naming
The following shortcuts are used in this section to denote naming schemes:
* **CamelCased**: The name starts with a capital letter, and has a capital letter for each new word, with no underscores.
* **camelCased**: Like CamelCase, but with a lower-case first letter
* **under_scored**: The name uses only lower-case letters, with words separated by underscores. (yes, I realize that under_scored should be underscored, because it's just one word).
* **ALL_CAPITALS**: All capital letters, with words separated by underscores.

## Files
All files are **under_scored**.

Source files have the extension **.cpp**.

Header files have the extension **.h**.

Be descriptive, e.g., instead of **laser.cpp**, use **hokuyo_topurg_laser.cpp**.

If the file primarily implements a class, name the file after the class. For example the class ActionServer would live in the file action_server.h.

## Classes / Types
Class names (and other type names) are **CamelCased**
E.g.:
```
class ExampleClass;
```
Exception: if the class name contains a short acronym, the acronym itself should be all capitals, e.g.:
```
class HokuyoURGLaser;
```
Name the class after what it is. If you can't think of what it is, perhaps you have not thought through the design well enough.

Compound names of over three words are a clue that your design may be unnecessarily confusing.

## Function / Methods
In general, function and class method names are **camelCased**, and arguments are **under_scored**, e.g.:
```
int exampleMethod(int example_arg);
```
Functions and methods usually perform an action, so their name should make clear what they do: checkForErrors() instead of errorCheck(), dumpDataToFile() instead of dataFile(). Classes are often nouns. By making function names verbs and following other naming conventions programs can be read more naturally.

## Variables
In general, variable names are **under_scored**.

Be reasonably descriptive and try not to be cryptic. Longer variable names don't take up more space in memory, I promise.

Integral iterator variables can be very short, such as **i**, **j**, **k**. Be consistent in how you use iterators (e.g., i on the outer loop, j on the next inner loop).

STL iterator variables should indicate what they're iterating over, e.g.:
```
std::list<int> pid_list;
std::list<int>::iterator pid_it;
```
Alternatively, an STL iterator can indicate the type of element that it can point at, e.g.:
```
std::list<int> pid_list;
std::list<int>::iterator int_it;
```

### Constants
Constants, wherever they are used, are **ALL_CAPITALS**.
....However, uf a constant/#define is specific to a class or C++ file, then the name needs to start with the name of the class or filename.
e.g.
```
#define AD741x_EXAMPLE_DEFINE
class AD741x {}
```

### Member variables
Variables that are members of a class (sometimes called fields) are **under_scored**, with a trailing underscore added.
E.g.:
```
int example_int_;
```

# Function/Variable scopes
As it is possible to declare variables/functions in different ways such as to state that they are local to a function, global to a file, or universal to the system. I've decided that the following naming system is to be used when declaring things in this manner:

## Local
I define Local as:
* Variable which is created within the function, and will be destroyed once the function is completed.
  * note static declared local variables, will be stated later on
* Function which is declared as static
* Private functions/variables within a class

In this case the name should *end* with a `_` (similar to the Member variables example above):
```
int good_example_;
static int exampleFunction_(int example_arg_);
```

## Global
I define Global as:
* Variable which is defined outside of a function (i.e. global to the file it is declared within), **however** not used anywhere else within the system.
* Protected functions/variables within a class (note, it will still need to end with '_')

In this case the name should *start* with a `_`
```
int _good_example;
protected int _member_example_
```

## Universal
I define Univsersal as:
* Variable which is defined outside of a function, and used in multiple files (i.e. other files make use of **extern**)
* Public functions/variables within a class (this overrides the Member variable example above; so no underscore)

In this case the name should just be normal (no extra underscores).
The main reason for this, is due to STM32CubeMX; this generates the `HandleTypeDef`'s without any underscores before or after the name. I therefore want these to be used within my tasks, for which I use **extern** to pull them across.