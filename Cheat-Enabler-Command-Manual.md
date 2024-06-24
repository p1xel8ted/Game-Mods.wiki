## Tip<br>

Generate a manual of sorts using the `man` command. For example, to get information on the `additem` command you would enter `/man additem`<br>

### `man`<br>
**Description:** Display the manual for a specified command<br>
**Usage:** `/man command`<br>

## Custom Commands<br>
These are commands I've added to be used in conjunction with the built-in commands.<br>

### `additembyid`<br>
**Description:** Add a specified item to the player's inventory by item ID.<br>
**Note:** Use `/finditemid` to find an items ID and name. i.e. `/finditemid albino` will return all items with the word albino in them.<br>
**Usage:** `/additembyid itemID [amount]`<br>

### `savegame`<br>
**Description:** Save the game.<br>
**Usage:** `/savegame`<br>

### `getworldquestskipwithergatebreakpoints`<br>
**Description:** Get the breakpoints for the `skiptoworldquestwithergate` command.<br>
**Usage:** `/getworldquestskipwithergatebreakpoints`<br>

### `getworldquestskipnelvaribreakpoints`<br>
**Description:** Get the breakpoints for the `skiptoworldquestnelvari` command.<br>
**Usage:** `/getworldquestskipnelvaribreakpoints`<br>

### `getworldquestskipbreakpoints`<br>
**Description:** Get the breakpoints for the `skiptoworldquest` command.<br>
**Usage:** `/getworldquestskipbreakpoints`<br>

### `getworldquestskipepiloguebreakpoints`<br>
**Description:** Get the breakpoints for the `skiptoworldepilogue` command.<br>
**Usage:** `/getworldquestskipepiloguebreakpoints`<br>

### `printallbbquests`<br>
**Description:** Print all bulletin board quests.<br>
**Usage:** `/printallbbquests`<br>

### `printallmail`<br>
**Description:** Print all mail.<br>
**Usage:** `/printallmail`<br>

### `printallnpcs`<br>
**Description:** Print all NPCs.<br>
**Usage:** `/printallnpcs`<br>

### `printallprofessions`<br>
**Description:** Print all professions.<br>
**Usage:** `/printallprofessions`<br>

### `printallquests`<br>
**Description:** Print all quests.<br>
**Usage:** `/printallquests`<br>

### `printallscenes`<br>
**Description:** Print all scenes.<br>
**Usage:** `/printallscenes`<br>

### `printallseasons`<br>
**Description:** Print all seasons.<br>
**Usage:** `/printallseasons`<br>

### `printallstats`<br>
**Description:** Print all stats.<br>
**Usage:** `/printallstats`<br>

### `printcompletedquests`<br>
**Description:** Print all completed quests.<br>
**Usage:** `/printcompletedquests`

### `printromancenpcs`<br>
**Description:** Print all romance NPCs.<br>
**Usage:** `/printromancenpcs`<br>

## Built-in Commands<br>

### `abandonquest`<br>
**Description:** Abandon a specified quest. This command will abandon the quest and remove it from the player's quest log.<br>
**Note:** Use `/printcompletedquests` to see a list of completed quests<br>
**Usage:** `/abandonquest questName`<br>

### `adddevitems`<br>
**Description:** Adds a full set of golden tools to the player's inventory.<br>
**Usage:** `/adddevitems`<br>

### `addexp`<br>
**Description:** Add experience points to a specified profession.<br>
**Valid Professions:** Use `/printallprofessions` to see a list of valid professions.<br>
**Usage:** `/addexp professionName amount`<br>

### `additem`<br>
**Description:** Add a specified item to the player's inventory by item name. <br>
**Note:** Use `/finditemid` to find an items ID and name. i.e. `/finditemid albino` will return all items with the word albino in them.<br>
**Usage:** `/additem itemName [amount]`<br>

### `addmoney`<br>
**Description:** Add money to the player's inventory. The source of the money is recorded internally as `Exploration` <br>
**Usage:** `/addmoney amount`<br>

### `addpermenentstatbonus`<br>
**Description:** Add a permanent bonus to a player's stat.  <br>
**Valid Stats:** Use `/printallstats` to see a list of valid stats.<br>
**Usage:** `/addpermenentstatbonus statName amount`<br>

### `addrangeofitems`<br>
**Description:** Add a range of items to the player's inventory starting at the specified item name. For example if the item code of the entered item is `15324` and the range is 5, the player will receive items `15324`, `15325`, `15326`, `15327`, `15328`.<br>
**Usage:** `/addrangeofitems itemName range [amount]`<br>

### `addstat`<br>
**Description:** Add a specified amount to a player's stat temporarily.  <br>
**Valid Stats:** Use `/printallstats` to see a list of valid stats.<br>
**Usage:** `/addstat statName amount`<br>

### `addtime`<br>
**Description:** Add a specified amount of time to the current day.  <br>
**Usage:** `/addtime hours`

### `brinestonedeepssaved`<br>
**Description:** Set the 'Brinestone Deeps Saved' status.  <br>
**Usage:** `/brinestonedeepssaved true|false`<br>

### `despawnpet`<br>
**Description:** Despawn the current pet.  <br>
**Usage:** `/despawnpet`<br>

### `divorceNPC`<br>
**Description:** Divorce the currently married NPC.  <br>
**Notes:* The `npcName` parameter is currently not used by the code that executes this command.<br>
**Usage:** `/divorceNPC npcName`<br>

### `enabledaycycle`<br>
**Description:** Enable or disable the day cycle.<br>  
**Usage:** `/enabledaycycle true|false`<br>

### `FixPets`<br>
**Description:** Fix the pets. This command will bring all pets to the player's location.<br>
**Usage:** `/FixPets`<br>

### `getrelationships`<br>
**Description:** Get all relationships in the game.  <br>
**Usage:** `/getrelationships`<br>

### `getstat`<br>
**Description:** Get the current value of a specified stat. <br> 
**Valid Stats:** Use `/printallstats` to see a list of valid stats.<br>
**Usage:** `/getstat statName`<br>

### `godmode`<br>
**Description:** Enable or disable god mode. Sets noClip (move through walls etc.) to true, and increases move speed and jump height.<br>
**Usage:** `/godmode true|false`<br>

### `hidePlayer`<br>
**Description:** Hide the player. <br> 
**Usage:** `/hidePlayer`<br>

### `lockmines`<br>
**Description:** Lock all mines in the game. <br> 
**Usage:** `/lockmines`<br>

### `marryNPC`<br>
**Description:** Marry a specified NPC.  <br>
**Valid NPCs:** Use `/printromancenpcs` to see a list of valid NPCs.<br>
**Usage:** `/marryNPC npcName`<br>

### `noclip`<br>
**Description:** Enable or disable noClip (move through walls etc.) mode.  <br>
**Usage:** `/noclip true|false`<br>

### `pausetime`<br>
**Description:** Pause the progression of time in the game.  <br>
**Usage:** `/pausetime`<br>

### `resetalldecoration`<br>
**Description:** Reset all decorations in the game.  <br>
**Usage:** `/resetalldecoration`<br>

### `resetanimals`<br>
**Description:** Reset all animals.  <br>
**Usage:** `/resetanimals`<br>

### `resetcharacterprogress`<br>
**Description:** Reset the progress for a specified character.<br>  
**Usage:** `/resetcharacterprogress progressName`<br>

### `resetfoodstats`<br>
**Description:** Reset the player's food stats. Removes all stats gained from food.<br>
**Usage:** `/resetfoodstats`<br>

### `resetfarminginfo`<br>
**Description:** Reset all farming information. This will destroy all farm tiles in the active scene.<br>
**Usage:** `/resetfarminginfo`<br>

### `resethelpnotifications`<br>
**Description:** Reset all help notifications.<br>
**Note:** The `mailName` parameter is currently not used by the code that executes this command.<br>
**Usage:** `/resethelpnotifications mailName`<br>

### `resetinventory`<br>
**Description:** Reset the player's inventory.  <br>
**Usage:** `/resetinventory`<br>

### `resetmail`<br>
**Description:** Reset all mails.  <br>
**Usage:** `/resetmail`<br>

### `resetmoney`<br>
**Description:** Reset the player's money to zero.  <br>
**Usage:** `/resetmoney`<br>

### `resetpermanentstatbonuses`<br>
**Description:** Reset all permanent stat bonuses for the current character. <br> 
**Usage:** `/resetpermanentstatbonuses`<br>

### `resetprogress`<br>
**Description:** Reset the game's progress.  <br>
**Usage:** `/resetprogress`<br>

### `resetquests`<br>
**Description:** Reset **all** quests.  <br>
**Usage:** `/resetquests`<br>

### `resetrelationships`<br>
**Description:** Reset **all** relationships in the game.  <br>
**Usage:** `/resetrelationships`<br>

### `resetskills`<br>
**Description:** Reset **all** skills.<br> 
**Usage:** `/resetskills`<br>

### `resetworldprogress`<br>
**Description:** Reset the progress for the game world. <br> 
**Usage:** `/resetworldprogress progressName`<br>

### `sendmail`<br>
**Description:** Send a mail to the player.  <br>
**Valid Mail:** Use `/printallmail` to see a list of valid mail ID's.<br>
**Usage:** `/sendmail mailID`<br>

### `setarenaboss`<br>
**Description:** Set the arena boss by name. <br> 
**Usage:** `/setarenaboss bossName`<br>

### `setbirthday`<br>
**Description:** Set the player's birthday.<br>  
**Usage:** `/setbirthday season day`<br>

### `setbulletinboardquest`<br>
**Description:** Set a specified bulletin board quest. <br>
**Valid Quests:** Use `/printallbbquests` to see a list of valid quests.<br>
**Usage:** `/setbulletinboardquest questName`<br>

### `setcharacterprogress`<br>
**Description:** Set the progress for a specified character.  <br>
**Usage:** `/setcharacterprogress progressName`<br>

### `setclothinggloves`<br>
**Description:** Set the player's clothing gloves.  <br>
**Usage:** `/setclothinggloves glovesID`<br>

### `setday`<br>
**Description:** Set the current day in the game. <br> 
**Usage:** `/setday dayNumber`<br>

### `setdaya`<br>
**Description:** Set the current day to type A.<br>  
**Usage:** `/setdaya`<br>

### `setdayb`<br>
**Description:** Set the current day to type B.<br>  
**Usage:** `/setdayb`<br>

### `setdayfoggy`<br>
**Description:** Set the current day to foggy.  <br>
**Usage:** `/setdayfoggy`<br>

### `setdaygloomyrain`<br>
**Description:** Set the current day to gloomy rain. <br>
**Usage:** `/setdaygloomyrain`<br>

### `setdaylightsnow`<br>
**Description:** Set the current day to light snow. <br> 
**Usage:** `/setdaylightsnow`<br>

### `setdayspeed`<br>
**Description:** Set the speed of the day cycle.<br>  
**Valid Speeds:** `0`, `1`, `10`, `100`, `1000`.<br>
**Usage:** `/setdayspeed speed`<br>

### `setdayrain`<br>
**Description:** Set the current day to rain. <br> 
**Usage:** `/setdayrain`<br>

### `setdayseasonalparticle`<br>
**Description:** Set the current day to seasonal particle effect.  <br>
**Usage:** `/setdayseasonalparticle`<br>

### `setdaywindy`<br>
**Description:** Set the current day to windy.  <br>
**Usage:** `/setdaywindy`<br>

### `setexp`<br>
**Description:** Set the experience points for a specified profession.<br>  
**Valid Professions:** Use `/printallprofessions` to see a list of valid professions.<br>
**Usage:** `/setexp professionName amount`<br>

### `sethealth`<br>
**Description:** Set the player's health.  <br>
**Usage:** `/sethealth amount`<br>

### `setmana`<br>
**Description:** Set the player's mana.  <br>
**Usage:** `/setmana amount`<br>

### `setmaxfoodstats`<br>
**Description:** Set the maximum food stats for the player.<br>  
**Usage:** `/setmaxfoodstats amount`<br>

### `setnpcquest`<br>
**Description:** Set a specified NPC quest. The quest is generated randomly. <br>
**Valid NPCs:** Use `/printallnpcs` to see a list of valid npcs.<br>
**Usage:** `/setnpcquest questName`<br>

### `setpreplaceddecorations`<br>
**Description:** Set pre-placed decorations.  <br>
**Usage:** `/setpreplaceddecorations`<br>

### `setrelationship`<br>
**Description:** Set the relationship level with a specified NPC.  <br>
**Valid NPCs:** Use `/printallnpcs` to see a list of valid npcs.<br>
**Usage:** `/setrelationship npcName amount`<br>

### `setseason`<br>
**Description:** Set the current season in the game. <br> 
**Valid Seasons:** Use `/printallseasons` to see a list of valid seasons.<br>
**Usage:** `/setseason seasonName`<br>

### `setstat`<br>
**Description:** Set a player's stat to a specific amount.<br> 
**Valid Stats:** Use `/printallstats` to see a list of valid stats.<br>
**Usage:** `/setstat statName amount`<br>

### `settime`<br><br>
**Description:** Set the current time to a specific hour.  <br>
**Usage:** `/settime hour`<br>

### `setuiactive`<br>
**Description:** Set the UI active or inactive.  <br>
**Usage:** `/setuiactive true|false`<br>

### `setuiactivebutactionbar`<br>
**Description:** Set the UI active or inactive except for the action bar.  <br>
**Usage:** `/setuiactivebutactionbar true|false`<br>

### `setworldprogress`<br>
**Description:** Set the progress for the game world. <br> 
**Usage:** `/setworldprogress progressName`<br>

### `setzoom`<br>
**Description:** Set the camera zoom level. <br>
**Valid Levels:** `1`, `2`, `3`, `4`.<br>
**Usage:** `/setzoom zoomLevel`<br>

### `skipday`<br>
**Description:** Skip one day in the game.  <br>
**Usage:** `/skipday`<br>

### `skipday`<br>
**Description:** Skip a specified number of days in the game.  <br>
**Usage:** `/skipday days`<br>

### `skipintro`<br>
**Description:** Skip the game's intro sequence (not the splash screens)  <br>
**Usage:** `/skipintro`<br>

### `skiptonpccycle`<br>
**Description:** Skip to a specified NPC cycle.  <br>
**Valid NPCs:** Use `/printallnpcs` to see a list of valid npcs.<br>
**Usage:** `/skiptonpccycle npcName cycleNumber`<br>

### `skiptoworldepilogue`<br>
**Description:** Skip to a specified world epilogue. Will trigger the specified cutscenes and quests.<br>
**Valid Breakpoints:** `0`,`1`,`2`,`3`,`4`<br>
**Affected Quests/Progress:** Use `/getworldepilogueskipbreakpoints` i.e. `/getworldepilogueskipbreakpoints 3`<br>
**Usage:** `/skiptoworldepilogue breakpoint`<br>

### `skiptoworldquest`<br>
**Description:** Skip to a specified world quest.  <br>
**Valid Breakpoints:** `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`<br>
**Affected Quests/Progress:** Use `/getworldquestskipbreakpoints` i.e. `/getworldquestskipbreakpoints 3`<br>
**Usage:** `/skiptoworldquest breakpoint`<br>

### `skiptoworldquestnelvari`<br>
**Description:** Skip to a specified world quest in Nelvari.  <br>
**Valid Breakpoints:** `0`, `1`, `2`, `3`, `4`, `5`, `6`, `7`, `8`<br>
**Affected Quests/Progress:** Use `/getworldquestskipnelvaribreakpoints` i.e. `/getworldquestskipnelvaribreakpoints 6`<br>
**Usage:** `/skiptoworldquestnelvari breakpoint`<br>

### `skiptoworldquestwithergate`<br>
**Description:** Skip to a specified world quest in Withergate.  <br>
**Valid Breakpoints:** `1`, `6`, `7`, `8`, `9`, `10`, `11`, `12`, `13`, `14`, `15`, `16`, `17`, `18`, `19`<br>
**Affected Quests/Progress:** Use `/getworldquestskipwithergatebreakpoints` i.e. `/getworldquestskipwithergatebreakpoints 7`<br>
**Usage:** `/skiptoworldquestwithergate breakpoint`<br>

### `spawnpet`<br>
**Description:** Spawn a pet.  <br>
**Usage:** `/spawnpet petName`<br>

### `startquest`<br>
**Description:** Start a specified quest.  <br>
**Valid Quests:** Use `/printallquests` to see a list of valid quests.<br>
**Usage:** `/startquest questName`<br>

### `teleport`<br>
**Description:** Teleport the player to a specified scene.<br>
**Valid Scenes:** Use `/printallscenes` to see a list of valid scenes.<br>
**Usage:** `/teleport sceneName`<br>

### `TestPlaceAllDecorations`<br>
**Description:** Test place all decorations. <br> 
**Usage:** `/TestPlaceAllDecorations`<br>

### `unlockmines`<br>
**Description:** Unlock all mines in the game.  <br>
**Usage:** `/unlockmines`<br>

### `unpausetime`<br>
**Description:** Resume the progression of time in the game.  <br>
**Usage:** `/unpausetime`<br>