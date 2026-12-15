## Max Stack Increase

Palworld mod that increases the maximum stack size of items, with separate versions for different stack-size configurations.

**Steam Workshop:**
- [Max Stack Increase](https://steamcommunity.com/sharedfiles/filedetails/?id=3779750861)
- [Max Stack Increase Extended](https://steamcommunity.com/sharedfiles/filedetails/?id=3781594756)

## Required Tools

- [UAssetGUI](https://github.com/atenfyr/UAssetGUI/releases/latest)
- [FModel](https://github.com/4sval/FModel/releases/latest)
- [UnrealPak](https://github.com/xamarth/unrealpak)

## Repository Structure

```text
.
├── dist/
│   ├── MaxStackIncrease_P.pak
│   └── MaxStackIncreaseExtended_P.pak
│
├── mappings/
│   ├── Palworld-v1.0.5.usmap
│   └── ...
│
└── source/
    ├── MaxStackIncrease_P/
    │   └── Pal/Content/...
    │
    ├── MaxStackIncreaseExtended_P/
    │   └── Pal/Content/...
    │
    ├── Pal/
    │   └── Content/
    │       └── Pal/
    │           └── DataAsset/
    │               └── Item/
    │                   ├── DA_StaticItemDataAsset.uasset
    │                   └── DA_StaticItemDataAsset.uexp
    │
    └── DA_StaticItemDataAsset.json

```

- `source/MaxStackIncrease_P/` contains the modified assets for `MaxStackIncrease`
- `source/MaxStackIncreaseExtended_P/` contains the modified assets for `MaxStackIncreaseExtended`
- `source/Pal/` contains the original, unmodified game assets

## Generate Mappings.usmap

To generate a `Mappings.usmap` file for the current Palworld version:

1. Download [UE4SS Prepackaged](https://www.nexusmods.com/palworld/mods/1121).
2. Copy the `ue4ss` folder and `dwmapi.dll` into the game's `Pal/Binaries/Win64/` directory.
3. Open `ue4ss/UE4SS-settings.ini` and update the following settings:

```ini
[EngineVersionOverride]
MajorVersion = 5
MinorVersion = 1

[Debug]
ConsoleEnabled = 1
GuiConsoleEnabled = 1
GuiConsoleVisible = 1

GraphicsAPI = dx11
```

4. Launch Palworld.
5. Open the UE4SS interface and navigate to `Dumpers`.
6. Click `Generate .usmap file UnrealMappingsDumper by OutTheShade`.

The generated `Mappings.usmap` file will be saved inside the `ue4ss` directory.
