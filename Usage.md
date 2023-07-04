# Opening
Simply run the .py file or run `py zbot-installer.py` in your favorite terminal.

# Setup
### Directory
When first starting the program, it will ask you to select the Geometry Dash directory that you use.
If you'd like to select the default directory, enter 'y' after.
If you do not, however use the default directory (because you're weird or a pirate), then all you have to do is enter 'n', then input the directory.
Following this is the main setup process.
### Checks
After inputting the directory, the script will check if you have Mega Hack v7 installed. This is because v7 does not work with zBot, unfortunately. However, v6 does!
### Downloading
Once the checks have passed, it starts the downloading process!
First, it downloads zBot. Then, it creates a folder called 'adaf-dll' inside of the Geometry Dash directory.
If you previously had Mega Hack v6 installed, it also moves 'hackpro.dll' inside of it.

With zBot installed, it then downloads GDDLLLoader, a loader for DLLs (who would've guessed).
It is installed by downloading the DLL files from [adafcaefc's Github Repository](https://github.com/adafcaefc/GDDllLoader/releases/) and then placing them inside of the directory.

Okay. Now zBot and GDDLLLoader are installed, what next?
### Keys
The program will then ask for the user's zBot key (which is found in the user's email) and then automatically validating the key via the endpoint get-guid/.
### Finish
Once the key is set up, the installer has finished. And zBot should now be ready to use.

If you have any questions regarding the program, please contact me on Discord (terminite) or create an issue inside of this repository.
If you have trouble getting zBot to work even after using this script, please [join the Discord.](https://discord.gg/TcFmHbYsDm)

Enjoy! 
