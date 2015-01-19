#Adding support for a new experiment  
This is a bit more difficult and time consuming than simply adding a new science report.  However, it is a great way to round-out the functionality of science instruments added by mods.  

Before you start you will need to know the experiment ID (eID for short) of the instrument you'd like to add. This can usually be found by searching for 'experimentID =' in the .cfg file included with the part that performs the experiment. There are a few steps that you will need to follow in order to sucessfully add your experiment:

* Create a new file called "eID".cfg using the eID of your experiment  

* Insert the following block of text into that file and replace the "eID" with your eID, and "Insert a list..." with your combinations:  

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
		// "Insert a list of valid combinations of planet/biome/situation for this experiment here"
		//LAST_ENTRY
	}
}
```  
* Place a copy of the file in every default and biome folder for each planet. If the experiment is insenstitive to a biome in all situations you may simply add it to the default folder.  
**NOTE**: If the experiment is planet specific at most (e.g. SCANSat) you may skip this step.  

* Place a copy in the 000_default folder and replace the contents with
```
@EXPERIMENT_DEFINITION[*]:HAS[#id["eID"]]
{
	!RESULTS {}
	RESULTS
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