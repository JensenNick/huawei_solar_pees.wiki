## Economy Sensors
In order to convert the result from the custom energy sensors, into actual economy figures the *"Huawei Solar PEES package"* includes the triggered sensor listed below. These sensors are created with input provided by *"KennethLavrsen"* in this post in the HomeAssistant community. You do not need to read / know / copy anything from this post.<br />

https://community.home-assistant.io/t/nordpool-integration-setup-of-sensor-for-denmark-with-3-tarif-rates-per-day-changing-month-by-month/521183/54

The triggered sensor gives a resulting delta value. This delta value is cumulated with a utility meter. Both sensors have been given the same name except that the utility meters have the suffix "_2" (underscore two). Below is an overview and a short description of the Economy Sensors included in the *"Huawei Solar PEES package"*. 

| Name | Description |
|--|--|
| Battery Charge Grid - Cost <br />`sensor.battery_charge_grid_cost_2`           | Cost related to charging the battery directly from grid. |
| Battery Charge Yield - Sale <br />`sensor.battery_charge_yield_sale_2`         | "Lost revenue" due to charging the battery with yield from the solar PV (which otherwise could have been exported and generated a revenue). |
| Battery Discharge House - Saving <br />`sensor.battery_discharge_house_saving_2`| Savings related to usage of the battery to cover house loads. |
| Battery Discharge Grid - Sale <br />`sensor.battery_discharge_grid_sale_2`     | Income related to discharge / sale of electricity to the grid. 
| Export - Income <br />`sensor.export_income_2`                                 | Income related to export of electricity either yield from the solar PV or discharging of the battery to grid. |
| Export Yield - Sale <br />`sensor.export_yield_sale_2`                         | Income related to export of solar PV yield directly ti grid.
| Import - Cost <br />`sensor.import_cost_2`                                     | Costs related to purchase of electricity from grid. This includes electricity to cover house loads and charging of the battery. |
| House Load - Cost <br />`sensor.house_load_cost_2`                             | The house load which without yield from a solar PV, should have been purchased from grid. |
| House Load Grid - Cost <br />`sensor.house_load_grid_cost_2`                   | The part of the house load which is covered by purchase from grid. |
| House Load Yield - Saving <br />`sensor.house_load_yield_saving_2`             | The part of the house load which is covered by the yield from the solar PV. |
| | |

## Solar PV Economy
The provided custom PV economy sensors help you track and evaluate the profitability and economical return on your solar PV investment.

Below is an overview and a short description of the PV Economy Sensors included in the *"Huawei Solar PEES package"*. Please note that none of the sensors take your initial financial investment into account.

| Name | Description |
|--|--|
| PV Economy - Result wo PV <br /> `pv_economy_result_wo_pv`                   | The "fictive" economical net result you would have had without your solar PV system. |
| PV Economy - Result w PV <br /> `pv_economy_result_w_pv`                     | The economical net result you have with your solar PV system. |
| PV Economy - Expenses w PV <br /> `pv_economy_expenses_w_pv`                 | The net expenses for import / purchase of electricity. This sensor id equal to `sensor.import_cost_2`. |
| PV Economy - Income w PV <br /> `pv_economy_income_w_pv`                     | The net income for export / sale of solar PV production. This sensor is qual to `sensor.export_income_2`. |
| PV Economy - NRI PV <br /> `pv_economy_nri_pv`                               | The Net Return on your Investment in solar PV including the battery. This sensor compares the actual costs with costs you would have had without solar PV.
| PV Economy - NRI Battery <br /> `pv_economy_nri_battery`                     | The Net Return on your Investment in battery. This sensor takes into account that the solar PV production used to charge the battery, could otherwise been exported / sold. |
| | |