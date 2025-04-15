Making a good `FrameConfiguration` is essential in order to reliably obtain the in-game state to the backend.

Be sure to disable any kind of third party software which changes the image output for example [f.lux](https://justgetflux.com/). Windows night light does not interfere.

Be sure to disable the in-game glow effect with
```
/console ffxGlow 0
```
and the color balance is set to default

![image](https://github.com/user-attachments/assets/f31dca91-e5ce-47b3-a5c8-155766a65512)

Sample image of the Dwarf/Gnome starting zone
![image](https://github.com/user-attachments/assets/67aab1a9-d24c-42eb-b889-875c2c7edf1d)


In this topic I would like give a few handy tips how to create a good one. These steps attempts to give some guides about how create the best `DataFrame`.

1. Make sure the in-game camera is still.
1. The background at the top left corner of the game window is still, there are no movement.

### Good example
* ![Good background](https://user-images.githubusercontent.com/367101/150934501-29b0c7d3-b509-4bc1-b95f-06fccdf81685.png)
* There are no meaningful color difference.
* Darker background color around the top left corner yields better result.

### Bad example
* ![Bad background](https://user-images.githubusercontent.com/367101/150934815-371850a6-7ba4-4ce4-ba10-33e33d612caf.png)
* There are at least two different colors, the skybox and the tree leaves

---

### (Optional) New way - Increase addon cell size

Please look at [PR 402](https://github.com/Xian55/WowClassicGrindBot/pull/402)

---

### (Optional) Old way - Increase addon cell size

With some game resolution and windows GUI scale combo, its really hard to create a good `FrameConfiguration`. That case you can try increase the `CELL_SIZE` which is by default `1`. With this change it is less likely to bleed one cell to an another cells location due rounding errors.

To do that first have to find out what game version is running. Then have to remember what name you put in the addon `Title`, during the `Addon Config` process.

`{GameVersion}` can run either run **Season of Mastery** or **Classic TBC**
* `C:\Program Files (x86)\World of Warcraft\_classic_era_\` -> **Season of Mastery**
* `C:\Program Files (x86)\World of Warcraft\_classic_\`     -> **Classic TBC**

`{AddonTitle}`
* Let the addon title be = `Deluge` for this example

Navigate to the following location
* `{GameVersion}\Interface\AddOns\{AddonTitle}\{AddonTitle}.lua`
* example `C:\Program Files (x86)\World of Warcraft\_classic_\Interface\AddOns\Deluge\Deluge.lua`

Open the previously mentioned file and find the following text and edit from - around 17th line
```lua
local CELL_SIZE = 1 -- 1-9 
```
to
```lua
local CELL_SIZE = 3 -- 1-9 
```
Make sure to save it. Incase the game is already running type `/reload` in order to active the changes. 

As a result the cells at the top left corner should appear bigger.


