## Energy Sensors
In the second step power sensors are transformed to energy sensors - sensors with measurable energy in [kWh] (kilo-watt-hours). This is done with the help of the [*"Riemann sum integral sensor in HomeAssistant"*](https://www.home-assistant.io/integrations/integration/). This may cause some minor deviations e.g., compared to your energy meter and/or your energy bill from your electricity provider, but it is the most precise method without a dedicated energy meter on all flows.

Below is an overview and a short description of the custom energy sensors included in *"Huawei Solar PEES package"*.

| Name | Description |
| -- | -- |
| Energy Yield #1 <br />`sensor.energy_yield_1`                                | Energy yield from inverter #1. |
| Energy Yield #2 <br />`sensor.energy_yield_2`                                | Energy yield from inverter #2. |
| Energy Yield Total <br />`sensor.energy_yield_total`                         | Sum of energy yield from inverters. |
| Energy Export <br />`sensor.energy_export`                                   | Sum of energy exported to grid - this includes energy generated from the solar PV and energy discharged to grid from the battery. |
| Energy Export Yield <br />`sensor.energy_export_yield`                       | Energy yield exported to grid. This equals the sum of export minus export of energy discharged from the battery.
| Energy Import <br />`sensor.energy_import`                                   | Sum of energy imported from grid - this includes energy consumed in the house and energy used to charge the battery. |
| Energy House Load <br />`sensor.energy_house_load`                           | Sum of energy consumed in the house - this includes energy generated from solar PV plus energy consumed from grid and battery (note, it does not include energy imported to charge the battery). This corresponds to the amount of energy you would have imported from grid without a solar PV installation. |
| Energy House Load Grid <br />`sensor.energy_house_load_grid`                 | Energy imported from grid and consumed in the house. |
| Energy House Load Yield <br />`sensor.energy_house_load_yield`               | Energy generated from the solar PV and consumed in the house. |
| Energy Battery Charge <br />`sensor.energy_battery_charge`                   | Sum of energy used to charge the battery - this includes energy imported from grid and energy generated from the solar PV. |
| Energy Battery Charge Grid <br />`sensor.energy_battery_charge_grid`         | Energy imported from grid to charge the battery. |
| Energy Battery Charge Yield <br />`sensor.energy_battery_charge_yield`       | Energy generated from the solar PV and used to charge the battery. |
| Energy Battery Discharge <br />`sensor.energy_battery_discharge`             | Sum of energy discharged from the battery - either consumed in the house or discharged to grid. |
| Energy Battery Discharge Grid <br />`sensor.energy_battery_discharge_grid`   | Energy discharged from battery and exported to grid. |
| Energy Battery Discharge House <br />`sensor.energy_battery_discharge_house` | Energy discharged from battery and consumed in the house. |
| | |
