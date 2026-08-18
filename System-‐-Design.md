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

For AZMP, AZOMP, and Groundfish missions there should be at a minimum:
* Events Datatype, which consists of Elog, ANDES or custom event files. These event files describe what events took place during the mission.
* CTD Datatype, files that will be processed by the ODIS datashop to produce a CTD_CAL datatype (calibrated CTD data).
* Sample Datatypes:
    * CPHL datatype, Chlorophyll and Pheaophytin
    * PSAL datatype, Practical Salinity measured with a Salinometer
    * WINK datatype, Winkler Oxygen sample data
    * ZPLANK datatype, Zooplakton captured in a ringnet
    * ZPLANKMULT datatype, Multinet zooplankton

## Add Datasets
## Upload Files
