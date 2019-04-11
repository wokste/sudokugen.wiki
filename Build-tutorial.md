Hi potential developer. If you follow the following steps, you should be able to build the project.

# nessesary programs:
- [git](https://git-scm.com/). This tool helps sharing code between developers.
- [Visual Studio](https://visualstudio.microsoft.com/downloads/). This is the development environment and the visual studio 2017 - community edition, works fine. It should be possible to use different compilers as well, but at the current moment, this is untested. Let me know if you encounter any problems and/or you are successful.
- [Premake5](https://premake.github.io/download.html#v5). This tool generates projects, which will help should you decide to use a different compiler. I try to keep up to date with changes in premake, so use the latest version.

# Setup
1. Download project with git. The location on the harddisk doesn't really matter.
2. Add catch library to the codebase. In the project root directory, make a folder 'Libs' and make a subFolder 'Catch'. Download the single header catch.hpp from [here](https://github.com/catchorg/Catch2/releases) and place it in this folder.
3. Add premake to your path variable. This allows easy access to premake. In windows, go to the 'Environment Variables' and look for Path. Add the install directory of premake here.
4. In the project dir, double-click on 'premake vs2017.cmd'. If you use a different compiler, look at the script for inspiration. It isn't a long script so you should be fine.
5. A visual studio project will be generated in '\Projects\Vs2017\' Open the solution.

# Explanation
In the solution are three projects.
* SudokuLib is the largest part of the code. It is a static library shared between the other two projects.
* SudokuGen is basically only the main function.
* Tests is a project with unittests. Run this if you want to know whether your changes broke something.

# FAQ:

Q: Premake doesn't generate a project. What can I do?

A: Run it in a terminal. You see output more easily there.

Q: Do you have a coding standard?

A: Not really. Limit number of libraries, use modern c++, run unittests, etc.

Q: How do I add files in my project?

A:

1. Save files in your IDE, if it is open.
2. Add files in your filesystem. They will be 0kb in size.
3. Run premake again.
4. Your IDE should trigger a refresh. If he doesn't understand it, restart your IDE.