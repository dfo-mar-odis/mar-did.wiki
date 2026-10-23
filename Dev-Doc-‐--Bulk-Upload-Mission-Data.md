# Bulk Uploading Mission to Mar-DID

## Overview

The bulk upload tool is designed to facilitate the bulk upload of numerous files collected by OESD or CESD teams during at sea missions to the Mar-did Django application. This application addresses the limitations of web browser uploads when dealing with hundreds of files, but can also be used to add new datasets to the file tracking system.

## Bulk Upload Workflow

The application will follow a modular architecture with these key components:

1. **Directory Scanning** - Manages scanning directories placed in the appropriate "IN" directory based on the mission year
    1. Create a mission in Mar-DID and add a leg with the mission dates. This tells Mar-DID what year the mission took place in and where it should look to find the "mission folder"
    2. place the mission folder in the `IN\<decade>\<year>\` folder. The mission folder should have the same name as the mission created in Mar-DID
    3. In Mar-DID on the mission details page select the "Mission Files" tab.
    4. Click the "Scan In Directory" button to start the Mar-DID scanning feature.
        * Mar-DID will scan the mission folder and identify directories containing files. Mar-DID does not identify empty directories.
        * Mar-DID uses two configuration files placed in the application's "config" directory.
            * `intake_exclusions.cfg` uses regular expressions to exclude specific directories we do not want loaded to the SRC archive. (i.e Elog/Scripts)
            * `intake_data_mapping.cfg` uses regular expressions to map specific directories to common datatypes.
                * i.e `IN\<decade>\<year>\<mission_name>\BIOCHEM\CHL` should be mapped to the 'CHL' datatype, commonly used for Chlorophyll samples
    5. Once the intake folder has been scanned, the user is presented with "directory cards" that show the path to the mission directory along with a datatype dropdown and an "accept" button
        * At this point if Mar-DID could automatically assign a datatype it will appear in the dropdown. The user can change this or assign datatypes to other directory cards
        * Clicking the 'accept' button on the directory card will move files from the "IN" location to ODIS's "SRC" directory and add the datatype to the mission. The user can also click the "Accept All" button at the top of the list to move all the directories at once and assign all datatypes.
1. Now the user can view the "Datasets" tab where files should be identified and directories can be accessed for other users to download, archive and upload files as part of the [ODIS Calibration](ODIS-Calibration) and [BIOChem Loading](BIOchem-Loading) workflows
