# High Level Overview

The Bodyslide Custom Grouper goes inside of the SliderSets and SliderGroups folders within the root BodySlide folder.
After generating a list of already grouped outfits from the SliderGroups folders, this is compared to list of every installed BodySlide Compatibile outfit in the SliderSets Folder.  These remaining outfits are then Semi-Intelligently sorted into groupings by name, manually renamed/split if desired, and written out to a "MasterListX.xml" file.

# Detailed Order of Operations
1. Check for ConfigBSCG.xml
   1. Create ConfigBSCG.xml if non-existant
   1. Enable Debug Logging? **(y/n)**
      1. File: **logBSCG.txt** in the same directory as the executeable
         1. _Debug Logging keywords can be found on the Wiki and on the NexusMods Page_
1. Backup both SliderGroups and SliderSets folders in the subfolder BackupBSCG located in each one
   1. This is done in case a strange character not inside of the latin-1 encoding type interrupts parsing.
1. Compile List of Grouped Outfits from the SliderGroups Folder
1. Compile List of Installed Outfits from the SliderSet
1. Compare difference between the lists to get a list of Ungrouped Outfits
1. Run size comparison check between backup and original files.  If they differ, revert the original
   1. This happens when a character out of the current encoding is able to be read but not written in UTF-8.
   1. A 0 KB file will also result from a failed read of an OSP/XML file.
1. Sort Alphabetically
1. Check for Previous MasterListX.xml files
   1. If MasterListX.xml file(s) exist:
      1. Create Additional MasterList file ?**(y/n)**
         1. Yes: New Groups will be put on MasterListX+1.xml
         1. No:  Old MasterList Files will be deleted and a new single file will be started
1. Customize New Groups? **(y/n)**
   1. Yes: Groups are Semi-Intelligently sorted into SuperGroups (Composite Groups made from multiple Groups)
   1. No: Automatically Name based on name of SliderSet file (**SKIP TO STEP 11**)
1. Would you like to manually confirm each Custom Group?**(y/n)**
   1. Yes: Allows customization of Supergroups (Rename or split)
   1. No: Writes out SuperGroups as they are to the MasterList
      1.  _See Nexus Mod page for examples of why this may not be desireable_
1. Processed Group:Outfit list is written out to a MasterListX.xml file.
