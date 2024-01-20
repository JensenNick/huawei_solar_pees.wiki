## Dashboards, Views and Cards
Creating Dashboards Views and Cards is beyond these Wiki Pages. Please refer to the [HomeAssistant documentation for Dashboards, Views and Cards](https://www.home-assistant.io/dashboards/).

### Adjust Output
Once the package is installed you can go to "Developer tools" > "States" and find your newly added sensors, click on the "i", then click on the "cogwheel" and adjust "Display precision" and "Icon" to your liking (adjusting the precision of the sensor "here", will not affect the accuracy of the result).

## Power Sensors Card
The Power Sensor Cards will probably not have so much value in regards to the presentation of data, but it is an essential tool to make sure that the sensors are getting the correct reading from the *"Huawei Solar integration"*.

Copy the code into a "Manual Card" in a new view in your dashboard.

![Power Sensor 1](pictures/power_sensor_1.png)
![Power Sensor 2](pictures/power_sensor_2.png)
![Power Sensor 3](pictures/power_sensor_3.png)
![Power Sensor 4](pictures/power_sensor_4.png)
![Power Sensor 5](pictures/power_sensor_5.png)

```yaml
cards:
  - type: vertical-stack
    cards:
      - type: entities
        entities:
          - entity: sensor.power_inverter_input_total
          - entity: sensor.power_meter_active_power
          - entity: sensor.battery_charge_discharge_power
        title: Power
      - type: entities
        entities:
          - entity: sensor.power_inverter_input_total
          - entity: sensor.power_inverter_1_input
          - entity: sensor.power_inverter_2_input
        title: '- Yield'
      - type: entities
        entities:
          - entity: sensor.power_meter_active_power
          - entity: sensor.power_export
          - entity: sensor.power_export_yield
          - entity: sensor.power_import
        title: '- Import / Export'
      - type: entities
        entities:
          - entity: sensor.power_house_load
          - entity: sensor.power_house_load_yield
          - entity: sensor.power_house_load_grid
          - entity: sensor.power_battery_discharge_house
        title: '- House Load'
      - type: entities
        entities:
          - entity: sensor.battery_charge_discharge_power
          - entity: sensor.power_battery_charge
          - entity: sensor.power_battery_discharge
          - entity: sensor.power_battery_charge_grid
          - entity: sensor.power_battery_charge_yield
          - entity: sensor.power_battery_discharge_grid
          - entity: sensor.power_battery_discharge_house
        title: '- Battery Charge / Discharge'
columns: 1

```

## Energy Sensors Card
Copy the code into a "Manual Card" in a new view in your dashboard.

![Energy Sensors 1](pictures/energy_sensor_1.png)
![Energy Sensors 2](pictures/energy_sensor_2.png)
![Energy Sensors 3](pictures/energy_sensor_3.png)
![Energy Sensors 4](pictures/energy_sensor_4.png)

```yaml
square: false
type: grid
cards:
  - type: vertical-stack
    cards:
      - type: entities
        entities:
          - entity: sensor.energy_yield_total
          - entity: sensor.energy_import
          - entity: sensor.energy_export
        title: Energy
      - type: entities
        entities:
          - entity: sensor.energy_yield_total
          - entity: sensor.energy_yield_1
          - entity: sensor.energy_yield_2
        title: '- Yield'
      - type: entities
        entities:
          - entity: sensor.energy_house_load
          - entity: sensor.energy_house_load_grid
          - entity: sensor.energy_house_load_yield
          - entity: sensor.energy_battery_discharge_house
        title: '- House'
      - type: entities
        entities:
          - entity: sensor.energy_battery_charge
          - entity: sensor.energy_battery_discharge
          - entity: sensor.energy_battery_charge_grid
          - entity: sensor.energy_battery_charge_yield
          - entity: sensor.energy_battery_discharge_grid
          - entity: sensor.energy_battery_discharge_house
        title: '- Battery'
columns: 1
```

## Yield and Consumption Card

This card does require that you have the Multiple Entity Row card installed and I have added a status of my available battery capacity which I have not shared here.<br>

![Yield and Consumption 1](pictures/yield_consumption.png)

```yaml
square: false
type: grid
cards:
  - type: entities
    entities:
      - entity: sensor.energy_yield_total
        type: custom:multiple-entity-row
        icon: mdi:solar-power-variant-outline
        name: Yield
        state_header: Total
        secondary_info: false
        format: precision2
        entities:
          - entity: sensor.energy_house_load_yield
            name: House
            format: precision2
          - entity: sensor.energy_battery_charge_yield
            name: Battery
            format: precision2
          - entity: sensor.energy_export
            name: Export
            format: precision2
      - entity: sensor.energy_house_load
        type: custom:multiple-entity-row
        icon: mdi:home-lightning-bolt-outline
        name: Consumption
        state_header: Total
        secondary_info: false
        format: precision2
        entities:
          - entity: sensor.energy_house_load_yield
            name: Yield
            format: precision2
          - entity: sensor.energy_battery_discharge_house
            name: Battery
            format: precision2
          - entity: sensor.energy_house_load_grid
            name: Import
            format: precision2
    state_color: true
  - type: entities
    entities:
      - entity: sensor.energy_battery_charge
        type: custom:multiple-entity-row
        icon: mdi:battery-charging-medium
        name: Battery
        state_header: Charge
        secondary_info: false
        format: precision2
        entities:
          - entity: sensor.energy_battery_discharge
            name: Discharge
            format: precision2
          - entity: sensor.energy_battery_charge_yield
            name: Yield
            format: precision2
          - entity: sensor.energy_battery_charge_grid
            name: Import
            format: precision2
    state_color: true
  - type: entities
    entities:
      - entity: sensor.pv_economy_result_w_pv
        type: custom:multiple-entity-row
        name: Economy w PV
        secondary_info: false
        state_header: Cost w PV
        format: precision2
        entities:
          - entity: sensor.import_cost_2
            name: Import
            format: precision2
          - entity: sensor.export_income_2
            name: Export
            format: precision2
      - entity: sensor.pv_economy_result_wo_pv
        type: custom:multiple-entity-row
        name: Economy wo PV
        secondary_info: false
        state_header: Cost wo PV
        format: precision2
        entities:
          - entity: sensor.energy_house_load
            name: Consumption
            format: precision2
      - entity: sensor.pv_economy_nri_pv
        type: custom:multiple-entity-row
        name: Net Return
        secondary_info: false
        state_header: NRI Total
        format: precision2
        entities:
          - entity: sensor.pv_economy_nri_battery
            name: NRI Battery
            format: precision2
    state_color: true
columns: 1
```

## Net Return on Investment Card

![Net Return on Investment 1](pictures/net_return_on_investment_1.png)
![Net Return on Investment 2](pictures/net_return_on_investment_2.png)

```yaml
square: false
type: grid
cards:
  - type: entities
    entities:
      - entity: sensor.pv_economy_nri_pv
      - entity: sensor.pv_economy_nri_battery
    title: Net Return of Investment
  - type: entities
    entities:
      - entity: sensor.pv_economy_expenses_w_pv
      - entity: sensor.pv_economy_income_w_pv
      - entity: sensor.pv_economy_result_w_pv
      - entity: sensor.pv_economy_result_wo_pv
    title: Expenses & Income
columns: 1
```
