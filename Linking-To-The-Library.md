Whether you've downloaded binaries from our [releases](https://github.com/xNWP/xTGA/releases) page or you've compiled them yourself by following our guide [Compiling The Code](https://github.com/xNWP/xTGA/wiki/Compiling-The-Code), the remainder of this guide will assume you have the binaries ready to go.

### Table Of Contents ###
1. [Linking For Windows](#linking-for-windows)
      - [C++](#link-windows-cpp)
      - [C](#link-windows-c)
2. [Linking For Linux](#linking-for-linux)
      - [C++](#link-linux-cpp)
      - [C](#link-linux-c)

<a name="linking-for-windows"></a>
Linking For Windows
-------------------
Going forward we will assume that you are using Visual Studio as this is the most common IDE for Windows development.
We will be using Visual Studio 2019, however the steps should be pretty much the same for any version of Visual Studio other than minor UI differences.

<a name="link-windows-cpp"></a>
#### C++ ####
Let's start by creating a basic C++ project in Visual Studio.

[![Visual Studio New Project](https://raw.githubusercontent.com/xNWP/xTGA/wiki-files/images/vs-new-project.png)](https://raw.githubusercontent.com/xNWP/xTGA/wiki-files/images/vs-new-project.png)

And create a simple console app.

[![Visual Studio New Console App](https://raw.githubusercontent.com/xNWP/xTGA/wiki-files/images/vs-console-app.png)](https://raw.githubusercontent.com/xNWP/xTGA/wiki-files/images/vs-console-app.png)

After our project is created we're going to navigate to the folder Visual Studio created for the solution. Under the project folder (the folder containing the .vcxproj file) we're going to create a new folder called "dependencies", in there we'll place our xTGA folder containing the binaries and header files. If this was a proper project it is advised to instead compile the code yourself and include xTGA in your project as a [git submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules). After including these folders our project tree looks something like this:

[![Visual Studio Link Tree](https://raw.githubusercontent.com/xNWP/xTGA/wiki-files/images/vs-link-tree.png)](https://raw.githubusercontent.com/xNWP/xTGA/wiki-files/images/vs-link-tree.png)

Now, first things first, Visual Studio needs to know where our header files are, so we need to tell the compiler to include the folder containing our headers. This is simple enough, we just right click on our solution, click properties and go to `C/C++ > General > Additional Include Directories` and add the path to the xTGA include folder relative to the project files location. Which in our case is `dependencies\xTGA\include`. Make sure while doing this you set the active configuration to `All Configurations` and the platform to `All Platforms`. Failing to do so will result in the include only working on your currently selected configuration and platform.

[![Visual Studio Include xTGA Headers](https://raw.githubusercontent.com/xNWP/xTGA/wiki-files/images/vs-include-xtga.png)](https://raw.githubusercontent.com/xNWP/xTGA/wiki-files/images/vs-include-xtga.png)

Now for the fun part! Actually linking the library! But before we do that we need to decide whether we want to link the shared library `xTGA.dll` or the static library `xTGAs.lib`. If you're not sure of the difference, the fine folks over at stack overflow [have you covered](https://stackoverflow.com/questions/2649334/difference-between-static-and-shared-libraries). We'll start with the static library since it's a little easier. To link the library we simply need to tell the linker to use `xTGAs.lib` and also tell the linker where the file is.
Let's start with telling the linker where the file is, again in the properties for the project go to `Linker > General > Additional Library Directories`. Make sure you're still on `All Configurations` and `All Platforms` then add the path which in this case is `dependencies\xTGA`.

[![Visual Studio Include Library Location](https://raw.githubusercontent.com/xNWP/xTGA/wiki-files/images/vs-include-libs.png)](https://raw.githubusercontent.com/xNWP/xTGA/wiki-files/images/vs-include-libs.png)

Now we can tell the library to include our `xTGAs.lib` file for linking. But before we jump into that we need to consider what platform + configuration we want to compile for. We can't use a debug library in a release build and vice-versa. For this reason all binary packages contained on the [releases page](https://github.com/xNWP/xTGA/releases) contain both a debug and a release version of the library. The debug versions of the library are suffixed with `_d`. To keep things simple we will use the non-debug versions of the library for the remainder of this tutorial (for this reason we will have to make sure we are on `Release` configuration while compiling our application).

Platform (or architecture) is another thing we must consider, a Win32 (or x86) library will absolutely refuse to work on a Win64 (or x86_64) build and vice-versa. To keep it simple the binaries we are using are Win64 binaries, and so we'll set the platform to x64 for this next setting. In a multi-architecture project you will want to have two versions of the library to link against (an x86 version and an x86_64 version).

With all of that considered, we're going to add `xTGAs.lib` to our linker by navigating to `Linker > Input > Additional Dependencies` and adding the value `xTGAs.lib`.

[![Visual Studio Link Static Library](https://raw.githubusercontent.com/xNWP/xTGA/wiki-files/images/vs-link-static.png)](https://raw.githubusercontent.com/xNWP/xTGA/wiki-files/images/vs-link-static.png)

With that out of the way we should be good to go! Let's rewrite our projects only cpp file to quickly test the library.

```cpp
#include <iostream>
#include "xTGA/xTGA.h"

int main()
{
	std::cout << "Linked with version: " << xtga::WhatVersion() << std::endl;
	return 0;
}
```
We're using the simple function `xtga::WhatVersion()` which simply returns the version of the library (multiplied by 100, i.e. 100 means version 1.0).
Make sure you're on the correct platform for the version of the library you decided to use and build the solution via `Build > Build Solution`.

```
1>------ Build started: Project: MySuperDuperTargaProject, Configuration: Debug x64 ------
1>MySuperDuperTargaProject.cpp
1>Using xTGA in DLL mode. If you are trying to use xTGA as a Static Library, define 'XTGA_STATIC' before including xTGA.h
1>MySuperDuperTargaProject.obj : error LNK2019: unresolved external symbol "__declspec(dllimport) unsigned short __cdecl xtga::WhatVersion(void)" (__imp_?WhatVersion@xtga@@YAGXZ) referenced in function main
1>C:\Users\AORUS\source\repos\MySuperDuperTargaProject\x64\Debug\MySuperDuperTargaProject.exe : fatal error LNK1120: 1 unresolved externals
1>Done building project "MySuperDuperTargaProject.vcxproj" -- FAILED.
========== Build: 0 succeeded, 1 failed, 0 up-to-date, 0 skipped ==========
```

**UH OH!** This is due to the fact that while linking with the static library, the headers are still trying to import the shared libraries symbols via `__declspec(dllimport)` (this is due to how Windows handles shared libraries, this problem doesn't exist on Linux). The fix for this is simple however, simply define `XTGA_STATIC` as described in the build output before including `xTGA.h`. Ideally you'd actually define this as a preprocessor macro by navigating to `C/C++ > Preprocessor > Preprocessor Definitions` in the projects properties. After making the change, we can compile the program successfully!

```cpp
#include <iostream>

#define XTGA_STATIC
#include "xTGA/xTGA.h"

int main()
{
	std::cout << "Linked with version: " << xtga::WhatVersion() << std::endl;
	return 0;
}
```

Running the program gives us the expected output:

[![Visual Studio Link Static Library Output](https://raw.githubusercontent.com/xNWP/xTGA/wiki-files/images/vs-static-output.png)](https://raw.githubusercontent.com/xNWP/xTGA/wiki-files/images/vs-static-output.png)

Now, how about dynamically linking to the shared library? Well that's pretty simple, first off remove the `XTGA_STATIC` define from your file or preprocessor. The rest is pretty straightforward as we've already laid the ground work while linking our static library. Simply change the input library file from `xTGAs.lib` to `xTGA.lib`. The linker will use `xTGA.lib` at compile time to determine where each exported function from `xTGA.dll` is at runtime. Yep, that's it, give it a compile and you should see no errors. However trying to run the program will give you an error:

[![Visual Studio Link Dynamic Library No DLL Error](https://raw.githubusercontent.com/xNWP/xTGA/wiki-files/images/vs-dynamic-nodll.png)](https://raw.githubusercontent.com/xNWP/xTGA/wiki-files/images/vs-dynamic-nodll.png)

This one's pretty simple, Windows has a certain set of directories it will search through to find DLL's it needs for software to run. For now we'll place the DLL in the simplest spot for Windows to find it, the same directory of our executable. Simply copy `xTGA.dll` to the `<Project Name>\x64\Release` folder and give the program a run. If you'd like a more in-depth guide on the search paths of DLL's the [MSDN has you covered](https://docs.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-search-order).

<a name="link-windows-c"></a>
#### C ####

Compiling for C with Visual Studio is deceptively easy, first delete our `.cpp` file, add a new file to the solution and make sure the extension is `.c`. If you fail to do this and try to rename it from `.cpp` to `.c` later on, you're gonna get a lot of errors. In reality there are also a few switches that should be flipped to ensure that the Visual Studio compiler `cl.exe` actually compiles to purely valid C code, but that is outside the scope of this guide and will be ignored (sorry). With that out of the way, let's rewrite our file in valid C code.

```c
#include <stdio.h>

#include <xTGA/xTGA_C.h>

int main()
{
	printf("Linked with version: %u\n", xtga_WhatVersion());
	return 0;
}
```

The two big things to notice are one, we're using the `xTGA_C.h` header instead of `xTGA.h`, and two, we're using the C-interface function `xtga_WhatVersion()`. It's important that while using the libraries C interface to only ever include the `xTGA_C.h` header, any and all other headers in the library do not play nice with C compilers. Also notice that the C version of our `WhatVersion()` function writes almost identical to the C++ version, just with an underscore in place of the scope operator. This pattern is maintained as best as possible throughout the library, making C++ and C documentation mostly interchangeable!

Linking C code to the static library is identical to C++ linking and will be omitted for this reason.

<a name="linking-for-linux"></a>
Linking For Linux
-----------------

For linking for Linux, we're gonna assume that you probably have some experience with how libraries work, and the various flavours of library that exist. The TL;DR of this section is:

- We'll only be using the Release versions of the library to simplify the steps, but in production code your build system should automate switching between debug and release versions accordingly.
- We'll only be using the 64-bit versions of the library to simplify the steps, but again in production code your build system should automate switching between 32-bit and 64-bit versions as needed.
- `libxTGA.so` is the shared library.
- `libxTGAs.a` is the static library.

If any of the above confuses you, read through the [Linking For Windows](#linking-for-windows) section first, the concepts are more or less interchangeable.

<a name="link-linux-cpp"></a>
#### C++ ####

For this guide we'll be using the `g++` compiler (version 9). However the commands we'll be issuing are usually interchangeable with most other Linux C++ compilers such as Clang. First let's take a look at our project layout.

[![Ubuntu Link Tree](https://raw.githubusercontent.com/xNWP/xTGA/wiki-files/images/ubuntu-link-tree.png)](https://raw.githubusercontent.com/xNWP/xTGA/wiki-files/images/ubuntu-link-tree.png)

Let's write our `main.cpp` file to call the libraries function `WhatVersion()` which simply returns the version of the library multiplied by 100 (i.e. 100 means version 1.0). This function is a great way to quickly test that the library is linking without issues.

```cpp
#include <iostream>

#include "xTGA/xTGA.h"

int main()
{
	std::cout << "Linked with version: " << xtga::WhatVersion() << std::endl;
	return 0;
}
```

If we naively try to compile the file `main.cpp` now we'll get a pretty obvious error...

`g++ main.cpp`
```
main.cpp:3:10: fatal error: xTGA/xTGA.h: No such file or directory
  3 | #include "xTGA/xTGA.h"
    |          ^~~~~~~~~~~~~
compilation terminated.
```

Which really isn't too surprising, we of course need to tell our compiler where the headers are! This is quickly fixed with the `-I <path>` switch which points the compiler to any additional header directories. So let's add that and give it a compile.

`g++ -I dependencies/xTGA/include main.cpp`
```
main.cpp:(.text+0x20): undefined reference to `xtga::WhatVersion()`
collect2: error: ld returned 1 exit status
```

More errors! Well again this is not too surprising, our compilers linker needs to know where the xTGA library is (and what it's called) in order to actually link against it! Another compiler switch comes to save the day: `-L <Path To Library>` will tell the compiler where to search for libraries. And the switch `-l <library name>` will tell the compiler the actual name of the library. Keep in mind that for the `-l` command you don't include the `lib` part of the filename nor the file suffix (Linux is weird like that). We'll start by linking to the shared library `libxTGA.so`.

`g++ -I dependencies/xTGA/include -L dependencies/xTGA main.cpp -lxTGA`

This will compile without errors! Running the program however, not so much:

`./a.out: error while loading shared libraries: libxTGA.so: cannot open shared object file: No such file or directory`

The problem is that while we were able to tell the compiler where the shared library is, Linux itself still has no idea where to look. Unfortunately, unlike Windows we can't simply put the `libxTGA.so` file in the same directory as our executable `a.out` and expect it to work. We need to tell Linux exactly how to find the library. There's about a million ways to do this and I recommend giving [this article](http://www.yolinux.com/TUTORIALS/LibraryArchives-StaticAndDynamic.html) a read to get a grasp on just a few of them. We'll be using the technique of adding the path to our shared library to the `/etc/ld.so.conf` file, in this case we'll be adding the line `/home/xnwp/xTGA-Demo/dependencies/xTGA`. After adding the path we need to run `sudo ldconfig` in order for Linux to actually incorporate this new path. With that mess out of the way we can run our program!

```
./a.out
Linked with version: 100
```

Shared libraries are quite a pain on Linux as you can see, so next we'll try using the static library to remove that runtime dependency completely. The command to compile our code is pretty identical, we just need to target the `libxTGAs.a` file instead.

`g++ -I dependencies/xTGA/include -L dependencies/xTGA main.cpp -lxTGAs`

`WALL OF ERRORS`

**DON'T PANIC**. This is expected, the xTGA library also relies on the `pthread` library. The fix for this is simple, add `-lpthread` to your compile command. Give it a compile, run the output, smile :)

`g++ -I dependencies/xTGA/include -L dependencies/xTGA main.cpp -lxTGAs -lpthread`

```
./a.out
Linked with version: 100
```

<a name="link-linux-c"></a>
#### C ####

Linking for C is pretty straightforward, we'll be using the `gcc` compiler (version 9). Again the commands are usually pretty interchangeable with most other Linux C compilers. Let's start by renaming our `main.cpp` file to `main.c` and rewrite the code to be C compliant.

```c
#include <stdio.h>

#include "xTGA/xTGA_C.h"

int main()
{
  printf("Linked with version: %u\n", xtga_WhatVersion());
  return 0;
}
```

The two big things to notice are one, we're using the `xTGA_C.h` header instead of `xTGA.h`, and two, we're using the C-interface function `xtga_WhatVersion()`. It's important that while using the libraries C interface to only ever include the `xTGA_C.h` header, any and all other headers in the library do not play nice with C compilers. Also notice that the C version of our `WhatVersion()` function writes almost identical to the C++ version, just with an underscore in place of the scope operator. This pattern is maintained as best as possible throughout the library, making C++ and C documentation mostly interchangeable!

Now let's give it a compile and make sure it works! Again the syntax is pretty much identical to the `g++` syntax.

`gcc -I dependencies/xTGA/include -L dependencies/xTGA main.c -lxTGA`
```
./a.out
Linked with version: 100
```

Assuming you've instructed Linux about the location of your shared library as described in C++ section, you should get the appropriate output. Hopefully that helps, if you have any further questions do not hesitate to open an issue on our [GitHub](https://github.com/xNWP/xTGA/issues) or contact me on [Twitter](https://twitter.com/ThatNWP).

Linking C code to the static library is identical to C++ linking and will be omitted for this reason.