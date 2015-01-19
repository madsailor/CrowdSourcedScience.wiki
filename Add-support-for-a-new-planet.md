#Adding support for a new planet  
This is actually simpler than adding an experiment to CSS in terms of workload.  Before you begin be sure to have a text editor with a good search and replace function handy, as this will make the process MUCH easier. Once your editor is ready you may add your planet to CSS using these steps:  

* Duplicate (copy and paste) one of the existing planet folders and rename it to the planet you wish to add.  
**NOTE**: When choosing the existing planet to copy from choose the one most like the planet you wish to add. For example, whether or not your planet has an atmosphere, or is a gas giant without biomes, will change the experiments and situations that are available.  

* Remove all but the default folder and one of the biome folders (plus one of the ocean biomes if your planet has an ocean).  

* Edit the files in the default folder to contain the following between the curly braces after %RESULTS, replacing 'Yourplanet' with your planets name:
```
//YourplanetSrfLanded = Your science report text here. 
//YourplanetFlying = Your science report text here.
//YourplanetInSpace = Your science report text here.
```
**NOTE**: If your planet has an ocean biome also add '//YourplanetSplashed = Your science report text here.' here.  

* Edit the files in the biome folder you saved (and the ocean biome folder if applicable) to reflect the name of your planet *ex:EelooSrfLanded -> YourplanetSrfLanded*.  

* Duplicate this biome-specific folder until there are as many folders as the planet has biomes (in addition to the default folder).  

* Rename the folders to match the biomes of your planet, and edit the files inside to reflect the names of your biomes *ex:YourplanetSrfLandedHighlands -> YourplanetSrfLandedYourbiome*.  

* Note your planet name and the mod it is attached to in modlist.txt so that we can track which mods CSS supports.  

* Commit your edits, push them to your fork on Github, and send a pull request [here](https://github.com/DuoDex/CrowdSourcedScience/pulls)  

**Thanks for contributing!**  
After all, Crowd Sourced Science wouldn't exist without the crowd.