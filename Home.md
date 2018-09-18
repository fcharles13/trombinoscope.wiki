# Trombinoscope

Display a trombinoscope (organization chart with photographs) from Json/Yaml file.
See demo : [Trombinoscope (démo)](http://www.trombinoscope.ovh/ "Trombinoscope (démo)")

## Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes. See deployment for notes on how to deploy the project on a live system.

### Prerequisites

None

### YAML file
```
USERS:
  athompson:
    name: Allan Thompson
    departments:
    - Les Cigares du Pharaon
    - Le Crabe aux pinces d'or
    - Coke en stock
    - Vol 714 pour Sydney
    title: Marin, contrebandier
    phone: "1234567890"
  calvarez:
    name: Colonel Alvarez
    departments:
    - Tintin et les Picaros
    title: Colonel
    location: San Theodoros
    phone: "1234567890"
```