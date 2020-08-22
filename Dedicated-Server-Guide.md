[WIP]

The state file should be written in <dcs_liberation_directory>/state.json.

If you are running the mission on a server, so not on the same PC as DCS Liberation, make sure to recreate the same directory structure on the server, so there is a fake DCS Liberation directory somewhere. (It is not very well supported yet)

To allow the DCS process on the server to write the state file, you also have to replace the file <DCS_installation_directory/Scripts/MissionScripting.lua> by the one here : <DCS Liberation Directory>/resources/scripts/MissionScripting.lua>

You can close the mission whenever you feel it is over. Then retrieve the state.json file from FTP and submit it in DCS Liberation on your PC;

