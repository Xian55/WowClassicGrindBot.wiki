When the `FrameConfiguration` indicates that the `Frame configuration was successful! Configuration saved!` that means two cells have been validated successfully which are the **Player Race** and **Player Class**. 

The rest of the cells have to be validated by the user. Obviously no need to check all of them, but will try to give a hint which one you should definitely look at before starting the journey.

**So incase any of the following values looking most likely too big. You have to do the `FrameConfiguration` as many times as you don't notice any issues!**

### 1. Route Component
![Route Component](https://user-images.githubusercontent.com/367101/149630114-333a2d7c-be52-4f09-b274-8abe65b9779f.png)
* Look at the **[x,y]** coordinates. Both of the **x** and **y** values supposed to be between 0-100.
* On the other hand the correct zone name should show up as well.
<hr>

### 2. Player Component - No target - important the values have to remain the same as you move your character or rotate the camera
![Player Component 2](https://user-images.githubusercontent.com/367101/149630313-ad23d2fb-7651-4151-8b4c-ff1c363e5354.png)
* At this state you already logged in with the character and haven't pressed `Init State` button
* No target selected!
* **Race and Class**: Top right corner: the player race and player class should show up. in the image its `Gnome Mage`
* **Level**: should show up properly. In the image its **Level 63**
* **Health / Resource**: should show the player current health and resource(mana/rage/energy) in the image its 4415 hp and 7451 mana
* **Bag Items**: must be `0 / 0`
* **Actionbar / Spell / Talent**: must be `0 / 0 / 0`
* **Target:** should show `Kills: 0`
<hr>

### 3. Player Component - Target selected - important the values have to remain the same as you move your character or rotate the camera
![Player Component 2](https://user-images.githubusercontent.com/367101/149630285-754e9156-40a1-4ef8-b628-ce17a7b96598.png)
* Select a nearby npc or yourself as target
* Look at the **Target** section, the npc full name has to show up - or your partial player name - in brackets the target level like `(58)` in the image the percentage shows the target health.
<hr>

### 4. Player Component - Target selected - pressed `Init State` button
![Player comp](https://user-images.githubusercontent.com/367101/149630802-ffef0cd3-fbd4-4e22-9ea1-485785c76f67.png)
![Player Component 3](https://user-images.githubusercontent.com/367101/149630746-a27cd0d0-d085-4a6d-985e-e1227e5a8c2e.png)
* Press the `Init State` button in order to start the obtain the BagItems / Actionbar / SpellBook / Talent
* In the game chat should see, `Flush State` message.
* Should see the corresponding values incrementing at BlazorServer.
* You can add up your spent talent points in the in-game talent window
* [Actionbar](https://wowwiki-archive.fandom.com/wiki/ActionSlot) reflects what is the highest used slot index.

### 5. Goals Component - Have any npc selected as target
![Goals component](https://user-images.githubusercontent.com/367101/149630888-c290ea8f-fc72-4d4b-93c3-1f5b4fbfab8a.png)
* You should look at the `Goals -> 15 - 20` where the `15` is the minimum range and `20` is the maximum estimated ranged from the target.
* As you move with your character you should see this two value changing.
