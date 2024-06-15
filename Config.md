## Server Config
Location: ```/config/cobblenav/cobblenav-config.json```

Parameters:
- ```useCounterIntegration```: Determines whether to use the Cobblemon Counter mod integration, if it is installed. (default: _false_)
- ```useCobblemonTrainersIntegration```: Determines whether to use the CobblemonTrainers mod integration, if it is installed. (default: _false_)
- ```badges```: Determines everything about badges.
  - ```badges```: Determines the list of available badges. Inside square brackets ([ ]), badges should be written in the following format:
    ```
    {
      "type": [elemental type name]
      "permissionToGrant": [permission string]
    }
    ```
    - ```type```: Determines which type the badge corresponds to (e.g. _"fire"_).
    - ```permissionToGrant```: Determines what LuckPerms permission a player must have in order to give a badge to someone. The field may be skipped or left with empty quotes (""). In this case, a level 2 permission will be required to give the badge.
- ```checkSpawnWidth```: Determines the size of the spawn check area in blocks. If set to _-1_, a default value equal to the size of the spawn area set in the Cobblemon config will be used. (default: _-1_)
- ```checkSpawnHeight```: Determines the size of the spawn check area in blocks. If set to _-1_, a default value equal to the size of the spawn area set in the Cobblemon config will be used. (default: _-1_)
- ```findingAreaWidth```: Determines the size of the area within which the finder and Pokefinder will search for pokemon around the player. (default: _100_)
- ```findingAreaHeight```: Determines the size of the area within which the finder and Pokefinder will search for pokemon around the player. (default: _100_)
- ```pokemonFeatureWeights```: Determines how many points a found pokemon will receive for each of its features. It's needed to select the best pokemon in the area.
  - ```perfectIvs```: Determines how many points a found pokemon will be given for each value of the number of perfect ivs (ivs=31). (Default: _the number of points equals the number of perfect ivs_)
  - ```hiddenAbility```: Determines how many points a found pokemon will be given for having a hidden ability. (Default: _1_)
  - ```eggMove```: Determines how many points a found pokemon will be given for having an egg move. (Default: _1_)
  - ```highestLevel```: Determines how many points a found pokemon will be given for having the highest level in the area. (Default: _0_)
  - ```shiny```: Determines how many points a found pokemon will be given for being shiny. (Default: _1_)
- ```ignoredLabels```: Determines which labels are ignored when checking spawns. Primarily needed for compatibility with Gravelmon. (Default: _["not_modeled"]_)
- ```hiddenPokemon```: Determines which pokemon will be hidden when checking spawns. You need to specify the showdown id of the form (e.g. _"zigzagoongalar"_). (Default: _[]_)
- ```titleCommandsPermissionLevel```: Determines the access level for title-related commands. (Default: _2_)
- ```counterIntegrationConfig```: **(not implemented at the moment, will be in 1.3.0)**

## Client Config
Location: ```/config/cobblenav/client-cobblenav-cnfig.json```

Parameters:
- ```screenScale```: Determines the size factor of pokenav screens. (Default: _1.0_)
- ```mainScreenWidget```: Determines which widget will be shown on the main screen of the pokenav. The following values can be set: _"PARTY"_, _"NONE"_. (Default: _"PARTY"_)
- ```percentageDisplayType```: Determines how the spawn chances will be displayed on the location screen. The following values can be set: _"PERCENT_ONLY"_, _"PERMILLE_ALLOWED"_, _"PERMILLE_ONLY"_. (Default: _"PERCENT_ONLY"_)
- ```bucketWisePercentageCalculation```: Determines whether the weight of the bucket will be taken into account when calculating a pokemon's chance to spawn. When set to true, it is recommended to also set the ```percentageDisplayType``` to _"PERMILLE_ALLOWED"_ or _"PERMILLE_ONLY"_. (Default: _false_)
- ```reverseSortingButtonCooldown```: Determines how many frames the reverse sort button will reload. (Default: _100_)
- ```scrollSize```: Determines the scroll size. (Default: _20_)
- ```notifyIfPokemonIsNotFound```: Determines whether or not Pokefinder will report that a pokemon is not found. (Default: _true_)
- ```trackArrowVerticalOffset```: Determines how many pixels away the track arrow will be from the bottom of the screen. (Default: _70_)
- ```partyWidgetAdjustments```: Determines the position of which pokemon and by how many pixels should be changed on the party display. You need to specify the showdown id of the form and the number of pixels after the colon (e.g. _"zigzagoongalar": -4_). (Default: _{}_)