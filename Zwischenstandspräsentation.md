Inhalte:
- [ ] Home Assistant vorstellen
- [ ] verschiedene Angriffsarten evaluieren (über Geräte die mit HA verbunden sind, ... )
- [ ] Integaration vorstellen

- [ ] Abstimmung mit dem Flipper Team (Angriff über Zigbee)

# Integration publishing requirements

## HACS
### For custom repositories
* Public GitHub repository
* Helpful description, topics, and README
* Valid hacs.json manifest file
### For default repositories
* All of the above
* Integration must not override any core integrations
* https://github.com/home-assistant/actions#hassfest
and https://github.com/hacs/action must pass
* CI checks must pass
* Repository owner submits PR for review

## Home Assistant
* 20 minimum requirements
* https://developers.home-assistant.io/docs/core/integration-quality-scale/