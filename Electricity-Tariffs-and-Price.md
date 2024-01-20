## Electricity Tariffs and Price

As mentioned in the README you need to provide two electricity price sensors - one for import (purchase) and one for export (sale). I use the [*"Energi Data Service integration by MTrab"*](https://github.com/MTrab/energidataservice?tab=readme-ov-file#setup), which makes life a lot easier with the dynamic and complex pricing models we have in Denmark. This integration is not exclusively created for the danish market, so be sure to check it out.

There are countless ways of setting up the two electricity price sensors needed all depending on your price model. I will be going through the process of setting the sensors with the *"Energi Data Service integration"*.

## Energi Data Service Integration
### Electricity Import / Purchase
Follow the [README - Setup](https://github.com/MTrab/energidataservice?tab=readme-ov-file#setup) provided for the *"Energi Data Service integration"* - you will setup the first sensor as part of the installation process. Set the first sensor up to give you the correct cost price (including tariffs and VAT) for import / purchase. If you need to setup a new sensor, follow the initial steps below.

Be sure to name this sensor `sensor.energi_data_service`, which is the default name used by the *"Energi Data Service integration"* .

### Electricity Export / Sale
Next you will need to add an entity for your export / sales price. Go to "Settings" > "Energi Data Service" and click on "Add Entry" and create a new entity named "Energi Data Service - Sale" with the name / entity id `sensor.energi_data_service_sale`.

* Choose your "Price Area" (East or West for danish users).
* Remove the tick in "Show prices including VAT".
* In "Template for additional cost" you need to add your tariff costs for export / sale (example below) as a negative value / with a "-" (minus) in front and in the required format e.g., {{ -0.04 | float }}.

If you wish you can add another entity showing the "spot price" in the same way, just without any additional cost.

> :exclamation: **Restart Home Assistant and refresh Your browser!**

You now have an entity showing the price you get for selling one kWh at the current hour. Go to "Developer tools" > "States", find the sensor and check that the price is correct (spot price - tariffs).

## Tariff on Export and Sale

In order to calculate / keep track of the tariff on export / sale, you can use the custom template sensor below. This custom sensor is part of my *"Huawei Solar EFLR package"* sensors but can also be used in other scenarios. If you wish, copy the sensor below to your configuration.yaml file. 

```yaml
template:
  - sensor:
      - name: "Tariff Export"
        unique_id: tariff_export
        unit_of_measurement: DKK/kWh
        state: >
          {% set energinet_indfoedningstarif = 0.3 %}
          {% set energinet_balancetarif = 0.24 %}
          {% set konstant_indfoedningstarif = 0.5 %}
          {% set jyskenergi_balancetarif = 2.5 %}
            {{ (
            energinet_indfoedningstarif + 
            energinet_balancetarif + 
            konstant_indfoedningstarif + 
            jyskenergi_balancetarif 
            ) / 100 }}
```

> **Note:** Correct / edit the tariffs that are input parameters enclosed with {% "curly bracket + percent" %}, to fit your tariffs. Note that the price is in "øre pr. kWh". If you change the set "name", you also need to change the name in the formula below, enclosed by the {{ "the double curly brackets" }}. Take care not to change indentation.