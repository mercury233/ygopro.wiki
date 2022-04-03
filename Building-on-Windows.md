Draft

***
## Preparation

### Download

* YGOPro distribution

  It is used to obtain **cards database and pictures**, in which database is necessary

* [Visual Studio](https://visualstudio.microsoft.com/vs/community/)

  VS2015 and above versions can be used theoretically. During installation, select **C++ desktop development**

* [DirectX SDK](https://www.microsoft.com/en-US/download/details.aspx?id=6812)

* [git for windows](https://gitforwindows.org/)

  And have GitHub account and [SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)

* [premake5](https://github.com/premake/premake-core/releases)

  There are two kinds of project description files, premake and cmake, but cmake has not been maintained recently

### Dependency Libraries

At present, there is no mature solution for the installation of dependency library on windows, so it is recommended to download **source code** manually and compile statically

* [libevent-2.0.22](https://github.com/libevent/libevent/releases/tag/release-2.0.22-stable)

  Only this version has been tested, and the new version may work

* [FreeType-2.11.1](https://sourceforge.net/projects/freetype/files/freetype2/2.11.1/)

  Only this version has been tested. It is not recommended to use the new version for the time being

* [Irrlicht-1.8.5](https://downloads.sourceforge.net/irrlicht/irrlicht-1.8.5.zip)

  Only this version has been tested and needs to be patched with Chinese support

* [Lua-5.4](https://www.lua.org/download.html)

  Versions 5.2 and earlier are not supported

* [SQLite3](https://www.sqlite.org/download.html)

* [irrKlang](https://www.ambiera.com/irrklang/downloads.html)

  Non open source, download the 32-bit version, can be disabled by changing `USE_IRRKLANG` in premake5.lua, the result is no sound

### Download repo

Just use `git clone`, and add `--recursive` to clone sub modules at the same time, or run `git submodule update --init` after completion

After cloning is finished, enter the `ocgcore` and `script` sub-module dirs and `checkout` to `master` branch.

Commands:
```bash
git clone git@github.com:Fluorohydride/ygopro.git
cd ygopro
git submodule update --init
cd ocgcore/
git checkout master 
cd ..
cd script/
git checkout master 
cd ..
```

### Install Dependency Libraries

* Unzip the downloaded libevent to the project folder and rename it to `event`

* Unzip the downloaded freetype to the project folder and rename it to `freetype`

* Unzip the downloaded irrlicht to the project folder and rename it to `irrlicht`

* Unzip the downloaded irrKlang to the project folder and rename it to `irrKlang`

* Unzip the downloaded lua to the project folder and rename it to `lua`

* Unzip the downloaded sqlite3 to the project folder and rename it to `sqlite3` (**There is a "3"**)

* Unzip the downloaded libevent to the project folder and rename it to `event`

* Copy all folders in the premake folder to the project folder, which contains the premake description files of each dependent library, which can be modified and improved by yourself

### Patch Irrlicht

The original version of Irrlicht does not support Chinese copy and paste, does not support input method, and needs to be patched. Enter the Irrlicht folder and run

```bash
patch -p1 < irrlicht.patch
```

You can also use the [modified version](https://github.com/mercury233/irrlicht) directly

## Generate project files and compile

Install premake5.exe and add it to PATH, or put it directly into the project folder and run

```
premake5 vs2022
```

Then you can use VS to open the YGOPro.sln file in the build folder and compile

At this time, the directory structure should look like this after omitting redundant files:
```
├─bin
├─build
├─cmake
├─event
│  └─include
├─freetype
│  ├─include
│  └─src
├─gframe
├─irrKlang
│  ├─bin
│  ├─include
│  └─lib
├─irrlicht
│  ├─include
│  └─source
│      └─Irrlicht
├─lua
│  └─src
├─ocgcore
├─premake
├─script
├─sound
├─sqlite3
└─textures
```

## Run and Debug

从发行版里把`cards.cdb`和`pics`文件夹和`deck`文件夹和`replay`文件夹复制到项目根目录

把irrklang的3个dll从`irrklang\bin\win32-visualStudio`复制到项目根目录

然后将`bin\release`或`bin\debug`里生成的`ygopro.exe`复制到项目根目录即可运行

也可以在VS中指定工作目录为你正在使用的YGOPro目录以便直接调试

### 使用irrKlang pro

irrKlang是商业软件，但其所有功能都是免费的，只是免费版发布的时候必须带dll不能静态编译，所以没必要使用它的pro版

如果一定要用pro版，购买后可以把plugins里的ikpMP3一起编译了，具体过程略

但在VS中调试时要用免费版的lib，pro版的lib不支持调试

