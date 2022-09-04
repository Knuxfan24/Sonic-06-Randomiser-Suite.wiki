[[images/tab_miscellaneous.png]]

This tab controls parts of the Randomisation process that affect various small, random elements.

***

### Randomise Enemy Health

**This option is not recommended due to enemies becoming very tedious to defeat**

Randomises how much health every enemy behaviour has, between the Minimum and Maximum values below.

### Include Bosses

**This option is not recommended as I expect bosses with the potential to have an absurd amount of health is a very bad idea**

This option can only be selected when Randomise Enemy Health is enabled and adds bosses to the health randomisation as well.

### Randomise Surface Types

Randomises the collision surface tags to change the footstep sounds used throughout stages and hub worlds.

### Randomise Per Face

This option can only be selected when Randomise Surface Types is enabled and changes the way surface randomisation is handled. Normally all tags are bundled together and randomised based on their existing surface tag, but this option instead makes the tag be determined by polygon rather than by previous type, leading to the sound changing very frequently on less smooth surfaces.

### Use Random Patches

**This option is not recommended due to potential for patches clashing and due to potentially bizarre gameplay changes**

Forces the generated mod to enable random [Mod Manager Patches](https://github.com/Knuxfan24/Sonic-06-Mod-Manager-Patches), from the user's own list stored at the path specified in the `Patch Directory` option in the General tab. Patches can be excluded from the selection chance from the list in the sub box to the right and the liklihood of a patch being enabled can be controlled by the Weight value below the checkbox.

### Auto Unlock Episodes

Modifies Sonic's first mission lua to set the global flags to unlock Shadow and Silver's episodes from the start of the game. Useful when playing through from a new file so you don't need to play Sonic's story over and over.

### Randomise Prop PSI Behaviour

Changes how props react when grabbed by Silver's physcokenesis. From not being grabbable at all, being picked up as normal or being semi-controllable like the Kingdom Valley pendulums.

### Don't Disable Grabbing

This option can only be selected when Randomise Prop PSI Behaviour is enabled and simply prevents it from making a normally grabbable prop not be affected by Silver's power.

### Ignore Debris

This option can only be selected when Randomise Prop PSI Behaviour is enabled and prevents it from applying PSI edits to props that are used as debris.

### Randomise Prop Debris

Randomises the debris that spawn from a prop when it breaks.

### Generate Random Episode

Generates a random 45 stage long marathon that plays the stages and bosses from each story in a random order. By default, this option can use the Normal Mode and Hard Mode object placements, but can be made to also include the Very Hard Mode DLC as an option if the archives containing their files are provided in the `Random Episode DLC` tab and the option to include them is enabled.