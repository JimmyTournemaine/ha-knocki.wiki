# Knocki integration for Home Assistant

[Knocki](http://knocki.com/) is a small wireless smart device that transforms ordinary surfaces into touch controls.

## Installation

1. Get the latest release and deploy it to your `custom_components` folder.
2. Restart HA

## Configuration

### Add your Knocki device

* From your integration settings, select "+ Add an integration" and search 'Knocki'
* Customize your device name
* Choose if you want to limit requests to LAN (for security reasons, you should check this box).

![Capture d’écran 2024-02-12 à 10 10 27](https://github.com/JimmyTournemaine/ha-knocki/assets/11500953/633e9111-b70c-4632-adce-57ace8d458e3)

### Configure your Knocki device

Some options from the integration are reconfigurable. From an existing device, select "Configure" and change the options.

![Capture d’écran 2024-02-12 à 10 10 57](https://github.com/JimmyTournemaine/ha-knocki/assets/11500953/9d7067af-a1c5-46f2-a71b-4bf4a7d4a820)

## Automation

A blueprint is available to facilitate the integration of Knocki gestures events into your automations.

![Capture d’écran 2024-02-12 à 10 16 40](https://github.com/JimmyTournemaine/ha-knocki/assets/11500953/983fd6ee-6efa-4b8f-b9a3-acb92347e983)

From your automation settings, select the blueprint tab, then "Import a blueprint" and enter the following address to import the blueprint: `https://github.com/JimmyTournemaine/ha-knocki/blob/develop/blueprints/automation/knock.yaml`

