# High Level Overview

The Bodyslide Custom Grouper goes inside of the SliderSets and SliderGroups folders within the root BodySlide folder.
After generating a list of already grouped outfits from the SliderGroups folders, this is compared to list of every installed BodySlide Compatibile outfit in the SliderSets Folder.  These remaining outfits are then Semi-Intelligently sorted into groupings by name, manually renamed/split if desired, and written out to a "MasterListX.xml" file.

# Detailed Order of Operations
1. Check for ConfigBSCG.xml
   1. Create ConfigBSCG.xml if non-existant
1. Backup both SliderGroups and SliderSets folders in the subfolder BackupBSCG located in each one
   1. This is done in case a strange character not inside of the latin-1 encoding type interrupts parsing.
1. Compile List of Grouped Outfits from the SliderGroups Folder
1. Compile List of Installed Outfits from the SliderSet
1. Compare difference between the lists to get a list of Ungrouped Outfits
1. Sort Alphabetically
1. Check for Previous MasterListX.xml files
   1. If MasterListX.xml file(s) exist:
      1. Create Additional MasterList file ?(y/n)
         1. Yes: New Groups will be put on MasterListX+1.xml
         1. No:  Old MasterList Files will be deleted and a new single file will be started
1. Automatically Name based on name of SliderSet file? (y/n)
   1. Yes: Skip to
   1. No: Continue
1. 
   1. Item 3b
