# Quickstart Guide
Welcome to the DoubleSidedDoors wiki! DSD adds more features to security doors, such as rotating them to face the opposite side. If you have not used MTFO or mods with custom datablocks before, I recommend first following the [wiki's newbie guide](https://gtfo-modding.gitbook.io/wiki/guides/the-complete-newbie-guide) to learn how to set up your datablocks and create a dev environment.

Before getting too deep into things, I suggest reading through the [datablocks page](https://gtfo-modding.gitbook.io/wiki/reference/datablocks) on the modding wiki as a refresher. If you ever have any simple questions, check the wiki first! And I also strongly recommend changing the language mode of VSCode to "JSON With Comments" so that it doesn't complain about comments, and utilizing "Format Document" (Alt+Shift+F, or via right click context menu) when copy-pasting to auto-format your file!

![lang mode](https://github.com/user-attachments/assets/97bf4f9b-0b09-4a3c-929d-d437052b49ac)\
<img width="879" height="619" alt="image" src="https://github.com/user-attachments/assets/6bbae05c-9d23-4eab-8903-6f88a72e0959" />
![format doc](https://github.com/user-attachments/assets/91cf8b9b-df25-420f-bc0e-9b460032a4d5)


## Custom Files
MTFO should create a folder called "Custom" in the same directory where you store your datablocks. If for some reason you do not see this folder, then create one named "Custom". Launch the game once with DSD installed. Afterwards, a subfolder in the Custom folder called "DoubleSidedDoors" will auto-generate along with the following template file:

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
LiveEdit and creating a new template file are enabled by default in the BepInEx config file.

## [Data](https://github.com/Amorously/DoubleSidedDoors/wiki/DSD-Data)