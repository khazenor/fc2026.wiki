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