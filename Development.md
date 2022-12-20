Once you have followed the steps on the **[Installation](https://github.com/ShrineFox/Persona-5-Mod-Menu/wiki/Installation) page**, you should have the Mod Menu working in-game.  
Perhaps you have ideas for improvements such as bugfixes or new features, or you want to customize the menu for your own purposes.  
Follow these steps to get involved in development!  
Please note, following this is **not necessary** if you only want to play the game with the existing mod!
  
- To learn more about editing and writing flowscript, see the [Intro to Scripting](https://docs.shrinefox.com/flowscript/intro-to-scripting) guide.  
- Or, to report a bug or request a feature, [open an issue here](https://github.com/ShrineFox/Persona-5-Mod-Menu/issues).
  
![Image of ModMenuBuilder program](https://i.imgur.com/mMTTcI3.png)  
# Using a Text Editor
This is the most simple and straightforward way to edit the menu.
1. Download ``ModMenuBuilder.zip`` from the latest release and unzip it.
2. Download and install [Notepad++](https://notepad-plus-plus.org/downloads/).
3. Download and extract ``[AtlusScriptTools.zip](https://drive.google.com/file/d/1OYqS2CGJYVgOnCbgfJXTWAx9jopLMYaq/view?usp=share_link)``.
4. Run ``ModMenuBuilder.exe`` from the extracted  ``ModMenuBuilder`` folder.
5. In the ModMenuBuilder window, specify the path to ``AtlusScriptCompiler.exe`` from the extracted ``AtlusScriptTools`` folder.
6. Also specify the path to the ``EN.CPK`` folder of the mod, found at ``Reloaded-II\Mods\p5rpc.misc.modmenu\P5REssentials\CPK\EN.CPK``.
7. Change the version string to your liking, and edit any ``.flow``/``.msg`` files in the ``Scripts`` folder using Notepad++.
8. If there are no errors, it should output new, successfully compiled scripts and overwrite the original mod!

# Using Visual Studio
You may want to use this method to edit and debug the Builder code itself, or to manage files more easily using the Solution explorer.
1. Install [Visual Studio](https://visualstudio.microsoft.com/vs/community) and the [.NET Framework 4.8 Developer Pack](https://dotnet.microsoft.com/en-us/download/dotnet-framework/thank-you/net48-developer-pack-offline-installer).
2. Download and extract a .zip of [this repository](https://github.com/ShrineFox/Persona-5-Mod-Menu/) (or clone it using [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) or [Github Desktop](https://desktop.github.com/)).
3. Do the same for the following repositories. Clone/extract them to the same location:
 - [AtlusFileSystemLibrary](https://github.com/tge-was-taken/AtlusFileSystemLibrary)
 - [SimpleCommandLine](https://github.com/tge-was-taken/SimpleCommandLine)
 - [ShrineFox.io](https://github.com/ShrineFox/ShrineFox.IO)
4. Open ``ModMenuBuilder.sln`` in Visual Studio.
5. Right click the solution name in the Solution Explorer and choose "Restore Nuget Packages."
6. Make any desired changes to the ``.flow``/``.msg`` or ``.cs`` files in the solution.
7. Run in Debug mode to have changes to ``.flow``/``.msg`` overwrite the files in the ``bin/Debug/Scripts`` directory when the Builder runs.  
  Run in Release mode to have the existing ``.flow``/``.msg`` in the ``/bin/Release/Scripts`` solution take precedent.

# Contributing to this Repository
If you fixed a bug, or want to add a feature/improvement to the official menu, follow these steps!
1. Make a fork of this repository.
2. Clone your fork using [Github Desktop](https://desktop.github.com/).
3. Replace the ``.flow``/``.msg`` files with your edited ones from your ``Scripts`` folder.
4. Also replace any ``.cs`` files you edited.
5. Commit the changes to your repository and push.
6. Open a Pull Request comparing your fork to mine, and submit it.
7. If I approve the changes, they will be merged into this repository and will appear in the next release!