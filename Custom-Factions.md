# Principle

Frustrated that your home country is not a possible choice in DCS Liberation, or annoyed that an aircraft is missing in your favorite faction?
Good news, you can now mod factions in liberation!

And these custom factions can be created easily with a text editor as a json file.

You can find the default factions included in Liberation in the **\resources\factions\\** folder within the Liberation install directory. If you have created your own custom faction files and wish to place them in a more permanent location, you have the option of placing them instead in the DCS folder itself, by creating a folder call "Factions" (Liberation will read faction files from either location). This would be the same location that is listed as your "DCS Saved Game Directory" under File > Preferences in Liberation. As an example, if you are running Openbeta, it would likely be **C:\users\\\<your username\>\\Saved Games\DCS.openbeta\Liberation\Factions\\**. 


![](https://imgur.com/hiqrYEh.png)

Then restart DCS Liberation to have the faction loaded.

If there is no error, your custom faction will appear in the New Game Wizard. Please note that factions saved in your DCS saved games folder will appear at the bottom of the list and not in alphabetical order.

If there is an error with the file it will not appear, please check the content of the console output, it might contain hints about the error. First, please verify the json syntax is valid.

# File format

This json file should contain a json object, with the following parameters :

* **country** : The country to be used in DCS. Careful, if it is not a valid country name in DCS, the mission generation will not work.
* **name** : Name of the faction in DCS Liberation UI
* **aircrafts** : List of Aircrafts available to this faction
* **awacs** : List of AWACS planes available to this faction
* **tankers** : List of Tankers planes available to this faction
* **frontline_units** : List of units that will fight on the frontline
* **artillery_units** : List of artillery that will fight on the frontline
* **infantry_units** : List of infantry units that will fight on the frontline
* **logistics_units** : List of units used for logistics (unused for now)
* **air_defenses** : List of generators used for air defense groups (See the list of possible air defenses generators in annex)
* **ewrs** : List of ewr generators to be used for the IADS (See the list of possible ewr generators in annex)
* **missiles** : List of missiles generators used for missiles groups
* **requirements** : List of required mods for this faction to work
* **aircraft_carrier** :  List of aircraft carriers available
* **helicopter_carrier** : List of helicopter carriers available 
* **carrier_names** : List of possible name for carriers (will be picked randomly if there is more than one)
* **helicopter_carrier_names** : List of possible name for helicopter carriers (will be picked randomly if there is more than one)
* **navy_generators** : List of generators used for navy groups (See the Sam Generator possible choice at the end of this guide)
* **destroyers** : List of destroyers available (Will be picked randomly and used as escort for carriers)
* **cruisers** : List of cruisers available (unused for now)
* **navy_group_count** : Number of navy group to generate per control point
* **missiles_group_count** : Number of missiles group to generate per control point
* **has_jtac** : Whether this faction has access to jtac
* **jtac_unit** : Type of unit to use as JTAC.
* **doctrine** : Either "modern" for modern doctrine, "coldwar" for coldwar doctrine, or "ww2" for WW2 doctrine. Doctrine controls the altitude of flights and other flight planner AI parameters.
* **building_set** : Either "default" for default set, "ww2ally" for WW2 ally buildings, "ww2germany" for WW2 german building or "ww2free" for a ww2 building set that does not require the WW2 asset pack.
* **liveries_overrides** : List of aircraft and liveries to set.  It is possible to have multiple liveries for aircraft, and Liberation will pick one out of the list randomly.  The livery must be available to the country set in order to appear.  If the livery doesn't show up in Mission Editor for that country, it won't show up in your Liberation mission either.
* **unrestricted_satnav** : Enable this option to allow unrestricted SATNAV in the mission. This will allow the use of GPS by non-US countries, e.g. non-US F/A-18s will be able to use GPS for alignment. This value is optional and may be either `true` or `false`. If not set this defaults to `false`.

**Note :**

*I highly recommend you look at the default files provided in DCS Liberation for examples.* 
All parameters have default values, so you do not have to set them all up necessarily.

When changing a livery, if an aircraft is a Core DCS aircraft or module such as the MiG-19P, the livery must be in the Modules Liveries section and not your Saved Games folder.

It is recommended, that your faction has access to all unit types, e.g. at least one tank, one IFV, one APC  and so on in order for the auto purchase option for the player and the AI to work.

## Aircraft and ground unit names

**New in DCS Liberation 4.0**

Ground and air units are now named by the name of the unit in Liberation rather than the name in DCS. This was done so DCS updates no longer break custom factions. Previously, if ED improved the name of a unit in DCS it would require an update to custom factions. Instead the faction files now use the Liberation names so we can prevent breakages from occurring.

The names used are taken from the `variants` section of the unit info files in the `resources/units` directory. For example, `units/aircraft/FA-18C_hornet.yaml` contains the following:

```
variants:
  CF-188 Hornet: {}
  EF-18A+ Hornet: {}
  F/A-18C Hornet (Lot 20): {}
```

In this example, there are three variants of the DCS F/A-18C Hornet unit. These "variants" are **name only**. The DCS unit type will be the F/A-18C module, but the name in the Liberation UI will be whichever variant is named in the faction file. This allows a Spain faction to pretend that an EF-18A+ is available in DCS.

Ground units use the same format, but are located in `resources/units/ground_units`.

Note that this currently does not apply to ships or any section that names a generator like navy groups, SAMs, EWRs, missiles, or coastal defenses. Ships will be migrated in a future release.

# Example file

Below is an example of a factions file :


```json
{
  "country": "USAF Aggressors",
  "name": "USAF Aggressors",
  "authors": "Khopa",
  "description": "<p>USAF aggresors.</p>",
  "locales": [
    "en_US"
  ],
  "aircrafts": [
    "A-10A Thunderbolt II",
    "A-10C Thunderbolt II (Suite 3)",
    "AH-64D Apache Longbow",
    "AV-8B Harrier II Night Attack",
    "B-1B Lancer",
    "B-52H Stratofortress",
    "F-117A Nighthawk",
    "F-14B Tomcat",
    "F-15C Eagle",
    "F-15E Strike Eagle",
    "F-16CM Fighting Falcon (Block 50)",
    "F/A-18C Hornet (Lot 20)",
    "Ka-50 Hokum",
    "SH-60B Seahawk",
    "Su-27 Flanker-B",
    "UH-1H Iroquois"
  ],
  "awacs": [
    "E-2C Hawkeye",
    "E-3A"
  ],
  "tankers": [
    "KC-130",
    "KC-135 Stratotanker",
    "KC-135 Stratotanker MPRS",
    "S-3B Tanker"
  ],
  "frontline_units": [
    "LAV-25",
    "Leopard 2A4",
    "M1043 HMMWV (M2 HMG)",
    "M1097 Heavy HMMWV Avenger",
    "M1134 Stryker ATGM (BGM-71 TOW)",
    "M1A2 Abrams",
    "M2A2 Bradley"
  ],
  "artillery_units": [
    "M109A6 Paladin",
    "M270 Multiple Launch Rocket System"
  ],
  "logistics_units": [
    "Truck M818 6x6"
  ],
  "infantry_units": [
    "Infantry M249",
    "Infantry M4"
  ],
  "air_defenses": [
    "AvengerGenerator",
    "HawkGenerator",
    "PatriotGenerator"
  ],
  "ewrs": [
    "PatriotEwrGenerator"
  ],
  "requirements": {},
  "navy_generators": [
    "OliverHazardPerryGroupGenerator"
  ],
  "has_jtac": true,
  "jtac_unit": "MQ-9 Reaper",
  "liveries_overrides": {
    "F/A-18C Hornet (Lot 20)": [
      "NAWDC black",
      "NSAWC brown splinter",
      "VFC-12"
    ],
    "F-15C Eagle": [
      "65th Aggressor SQN (WA) MiG",
      "65th Aggressor SQN (WA) MiG",
      "65th Aggressor SQN (WA) SUPER_Flanker"
    ],
    "F-16CM Fighting Falcon (Block 50)": [
      "64th_aggressor_squadron_ghost",
      "usaf 64th aggressor sqn - shark",
      "usaf 64th aggressor sqn-splinter"
    ],
    "F-14B Tomcat": [
      "vf-74 adversary"
    ]
  }
}
```

## Annex 1 - Possible SAM/SHORAD generators

* *HawkGenerator*
* *ZU23Generator*
* *ZU23UralGenerator*
* *ZU23UralInsurgentGenerator*
* *ZU23InsurgentGenerator*
* *ZSU23Generator*
* *VulcanGenerator*
* *LinebackerGenerator*
* *RapierGenerator*
* *AvengerGenerator*
* *GepardGenerator*
* *RolandGenerator*
* *PatriotGenerator*
* *ChaparralGenerator*
* *BoforsGenerator*
* *FlakGenerator*
* *SA2Generator*
* *SA3Generator*
* *SA5Generator*
* *SA6Generator*
* *SA8Generator*
* *SA9Generator*
* *SA10Generator*
* *SA11Generator*
* *SA13Generator*
* *SA15Generator*
* *SA19Generator*
* *HQ7Generator*
* *Flak18Generator*
* *ColdWarFlakGenerator*
* *EarlyColdWarFlakGenerator*
* *FreyaGenerator*
* *AllyWW2FlakGenerator*
* *ZSU57Generator*
* *KS19Generator* (Requires High Digit Sam Mode)
* *SA10BGenerator* (Requires High Digit Sam Mode)
* *SA12Generator* (Requires High Digit Sam Mode)
* *SA17Generator* (Requires High Digit Sam Mode)
* *SA20Generator* (Requires High Digit Sam Mode)
* *SA20BGenerator* (Requires High Digit Sam Mode)
* *SA23Generator* (Requires High Digit Sam Mode)
* *NasamBGenerator*
* *NasamCGenerator*

## Annex 2 - Possible Navy group generators

* *SchnellbootGroupGenerator*
* *WW2LSTGroupGenerator*
* *UBoatGroupGenerator*
* *OliverHazardPerryGroupGenerator*
* *ArleighBurkeGroupGenerator*
* *RussianNavyGroupGenerator*
* *ChineseNavyGroupGenerator*
* *GrishaGroupGenerator*
* *MolniyaGroupGenerator*
* *KiloSubGroupGenerator*
* *TangoSubGroupGenerator*
* *Type54GroupGenerator*
* *LaCombattanteIIGroupGenerator*

## Annex 3 - Possible EWR generators

* *BoxSpringGenerator*
* *TallRackGenerator*
* *DogEarGenerator*
* *RolandEwrGenerator*
* *FlatFaceGenerator*
* *PatriotEwrGenerator*
* *BigBirdGenerator*
* *SnowDriftGenerator*
* *StraightFlushGenerator*
* *HawkEwrGenerator*
* *TinShieldGenerator*

## Annex 4 - Possible Aircraft

* *A-4E Skyhawk*
* *A-10A Thunderbolt II*
* *A-10C Thunderbolt II (Suite 7)*
* *A-10C Thunderbolt II (Suite 3)*
* *A-20G Havoc*
* *Boston Mk.III*
* *A-50*
* *AH-1J SeaCobra*
* *AH-1W SuperCobra*
* *AH-64A Apache*
* *AH-64D Apache Longbow*
* *AJS-37 Viggen*
* *An-26B*
* *An-30M*
* *AV-8B Harrier II Night Attack*
* *B-1B Lancer*
* *B-17G Flying Fortress*
* *Fortress Mk.III*
* *B-52H Stratofortress*
* *Bf 109 K-4 Kurf\xFCrst*
* *C-17A*
* *C-101CC Aviojet*
* *C-130*
* *CH-47D*
* *CH-53E*
* *E-2C Hawkeye*
* *E-3A*
* *F-4E Phantom II*
* *F-4EJ Kai Phantom II*
* *F-4F Phantom II*
* *Phantom F.3*
* *F-5E Tiger II*
* *F-14A Tomcat (Block 135-GR Late)*
* *F-14B Tomcat*
* *F-15C Eagle*
* *F-15J Eagle*
* *F-15E Strike Eagle*
* *F-16A*
* *F-16CM Fighting Falcon (Block 50)*
* *F-2A*
* *F-22A Raptor
* *F-86F Sabre*
* *F-117A Nighthawk*
* *F/A-18C Hornet (Lot 20)*
* *EF-18A+ Hornet*
* *CF-188 Hornet*
* *Fw 190 A-8 Anton*
* *Fw 190 D-9 Dora*
* *C-130J-30 Super Hercules*
* *I-16 Ishak*
* *IL-76MD*
* *IL-78M*
* *J-11A Flanker-L*
* *JAS 39 Gripen A/G*
* *JAS 39 Gripen*
* *FC-1 Fierce Dragon*
* *JF-17 Thunder*
* *Ju 88 A-4*
* *Ka-50 Hokum*
* *KC-135 Stratotanker*
* *KC-130*
* *KC-135 Stratotanker MPRS*
* *KJ-2000*
* *L-39ZA Albatros*
* *Mirage 2000C*
* *Mi-8MTV2 Hip*
* *Mi-24P Hind-F*
* *Mi-24V Hind-EMi-24V Hind-E*
* *Mi-26*
* *Mi-28N Havoc*
* *MiG-15bis Fagot*
* *J-6A*
* *MiG-19P Farmer-B*
* *J-7B*
* *MiG-21bis Fishbed-N*
* *MiG-23ML Flogger-G*
* *MiG-23MLD Flogger-K*
* *MiG-25PD Foxbat-E*
* *MiG-25RBT Foxbat-B*
* *MiG-27K Flogger-J2*
* *MiG-29A Fulcrum-A*
* *MiG-29G Fulcrum-A*
* *MiG-29S Fulcrum-C*
* *MiG-31 Foxhound*
* *Mirage 2000-5*
* *MQ-9 Reaper*
* *OH-58D Kiowa Warrior*
* *P-47D-30 Thunderbolt (Late)*
* *Thunderbolt Mk.II (Mid)*
* *P-47D-30 Thunderbolt (Early)*
* *Thunderbolt Mk.II (Early)*
* *P-47D-40 Thunderbolt*
* *Thunderbolt Mk.II (Late)*
* *Mustang Mk.IV (Late)*
* *P-51D-30-NA Mustang*
* *Mustang Mk.IV (Early)*
* *P-51D-25-NA Mustang*
* *RQ-1A Predator*
* *S-3B Tanker*
* *S-3B Viking*
* *SA 342L Gazelle*
* *Gazelle AH.1*
* *SA 342M Gazelle*
* *SA342Minigun*
* *SA 342M Gazelle Mistral*
* *SH-60B Seahawk*
* *Spitfire LF Mk IX*
* *Spitfire LF Mk IX (Clipped Wings)*
* *Su-17M4 Fitter-K*
* *Su-22M4 Fitter-K
* *Su-24M Fencer-D*
* *Su-24MK Fencer-D*
* *Su-24MR*
* *Su-25 Frogfoot*
* *Su-25T Frogfoot*
* *Su-27 Flanker-B*
* *Su-30 Flanker-C*
* *Su-30MKK Flanker-G*
* *J-15 Flanker X-2*
* *Su-33 Flanker-D*
* *Su-34 Fullback*
* *Su-57 Felon*
* *Tornado GR4*
* *Tornado IDS*
* *Tu-22M3 Backfire-C*
* *Tu-95MS Bear-H*
* *Tu-142 Bear-F*
* *Tu-160 Blackjack*
* *UH-1D Iroquois*
* *UH-1H Iroquois*
* *UH-60A*
* *WingLoong-I*
* *Yak-40*
