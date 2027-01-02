# Changelog

## v0.9.0

**Added on Windows**
- Rent a room at Snoozing Manatee for $150.
- Find each rentable room on the map by its own door icon.
- Grab food and drinks from working fridges in rented rooms.
- See the bed, wardrobe and available fridge on the minimap inside your room.

## v0.8.2

**Fixed**
- Fixed the mod not starting on larp-more-better 0.9.

**To update:** Close the game and replace `Motels.dll`. Keep `Motels.ini`, which holds your settings.

## v0.8.1

**Fixed**
- When Jason and Lucia are both in the room, both of them now wake up rested. Before, only the one you were playing did.
- Picking a wake-up time in the current hour made you sleep for almost a whole day.
- A night’s sleep could fail to count if the clock had been set back since the last one.

**To update:** Close the game and replace `Motels.dll`. Keep `Motels.ini`, which holds your settings.

**Tested on:** Vodka 0.9.0 and larp-more-better 0.8.1.

## v0.8.0

**New**
- You can use your phone in bed. Lie down and choose **Phone**.
- Sleeping now has the game’s own sounds, like at a safehouse.
- You wake up with the game’s stamina buff, like at a safehouse.
- Strangers stay out of your room while you’re renting it.
- The Easy Inn room now has a clean bed and no litter. Set `Tidy=0` in `Motels.ini` if you want it dirty.

**Fixed**
- The mod sometimes didn’t start when other mods were installed, so there were no motel icons or prompts.
- The wardrobe and the rested effect could stop working if another mod changed the same part of the game while you were playing.
- Switching between Jason and Lucia while one of them is in bed no longer leaves the bed prompts stuck on screen.
- With `Together=1`, the bed animation could get stuck when you played Lucia and Jason was in the room. Lucia now sleeps alone. When you play Jason, Lucia still gets into bed too.

**Changed**
- The wardrobe at the Easy Inn is now in the archway by the bathroom.
- The mod does less work while you’re away from the motels.

**To update:** Close the game and replace `Motels.dll`. Keep `Motels.ini`, which holds your settings.

**Tested on:** Vodka 0.9.0, larp-more-better 0.8.1 and LarpCity v1.4-rc.2.

## v0.7.3

- Fixed a conflict with ViceHook and with Kerosene’s Wardrobe Anywhere. Motels now only hooks the game’s script function while you’re in a motel room, and puts the original code back when you leave.
- Fixed the motel wardrobe prompt not showing up if you’d used Wardrobe Anywhere first.

**Known issue:** Wardrobe Anywhere won’t open while you’re inside a motel room.

**Tested on:** Vodka 0.9.0, on its own and with ViceHook 0.29.2 and Kerosene 0.14.5-alpha.

## v0.7.2

First release. Makes 13 motel rooms at four motels rentable, with a working bed and wardrobe in each. Also restores the boarded-up Starlet Motel and unlocks the 3 Sweetbay Inn rooms from the Halifax mission.

**Rooms you can rent:**
- **Starlet Motel, $95:** rooms 03, 05, 06, 07, 09, 11, 13 and 14
- **Sweetbay Inn, $350:** rooms 105, 111 and 115
- **Big Day Motel, $140:** room 105
- **Easy Inn, $60:** one room

**Known issues:**
- The Sweetbay Inn rooms are dark at night.
- Showers don’t work.
- TVs don’t work.
- You may see some clipping.

**Tested on:** Vodka 0.9.0, larp-more-better 0.8.1 and LarpCity v1.4-rc.2. Other launchers haven’t been tested.
