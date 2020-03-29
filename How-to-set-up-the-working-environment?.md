# Setting the Development Environment
It is assumed that you have already downloaded Unity. Then:
* Download Visual Studio 2019 Community edition from [here](https://visualstudio.microsoft.com/vs/). Note that Visual studio is different from Visual Studio Code. We want Visual Studio.
* When the download is done, open the file. You will have Visual Studio Installer in front of you. Then, install Visual Studio with ".NET Desktop Development" selected.
* Download and install .NET Framework 4.7.1 from [here](https://dotnet.microsoft.com/download/visual-studio-sdks?utm_source=getdotnetsdk&utm_medium=referral).

You are ready to continue the next part.



# Setting the GitHub Connection
* Download and install [GitHub Desktop](https://desktop.github.com/).
* By using this application, clone this repository into your local folder.
* Open the Unity3D and then open the project that you have just cloned.
* Go to Edit -> Project Settings -> Editor.
* Then, from the "Version Control" drop down, choose "Visible Meta Files". 
* Finally, from the “Asset Serialization” drop down, choose “Force Text”.

 It is important that these are done. **If you do not do this, your GitHub commits and pulls will NOT work.**

# Setting the tools for Code Standard
* **ReSharper** is an extension of Visual Studio which does analysis of code quality and helps us having a code standard. If you have "GitHub Student Package", it is free to download. Else, you can get free student license by having a "JetBrains" account.
* Download ReSharper from [here.](https://www.jetbrains.com/resharper/)
* Install all packages except C++ developer kit.
* After you install the extension, open the Visual Studio.
* Select Extensions -> ReSharper. If you see "Why ... is disabled", click on it.
* Here, logout and login with your JetBrain accounts, and you will be able to see your license.
* Make sure that your ReSharper extension is activated.

# Starting to work

* In the Unity, select Assets -> Open C# Project. 
* Then, in the opening folder double click to .sln file and you are ready to code!

