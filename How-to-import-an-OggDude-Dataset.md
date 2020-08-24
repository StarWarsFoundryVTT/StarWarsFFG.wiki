# How to import an OggDude dataset.

1. First thing you need is an OggDude dataset.  
    a. If you are using version 0.5, you will need to either find one or export your dataset from OggDude.  You can not export the default dataset within the character creator it seems it already has to be a custom dataset to export.  You also can not zip up the data folder and use that in version 0.5.  
   
    b. If you are using version 1.0 (currently the dev branch) or higher, you can import the zipped data folder, one key thing to make sure is you zip the entire folder not all the files in the folder, there has to be one folder at the root of the zip file.

2. If you are using version 0.5, you will need to upload the dataset zip file to the server.  It must reside in the `User Data` folder (to get the right folder, you should see the `worlds`, `systems`, and `modules`, just place the file in there).  For windows this is usually `C:\Users\<username>\AppData\Local\FoundryVTT\Data`

    For version 1.0 (the current dev branch) or higher, you can place the dataset in the same place or after launching the importer you can select a file from your local client using the file selector.


2. Once you have a dataset, you can now import by launching your world going to `Game Settings` and clicking `Configure Settings`.  This will launch the `Configure Game Settings` window.  Click the `System Settings` tab at the top.  Then click on the `OggDude Dataset Importer` to launch the importer.

3. If using version 0.5, pick you file from the drop down.  If no files are in the drop down, the dataset zip file is not in the correct place.  If using version 1.0+, you can select an uploaded file in the drop down as above or choose a local file using the file selector.

4. Click `Load File`, this will read the file an enable the different items that can be imported based on the files within the dataset zip file.

5. Select the items you want to import.  In version 0.5 the only options (Talents, Force Powers, Gear, Weapons, Armor and Specializations), in version 1.0+ the options are (Armor, Career, Force Powers, Gear, Item Qualities, Specializations, Species, Talents, Vehicles, and Weapons).  Then click the `Start Import` button.  The import should take some time, once completed you can see the imported compendiums.  


In version 0.5, if any of the compendiums are blank, this usually means there is a problem with the dataset you are using.  

If version 1.0+, if any of the compendiums are blank it also usually means there is an issue with your dataset, but if on the dev branch it could be a bug, bring it up in the Discord channel.