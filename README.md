# Full Enemy HP for Clair Obscur: Expedition 33

Version **1.0.0** · Tested on **Steam build 23765773** under Linux/Proton. Other builds and Windows runtime have not been tested.

Ever wanted the easier experience of Story or Expeditioner but wished fights lasted long enough for you to use skills agressively and not skip phases? Well now you can. This mod is perfect for beginners and veterans alike. 

This mod gives Story and Expeditioner the Expert base HP values for the same enemy archetype and encounter level. It changes 4,692 values in 16 tables. It does not replace Expert tables, change attack or defense, or adjust dodge/parry timing. It does not override challenge modifiers or scripted HP adjustments.

The inspiration from this mod comes from my experience playing through this game for the first time on Expeditioner and being very disappointed in how easy it was to skip entire phases on major story bosses (particularly the two Axons). I wanted to create the ability for players to be able to experience a sufficiently long encounter without also having to crank up damage taken and reduce parry/dodge windows.

## Install

1. Close the game. In Steam, open **Properties → Installed Files → Browse** for Expedition 33.
2. Extract the archive. Copy its `~mods` directory into `Sandfall/Content/Paks/`, merging directories if needed. Keep the three `Expedition33_ExpertEnemyHP_P` files (`.pak`, `.ucas`, `.utoc`) together in `Sandfall/Content/Paks/~mods/`.
3. Launch normally. No SDK, UE4SS, HP overlay, or custom Proton DLL override is required.

To uninstall, close the game and remove only those three files. Do not delete other mods in the folder. Mods that replace the same enemy archetype tables can conflict. Recheck after game updates.

## Verification

The packed tables were extracted and checked against stock and Expert data: every intended HP value matched Expert and every other table field matched stock. In Endless Tower Stage 11, Trial 1, all three enemies matched stock Expert HP on patched Story and Expeditioner, and patched Expert was unchanged. A separate Duollistes control matched across all three difficulties. This is a runtime spot-check, not a claim that every scripted encounter was individually tested. When I have time, I'll do further testing. In the meantime, if you encounter any problems with this mod, feel free to reach out.

## Credits

Built on Linux with [retoc](https://github.com/trumank/retoc) and [UAssetAPI](https://github.com/atenfyr/UAssetAPI), with [Dmgvol's Unreal modding guide](https://github.com/Dmgvol/UE_Modding) and a mapping from the [Unreal Mappings Archive](https://github.com/TheNaeem/Unreal-Mappings-Archive). Runtime testing used [Enemy HP](https://github.com/mattmab/ClairObscureSDKMods/tree/main/EnemyHealth) and [ClairObscurSDK](https://github.com/mattmab/ClairObscurSDK); those tools are not included or required.

## Changelog

**1.0.0** — Initial release: Expert base enemy HP on Story and Expeditioner.
