### Details
Config is reloadable (up to 5 seconds delay to recognize changes).

Materials are case insensitive; order is irrelivant.

Lists are comma-separated. Any incorrect material name will be shown in the log when the config (re)loads.

Removing all items from a list will disable that tool type; default values listed below

### List of materials that AutoSwitch can recognize 

See the [Minecraft Wiki](https://minecraft.gamepedia.com/Materials) for what material a particular block is.

Note: Not all names are the same between them.

* organic
* anvil
* bamboo
* bamboo_sapling
* cactus
* cake
* carpet
* clay
* cobweb
* earth
* egg
* glass
* ice
* leaves
* metal
* packed_ice
* part
* piston
* plant
* pumpkin
* redstone_lamp
* replaceable_plant
* sand
* seagrass
* shulker_box
* snow
* snow_block
* sponge
* stone
* tnt
* underwater_plant
* unused_plant
* wood
* wool
* water
* fire
* lava
* barrier
* bubble_column
* air
* portal
* structure_void

### List of Entity Groups AutoSwitch can Recognize [EntityGroup config disabled]

These go in the same lists as the materials do, and the same rules apply.

See [Minecraft Wiki](https://minecraft.gamepedia.com/Mob#Weaknesses_and_immunities) for details.

Note: groups are not the same and names may be different

* Illager
* Default
* Aquatic
* Arthropod
* undead

### Default Material Configuration
    @Separator(",")
    @DefaultValue("wood, plant, replaceable_plant, pumpkin")
    MaterialHandler[] axeTargetMaterials();

    @Separator(",")
    @DefaultValue("wood, plant, replaceable_plant, pumpkin")
    MaterialHandler[] axeFortuneTargetMaterials();

    @Separator(",")
    @DefaultValue("egg, glass, ice, packed_ice, wood, pumpkin")
    MaterialHandler[] axeSilkTargetMaterials();

    @Separator(",")
    @DefaultValue("ice, packed_ice, metal, anvil, shulker_box, stone, redstone_lamp")
    MaterialHandler[] pickTargetMaterials();

    @Separator(",")
    @DefaultValue("stone, glass, metal")
    MaterialHandler[] pickFortuneTargetMaterials();

    @Separator(",")
    @DefaultValue("egg, glass, ice, packed_ice, stone")
    MaterialHandler[] pickSilkTargetMaterials();

    @Separator(",")
    @DefaultValue("plant, unused_plant, underwater_plant, replaceable_plant, leaves, cobweb, wool")
    MaterialHandler[] shearTargetMaterials();

    @Separator(",")
    @DefaultValue("bamboo, bamboo_sapling, pumpkin, cobweb, leaves")
    MaterialHandler[] swordTargetMaterials();

    @Separator(",")
    @DefaultValue("earth, organic, snow, snow_block, clay, sand")
    MaterialHandler[] shovelTargetMaterials();

    @Separator(",")
    @DefaultValue("egg, glass, ice, packed_ice, earth,organic, sand, snow, snow_block")
    MaterialHandler[] shovelSilkTargetMaterials();