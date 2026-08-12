# Global Game Rules:
- This modpack has the following default gamerules set each time the world is started:
  - doInsomnia: false
  - doPatrolSpawning: false
  - disableRaids: true
  - playersSleepingPercentage: 0
  - doTraderSpawning: false
  - keepInventory: true
- If you wish to disable any of these rules, you can delete the respective lines in the file `kubejs\server_scripts\global_game_rules.js`

# Controller support
- this modpack has controllable and on screen keyboard installed
- the quick action menu (left d-pad is configured to many useful keybinds by default)
## default keybinds (xbox controller):
- JEI Bookmark recipe: left joystick button
- On screen keyboard: left menu button

# Hostile Mob disable
- Hostile mobs do not spawn outside of spawners in overworld under normal difficulty
- You can enable hostile mobs by simply setting your difficulty to hard.
- If you want to play normal or easy with mobs, you can clear out the contents of the file `config\incontrol\spawn.json` (set the file text to just `[]`)

# Biomes Particle remove
- Biomes in Oh the Biomes no longer have their particles removed
  - if you want to reenable particles, remove the folder `kubejs\data\biomeswevegone\worldgen\biome`

# How do I add new recipes for furniture cutting?

1) Enable dev features by modifying `kubejs\startup_scripts\library\kube_js\is_dev_helper.js` to `const isDev = true`
2) Add the minecraft id's you want to be considered into the stonecutting recipes to `kubejs\startup_scripts\src\core_mechanics\stone_cutting\furniture_cutting\furniture_list.js`

3) open minecraft and open a world (if on server just start the server) 
4) exit world and close minecraft (or close the server)
5) open minecraft and open the world you want to play (or start the server again)

The scripts should read through all of the minecraft ids provided in the furniture list file and assign them to a wood type if the item name contains a wood name (in English).

After your done I suggest reverting the change to `is_dev_helper.js` back to `const isDev = Platform.isLoaded('probejs')` so your minecraft doesn't try to re-evaluate the recipes every time you load up the world.

## If you want to make this available for other modpacks
You need to copy the feature folder from `kubejs\startup_scripts\src\core_mechanics\stone_cutting` and my custom kubeJS library scripts from `kubejs\startup_scripts\library` to somewhere in your `kubejs\startup_scripts` folder of your modpack.  I've never tested this so be warned it might work.