## Notes

* Guide was compiled using Manjaro Plasma and Proton GE; however, the core steps remain the same.
* If you've been directed here for Graveyard Keeper, the core steps are the same.

## Prerequisites

* Sun Haven installed
* Ensure Proton/Proton GE are installed and visible in Steam.

## Steps

1. Right click the game in the Steam library
- Click `Properties`
- Click `General`

![](https://i.ibb.co/yWDJS7G/linux-0.png) 

2. Add `WINEDLLOVERRIDES="winhttp=n,b" %command%` to the Launch Options
> For reference, I use these launch options with ProtonGE `WINEDLLOVERRIDES="winhttp=n,b" PROTON_NO_D3D10=1 DXVK_ASYNC=1 %command%`

![](https://i.ibb.co/ZcKkZcY/linux-1.png)

3. With the Properties window still open, 
 - Click `Compatibility` tab
 - Tick the `Force use of a specific Steam Play compatibility tool`.
 - Choose desired Proton from dropdown ([Sun Haven - ProtonDB](https://www.protondb.com/app/1432860))

![](https://i.ibb.co/YbKKVbb/linux-2.png)

4. Download the [Sun Haven BepInEx (Windows/Wine/Proton)](https://www.nexusmods.com/sunhaven/mods/30?tab=files) version.

![](https://i.ibb.co/KbzBnH7/linux-5.png)

5. Right click the game in the Steam library
- Click `Properties`
- Click `Manage`
- Click `Browse local files`

![](https://i.ibb.co/H7S8Cbn/linux-3.png)

6. Extract the contents of the zip into the game directory. Ensure you do not extract into a sub-directory!

![](https://i.ibb.co/BfBjL9z/linux-4.png)

7. Run the game normally via Steam. Do not run via the exe directly.
