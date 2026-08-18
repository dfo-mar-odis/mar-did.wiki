# Users and Groups

System users are added to the django.contrib.models.User model and assigned to various django.contrib.models.Group models to acquire privileges. Groups are hardcoded into the application as they have specific purposes in the application.

## Groups
* MarDID Maintainer - Person responsible for maintaining the application
* Data Manager - User, normally a client, that provides data to the ODIS Datashop through the Mar-DID system
* Data Loader - User that uploads data to Biochem
* Data Processor - User designated for processing CTD data uploaded by users

# Create Missions

## Mission Details

The system entry point is where a mission is created. The form can be accessed by MarDid Maintainers and Data Managers. The user is expected to supply the Mission name assigned, Platform, Program and add at least one organization responsible for the data.

## Mission Legs

After saving the new mission the user should supply at least one leg. This could be the a single leg that covers the entire mission or individual legs to supply more refined details for where each part of a mission took place or if different Chief Scientists were present for different parts of a mission.

## Mission Datasets

Datasets describe the kind of data that was collected on the mission. The user can select from multiple predefined Dataset Types to indicate that type will be present in the final dataset to be provided.

For AZMP, AZOMP, and Groundfish missions there should be:
* Events Datatype, which consists of Elog, ANDES or custom event files. These event files describe what events took place during the mission.
* CTD Datatype, files that will be processed by the ODIS datashop to produce a CTD_CAL datatype (calibrated CTD data).
* BTL Dataset, uncalibrated processed CTD data that usually comes with a .btl and a .ros file.
* Sample Datatypes:
    * CPHL datatype, Chlorophyll and Pheaophytin
    * PSAL datatype, Practical Salinity measured with a Salinometer
    * WINK datatype, Winkler Oxygen sample data
    * ZPLANK datatype, Zooplakton captured in a ringnet
    * ZPLANKMULT datatype, Multinet zooplankton

## Add Datasets

Once a Datatype has been added to a mission, users can access the Dataset Status page. This page, for those with permissions, contains functions to upload files to individual Datasets. Note, multiple files can be uploaded here, but there is a limit of 50 files at a time and uploading many large files through the web browser might cause significant issues. There is a "Bulk Upload" method available on the Mission Details page for an initial intake of many files to upload and it can handle multiple datasets at ones.

The upload function on the Dataset page works great for uploading single files like an excel file for Oxygen, Salinity, or Chlorophyll. It's even great when uploading several small files if Salinity or chlorophyll samples were processed in runs. Where it falls short is when uploading datasets like BTL files that can contain hundreds of *.btl and *.ros files or CTD datasets that contain hundreds of *.hex, *.bl, *.hdr and *.xmlcon files.

Files uploaded to the Mar-DID application are placed in the applications 'output' directory on a network drive. Each dataset must be configured with a Dataset Location accessed by users in the Mar-DID Maintainer group. The form can be accessed using the `Lookup Tables -> Configuration - Dataset Locations` option. Each dataset must be selected and have an output directory associated with it if the dataset is to be only uploaded through the Dataset page. To add bulk uploading an Input Directory should also be added.

Input and Output directories can be nested directories. Samples, for example, often get placed in sub-directories under the same 'BIOCHEM' directory in the mission folder. So, PSAL might be mapped to `biochem/salinity` and NUTS might be mapped to 'biochem/nuts`. Whenever PSAL or NUTS are uploaded to a mission a 'biochem' folder will be created under the mission folder and salinity and nuts would be created under that respectively.

## Upload Files
