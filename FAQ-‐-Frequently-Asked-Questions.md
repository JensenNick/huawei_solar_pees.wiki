## Does the *"Huawei Solar PEES package"* support other price sensors like Nordpool?

Yes it does. Since the release of version v2, you can add your specific price sensor in the "Input Card". The default price sensor is from Energi Data Service.

## How can I clean / purge previously installed sensors included in the *"Huawei Solar PEES package"*?

Since I have not found any official guideline on how to delete and purge unwanted sensors in Home Assistant, I will try to give you my best advice / approach. This is a bit of a tedious process and maybe you will have to repeat one or more steps.

#### Backup:
> :exclamation: **First of all, make a full backup of Home Assistant and download it to your computer!**

#### Delete:
Next step is to delete sensors etc. This means not only the `huawei_solar_pees.yaml` file, but also any relations / referances to the sensors included in the package fil. Delete includes,
* the `huawei_solar_pees.yaml` package file
* referances in other `.yaml` files
* referances in the *"Energy Dashboard"*
* refarances in *"Lovelace Cards"*

> :exclamation: **Restart Home Assistant and refresh browser. Log in.**<br>

#### Entities:
Go to "Settings > Devices & Services > Entities" and do a search for the sensors you have deleted. You can use "Search entities" but an easy way of doing this is 1) "CLEAR" any filter 2) Sort by "Status" (deleted sensors will appear with the red logo for "Restored") 3) Delete the sensors / entities from the package-file by clicking on "Remove Selected" .

> :bulb: You can delete several sensors by ticking the box on the left hand side and choose "Remove Selected".<br>

> :exclamation: **Restart Home Assistant and refresh browser. Log in.**

#### States:
Go to "Developer tools > States" and search for the sensors you wish to delete. Use the "Filter entities" to locate them. Click on the "i" and the "cogwheel". If you see the prompt *"This entity is no longer being provided..."* you can safely delete the sensor.
![Delete Developer States](https://github.com/JensenNick/huawei_solar_pees/blob/main/pictures/pictures_wiki/delete_developer_states.png)

#### Services:
In "Developer tools > Services" you can target specific sensors and purge them with the service "Recorder: Purge entities"

#### Statistics:
Go to "Developer tools > Statistics" and find the sensors highlighted with "Fix issue". Click on "Fix issue" and choose to delete the relevant sensors.

> :exclamation: **Restart Home Assistant and refresh browser. Log in.**

#### Check:
You do not want to start off with "old" sensors, so be sure to check that the sensors have been removed and I prefer to do a *"Reboot"* once I feel confident that all sensors have been removed.
