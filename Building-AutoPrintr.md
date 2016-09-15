## Required tools:

* [Visual Studio 2013](https://www.visualstudio.com/) (other version not tested yet)
* [NSIS 3.0](http://nsis.sourceforge.net/Main_Page)
  * [SimpleSC](http://nsis.sourceforge.net/NSIS_Simple_Service_Plugin), [Download](http://nsis.sourceforge.net/mediawiki/images/c/c9/NSIS_Simple_Service_Plugin_1.30.zip) (unpack _SimpleSC.dll_ to _C:/Program Files (x86)/NSIS/Plugins/*_)
* [7-Zip](http://www.7-zip.org/)

## Building process


## Pusher API key

Key is stored inside file `AutoPrintr/modules/Credentials.cs`:
```C#
    public const string SrvXT = "YOUR_KEY_HERE";
```
Then execute next command in gitshell:

```
git update-index --assume-unchanged AutoPrintr/modules/Credentials.cs
```

This command will prevent commiting this filw to repo, if it will change.


1. Open project in VS
2. Check path to NSIS ans 7z in "After build" events tab in project properties
3. Select build type "Release"
4. Press menu item "Build solution"

## Building result

* installer\AutoPrintr_install.zip
* installer\AutoPrintr_install.7z
* installer\AutoPrintr_install.exe






