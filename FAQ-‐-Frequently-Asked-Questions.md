***
### Does the *"Huaewi Solaer PEES package"* also work with other price sensors like Nordpool?
Yes it does. You do need to replace the references to the two input sensors listed below. The `huawei_solar_pees.yaml` package file include these sensors as text in the top of the file for an easy global edit or search/replace. There is no option to save individual changes made to the package file.
```yaml
'sensor.energi_data_service' (price pr. kWh you pay for purchase/import)
'sensor.energi_data_service_sale' (price pr. kWh you receive for sale/export)
```
***
### How can I clean / purge previously installed sensors included in the *"Huawei Solar PEES package"*?
Since I have not found any official guideline on how to delete and purge unwanted sensors in Home Assistant, I will try to give you my best advice / approach. This is a bit of a tedious process and maybe you will have to repeat one or more steps.

**Backup:**
> :exclamation: **First of all, make a full backup of Home Assistant and download it to your computer!**

**Delete:** Next step is to deleta all sensors. This means not only the `huawei_solar_pees.yaml` file, but also any relations / referances to the sensors included in the package fil. Delete includes,
* the `huawei_solar_pees.yaml` package file
* referances in other `.yaml` files
* referances in the *"Energy Dashboard"*
* refarances in *"Lovelace Cards"*
> :exclamation: **Restart Home Assistant and refresh browser. Log in.**<br>
> :bulb: It is important to *"Restart Home Assistant"* and refresh the browser. You will have to log in every time you restart and refresh. Quick restart will not do the job.

**Entities:** Go to "Settings > Devices & Services > Entities" and do a search for the sensors you have deleted. look for sensors marked with the red logo for "Restored". Click on the sensor. Click on the cogwheel and choose "Delete".
> :bulb: You can delete several sensors by ticking the box on the left hand side and choose "Remove Selected".<br>
> :exclamation: **Restart Home Assistant and refresh browser. Log in.**

**States:** Go to "Developer tools > States" and search for the sensors you wish to delete. Use the "Filter entities" to locate them. Click on the "i" and the "cogwheel". If you see the prompt *"This entity is no longer being provided..."* you can safely delete the sensor.
![Delete Developer States](https://github.com/JensenNick/huawei_solar_pees/blob/main/pictures/pictures_wiki/delete_developer_states.png)

**Services:** In "Developer tools > Services" you can target specific sensors and purge them with the service "Recorder: Purge entities"

**Statistics:** Go to "Developer tools > Statistics" and find the sensors highlighted with "Fix issue". Click on "Fix issue" and choose to delete the relevant sensors.
> :exclamation: **Restart Home Assistant and refresh browser. Log in.**

**Check:** You do not want to start off with "old" sensors, so be sure to check that the sensors have been removed and I prefer to do a *"Reboot"* once I feel confident that all sensors have been removed.

***
