Relight releases can be found a this url:

[https://github.com/cnr-isti-vclab/relight/releases](https://github.com/cnr-isti-vclab/relight/releases)

If you want to use the bleeding edge latest build, you can find them here (you need to login in Github):

https://github.com/cnr-isti-vclab/relight/actions

where you select your system, pick the latest commit and download the executables in the Artifact section.
You  might want to install **Python** (version 3.something) and a few Python packages (**opencv-python**, **sklearn** and **pyvips*) for some of the features such as computing normals and web friendly format.

## Windows
Unzip the windows portable and you can run the relight.exe, you might need to install the vc_redist.x64.exe and the system will ask for a reboot, but it is not really needed.
If Windows is protecting your PC, you can allow this executable to run with a right click on the executable selecting Properties, General tab and unblock the Security section.

Make sure you installed 'pip' when [installing Python](https://www.python.org/downloads/).
Tou need to set the path of the executable in the File->Preferences->Scripts dialog. To find the exe location open a terminal (Command Prompt) and type `where python`.

From the command prompt run `pip install opencv-python sklearn pyvips`.
To properly install pyvips you also need to install the libvips executable from [github](https://github.com/libvips/libvips/releases).

## Mac

Extract zip
Move "relight.app" to Application folder
Right click on relight.app ➡️ Show package content (🇫🇷 : Afficher les contenus du paquet)
Navigate to Content
Right click on "Macos" folder ➡️ New terminal at folder
_ (🇫🇷 : Nouveau terminal au dossier)

Enter : chmod +x relight
Open MacOS folder, open "relight". It will say that it's not from a certified developper
Open System Preferences panel ➡️ Security ➡️ Open anyway in "General" tab.
Close everything, you should be able now to open relight.app directly from the Application folder.

You might have some permissions problem, here is it how to solve the issue:

https://support.apple.com/en-gb/guide/mac-help/mh40616/mac

## Linux

Just download the appimage, extract it from the zip and mark it as executabl: Right mouse click -> Properties -> Permissions -> Allow executing file), or using the command line:

`chmod +x Relight_linux.appimage`

In Ubuntu:

`sudo add-apt-repository universe
sudo apt install python3 python3-pip libvips-dev
pip3 install --user opencv-python sklearn pyvips`




