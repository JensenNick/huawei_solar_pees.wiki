## Welcome to the *"Huawei Solar - PEES"* Wiki Pages!
Please note that the provided custom sensors are based on a setup with two inverters and one battery. This is reflected throughout the [README](https://github.com/JensenNick/huawei_solar_pees) and these Wiki Pages.<br />
<br />

##  FAQ - Frequently Asked Questions

### How to clean / purge Home Assistant for previously installed sensors included in the *"Huawei Solar PEES package"*?
Since I have not found any official guideline on how to delete and purge unwanted sensors in Home Assistant, and have found myself struggling with this, I will give you my best advice. This is a bit of a tedious process and maybe you will have to repeat some steps.
> :bulb: It is important to continuously to Restart Home Assistant and refresh the browser. That means you have to log in several times. Quick restart will not do the job.
#### Delete
First step is to deleta all sensors. This means not only the .yaml file where the sensors are defined, but also all the references to these sensors. This includes,
* the `huawei_solar_pees.yaml` package file
* referances in other `.yaml` files
* referances in the *"Energy Dashboard"*
* refarances in *"Lovelace Cards"*
> :exclamation: **Restart Home Assistant and refres browser. Log in.**
#### States
Go to "Developer tools > States" and check if you can find any of the sensors you have deleted using the "Filter entities". If you find any redo the previous step.
In "Developer tools > Services" you can target specific sensors and purge them with the service "Recorder: Purge entities"
> :exclamation: **Restart Home Assistant and refresh browser. Log in.**
#### Statistics
Go to "Developer tools > Statistics" and find the sensors highlighted with "Fix issue". Click on "Fix issue" and choose to delete the relevant sensors.
> :exclamation: **Restart Home Assistant and refresh browser. Log in.**
#### Entities
Finally go to "Settings > Devices & Services > Entities" and look for sensors marked with the red logo for "Restored". Click on the sensor. Click on the cogwheel and choose "Delete".
> :bulb: You can delete several sensors by ticking the box on the left hand side and choose "Remove Selected".<br>

> :exclamation: **Restart Home Assistant and refresh browser. Log in.**