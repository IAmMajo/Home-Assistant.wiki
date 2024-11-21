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
* 4 scaled tiers, bronze, silver, gold, platinum
* integration must fulfill all rules of that tier and the tiers below
* 20 rules must be fulfilled to reach bronze tier
* https://developers.home-assistant.io/docs/core/integration-quality-scale/