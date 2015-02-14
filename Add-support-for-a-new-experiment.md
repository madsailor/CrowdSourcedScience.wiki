This is a bit more difficult and time consuming than simply adding a new science report. However, it is a great way to round-out the functionality of science instruments added by mods.

Before you start you will need to know the experiment ID (eID for short) of the instrument you'd like to add. This can usually be found by searching for ``experimentID =`` in the .cfg file included with the part that performs the experiment. There are a few steps that you will need to follow in order to sucessfully add your experiment:

* Create a new file called "eID".cfg using the eID of your experiment

* Insert the following block of text into that file and replace the "eID" with your eID, and "Insert a list..." with your situation/biome combinations:
```
@EXPERIMENT_DEFINITION[*]:HAS[#id["eID"]]
{
    %RESULTS
    {
        // Science Data is available in different situations for each
        // planetary body. Please use this framework as a guide to the
        // situational science that is available for this body. You may
        // copy-paste and remove '//' to add your entry. Please add your
        // entry just before '//LAST_ENTRY' or with similar entries.
        // "Insert a list of valid planet/biome/situation combinations here"
        //LAST_ENTRY
    }
}
```
**NOTE**: The situations available for your experiment can be determined by matching the situation and biome masks found under ```situationMask = ##``` and ```biomeMask = ##``` in the cfg with the table [here](http://forum.kerbalspaceprogram.com/threads/53025-Science-and-mods!).  

* Add ```//There are additional situations listed in 'Location biomes.txt'``` to the boilerplate above in planets/kerbin/KSC.

* Place a copy of the file in every default and biome folder for each planet. If the experiment is insensitive to a biome in all situations you may simply add it to the default folder.  
**NOTE**: If the experiment is planet specific at most (e.g. SCANSat) you may skip this step.

* Place a copy of the following in the 000_default folder, replacing 'Newmod', 'Author', 'threadID', '##' and 'eID with appropriate values:
```
// This file adds support for the 'Newmod' mod by 'Author'.
// http://forum.kerbalspaceprogram.com/threads/'threadID'
//
// There are '##' experiments available. Additional files supporting this mod are
// located throughout as 'eID'.cfg.

@EXPERIMENT_DEFINITION[*]:HAS[#id["eID"]]
{
    %RESULTS
    {
        //default = Your science report text here.
        //LAST_ENTRY
    }
}
```  
* Note the eID and the mod it is attached to in modlist.txt so that we can track which mods CSS supports.

* Commit your edits, push them to your fork on Github, and send a pull request [here](https://github.com/DuoDex/CrowdSourcedScience/pulls)

**Thanks for contributing!**  
After all, Crowd Sourced Science wouldn't exist without the crowd.