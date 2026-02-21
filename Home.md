# DSD Quickstart Guide
If you have not used MTFO or mods with custom datablocks before, I recommend first following the [wiki's newbie guide](https://gtfo-modding.gitbook.io/wiki/guides/the-complete-newbie-guide) to learn how to set up your datablocks and create a dev environment.

Before getting too deep into things, I suggest reading through the [datablocks page](https://gtfo-modding.gitbook.io/wiki/reference/datablocks) on the modding wiki as a refresher. If you ever have any simple questions, check the wiki first!

I also strongly recommend changing the language mode of VSCode to "JSON With Comments" so that it doesn't complain about comments, and utilizing "Format Document" (Alt+Shift+F, or via right click context menu) when copy-pasting to auto-format your file!

![lang mode](https://github.com/user-attachments/assets/97bf4f9b-0b09-4a3c-929d-d437052b49ac)\
<img width="879" height="619" alt="image" src="https://github.com/user-attachments/assets/6bbae05c-9d23-4eab-8903-6f88a72e0959" />
![format doc](https://github.com/user-attachments/assets/91cf8b9b-df25-420f-bc0e-9b460032a4d5)


## Custom Files
MTFO should create a folder called "Custom" in the same directory where you store your datablocks. If for some reason you do not see this folder, then create one named "Custom". Launch the game once with DSD installed. Afterwards, a subfolder in the Custom folder called "DoubleSidedDoors" will auto-generate along with the following template file:


<details>
  <summary><b>(Expand)</b></summary>

```jsonc
{
  "MainLevelLayout": 0,
  "Doors": [
    {
      "DimensionIndex": "Reality",
      "Layer": "MainLayer",
      "LocalIndex": "Zone_0",
      "Type": "Flipped", // Accepted enums: Flipped, DoubleHandleOnly, OverrideOnly, DoubleSided, FlippedDoubleSided
      "BindToPlayer": [[]],
      "FrontHandleText": "",
      "FrontHandleTextActiveOverrides": [],
      "RearHandleText": "<color=red>BI-DIRECTIONAL ACCESS DISABLED</color>",
      "TriggerOverride": {
        "DimensionIndex": "Reality",
        "Layer": "MainLayer",
        "LocalIndex": "Zone_0",
        "OpenOnTarget": false,
        "LinkTriggerTo": "None"
      },
      "GraphicStateOverride": "None"
    }
  ]
}
```

</details>
<br>
LiveEdit and creating a new template file are enabled by default in the BepInEx config file.

## Fields
Security doors share the same global index as the zone that they lead into. (The global index is the DimensionIndex, Layer, and LocalIndex as a tuple or "coordinate".) DSD only supports regular security doors. It does not support weakdoors, apex doors, normal.round bulkhead doors, main/flat bulkhead doors, or other types of modded doors; and there are currently no plans to.

**MainLevelLayout**
PersistentID for the LevelLayout of the main layer. One file per level.
- Type: uint

**Doors**
Array of customizations for doors. Each door should have its own sinbgle block in the array.
- Type: DSDCustomization[]

**DimensionIndex**
Part of the global index... the dimension of the security door. 
- Type: eDimensionIndex (enum)
- Default: 0

**Layer** 
Part of the global index... the layer of the security door.
- Type: LG_LayerType (enum)
- Default: 0

**LocalIndex** 
Part of the global index... the zone of the security door.
- Type: eLocalZoneIndex (enum)
- Default: 0

### Mode
**Type**
How DSD modifies or rotates the door. For flipped doors, a (currently inoperable) rear door handle will be created on the other side.
- Type: DSDType  (enum)
- Default: "Flipped"
- Accepted Values:
  - Flipped: Rotates the door to face the other side. 
  - DoubleHandleOnly: Does not rotate the door, but still adds a rear door handle.
  - OverrideOnly: Does not rotate the door, but still allows other DSD features.
  - DoubleSided: Not yet implemented.
  - FlippedDoubleSided: Not yet implemented.

### Level Fail
**BindToPlayer**
If the door has not opened, then instantly fail the level if players in the selected slots go down. Bots are included. This is intended for layouts where players are split up across the map. For example, if two players on one side of the map go down, then we should fail the level because no one would be able to revive them and we'd be softlocked.\
This field is a list of lists of ints. The level fail condition is evaluated as:
1. The door has not been opened.
2. *All* players in *any* nested list are downed.

So if you wanted the level to fail when players 0 and 1 are down: `[ [0, 1] ]`.
- Type: `HashSet<HashSet<int>>`
- Default: (empty/none)

### Text Overrides
**FrontHandleText** 
Override the interaction text for the front door handle. If there are no FrontHandleTextActiveOverrides, then this will apply for *all* possible door states. This field accepts both strings, a TextDB id, and [PartialData](https://thunderstore.io/c/gtfo/p/Flowaria/MTFO_Extension_PartialData/) string GUIDs. Note that Hirnu's (deprecated) fork of PartialData is not supported.
- Type: LocaleText
- Default: ""

**FrontHandleTextActiveOverrides**
A list of which door states FrontHandleText can override text on. Not all of these states are applicable for security doors.
- Type: eDoorStatus[]
- Default: (empty/none)
- Accepted Values:
  - None
  - Closed
  - Closed_BrokenCantOpen
  - Closed_LockedWithKeyItem
  - Closed_LockedWithChainedPuzzle_Alarm
  - Closed_LockedWithChainedPuzzle 
  - Closed_LockedWithPowerGenerator
  - Closed_LockedWithNoKey
  - ChainedPuzzleActivated 
  - Open
  - Destroyed
  - GluedMax
  - TryOpenStuckInGlue
  - TryOpenStuckBroken
  - Closed_LockedWithBulkheadDC
  - Opening

**RearHandleText**
Text for the (currently inoperable) rear door handle.
- Type: LocaleText
- Default: "<color=red>BI-DIRECTIONAL ACCESS DISABLED</color>"

### Trigger Override
Link the activation of chained puzzles or opening doors between two security doors.\
Note: *do not* cyclically link doors, and do not link more than one door to one another! This may CTD (crash to desktop). I'm too lazy to fix this but there are other valid alternatives to this in AWO and ARA. 

**DimensionIndex/Layer/LocalIndex**
Global index of the linked door.

**OpenOnTarget**
Open the open the target door when the linked door is opened.
- Type: bool
- Default: false

**LinkTriggerTo**
Determines which door is the "linked" door. By default it's "None" (disabled). For the other types, triggering one door will trigger the other door.\
"Source" and "Target" are intended for when [ECPC](https://thunderstore.io/c/gtfo/p/Inas07/ExtraChainedPuzzleCustomization/) concurrent scans are used. Either door may be used to trigger the linked door, but only the linked door's chained puzzle will be what is actually activated. The opposite door will become uninteractible until the chained puzzles is completed. This requires both doors to have chained puzzles even though one of them is not technically used. DSD will try to add a basic chained puzzle if the opposite door does not have one.\
"Both" is intended for when both doors have their own chained puzzles (see Quixotic C4 for an example). The doors are individually interactible once their corresponding chained puzzle is completed, similar to vanilla.
- Type: LinkedTriggerType (enum)
- Default: "None"
- Accepted Values:
  - None: Default. Indicates that there is no TriggerOverride or linked door. Does nothing.
  - Source: The linked door is this door. Usea this door's chained puzzle.
  - Target: The linked door is the target door. Uses the linked door's chained puzzle.
  - Both: Use both door's chained puzzle.

### Graphic Override
**GraphicStateOverride**
Override the (front) door handle's display graphic. Not all of these states are applicable for security doors.
- Type: eDoorStatus[]
- Default: (empty/none)
- Accepted Values:
  - None
  - Closed
  - Closed_BrokenCantOpen
  - Closed_LockedWithKeyItem
  - Closed_LockedWithChainedPuzzle_Alarm
  - Closed_LockedWithChainedPuzzle 
  - Closed_LockedWithPowerGenerator
  - Closed_LockedWithNoKey
  - ChainedPuzzleActivated 
  - Open
  - Destroyed
  - GluedMax
  - TryOpenStuckInGlue
  - TryOpenStuckBroken
  - Closed_LockedWithBulkheadDC
  - Opening

</details>
