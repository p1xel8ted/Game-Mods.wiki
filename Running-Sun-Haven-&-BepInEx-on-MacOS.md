## Notes

Guide was compiled using a Big Sur virtual machine (and later verified on a Sonoma machine) and absolutely no knowledge of MacOS.
> Notes for the Sonoma machine - the OS was blocking the application from running, so ensure you allow it in settings.

If you've been directed here for Graveyard Keeper, the core steps are the same.

## Prerequisites

* Sun Haven installed

## Steps

1. Download the [Sun Haven BepInEx - MacOS (Native)](https://www.nexusmods.com/sunhaven/mods/30?tab=files) version.

![](https://i.ibb.co/b39bVg9/mac-12.png)

2. Right click the game in the Steam library
- Click `Properties`
- Click `Manage`
- Click `Browse local files`

![](https://i.ibb.co/4jFPmD5/mac-2.png)

3. Extract the contents of the zip you downloaded in `Step 1` into the `Sun Haven` directory. Ensure you do not extract into a sub-directory!

![](https://i.ibb.co/GCjVLtM/mac-1.png)

4. Right click `Sun Haven` in the title bar and click`common`

![](https://i.ibb.co/9H7Jgms/mac-11.png)![](https://i.ibb.co/0c4zfPs/mac-5.png)

5. Right click the `Sun Haven` folder and click `New Terminal at folder`

![](https://i.ibb.co/M5Lhr4S/mac-6.png)

6. In the resulting Terminal window, enter `chmod u+x run_bepinex.sh` - leave the Terminal window open.

![](https://i.ibb.co/cykzB9c/mac-7.png)

7. At this point, we can test the installation by entering `./run_bepinex.sh` into the Terminal
> You may get a security warning like the one pictured, to resolve - System Settings > Privacy & Security > Scroll down to the Security seciton > Allow Anyway. Re-do Step 7.

![](https://i.ibb.co/1Q6xpmy/mac-8.png)

8. In the Terminal window, enter `pwd` to output the current directory - copy this.

![](https://i.ibb.co/0JFwnZT/mac-9.png)

9. Prepend `"` and append `/run_bepinex.sh" %command` to the directory text you just copied so that it's like below. Obviously, your username will be different to mine. Ensure your path is whatever the `pwd` command gave you.

> "/Users/ben/Library/Application Support/Steam/steamapps/common/Sun Haven/run_bepinex.sh" %command%

10. Right click the game in the Steam library
- Click `Properties`
- Click `General`
- Enter the newly created command/text in `Step 9` into the `Launch options` field.

![](https://i.ibb.co/0CCTt5k/mac-10.png)

11. You should now be able to launch the game via Steam, modded!
