###  Custom Loadouts for Liberation 3.0

All DCS loadout are selectable from the flight edit UI.

To create custom default loadouts, create a loadout for the aircraft in the DCS mission editor. Name the loadout `Liberation <mission type>`, where `<mission type>` is the exact name of the mission type shown in the UI. For example, "Liberation OCA/Aircraft".

   * Note: If you do not create a loadout for a specific mission type, that is fine. Liberation will simply revert to using the included defaults.

#####  [DEPRECATED] Custom Loadouts for _before_ Liberation 3.0

1. Go to the DCS mission editor, put the plane you want to modify the loadout for in the editor.
Create loadouts with the following names, for each possible tasks : "CAS", "CAP", "SEAD", "ANTISHIP", "STRIKE" (additional tasks since 2.3: "INTERCEPT", "RUNWAY_ATTACK", "BAI", "OCA"). You can read more about tasks [at this page](Mission-planning#task-types).
   * Note : Even if the plane cannot run the task, please create a default loadout for it anyway.

2. Once done, exit the DCS Mission Editor

3. Go the the folder : "<DCS Saved Game Directory>/MissionEditor/UnitPayloads/" and locate "Su-25T.lua" for instance, if you created loadouts for the Su-25T

4. Copy this file in the "<DCS Liberation Directory>/resources/customized_payloads/ folder "

5. Then restart DCS Liberation, it is necessary to re-generate the mission by clicking on Take Off to get the new default loadout in the generated mission