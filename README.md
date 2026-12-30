# openMensaMax
[![🔁 RunParsers](https://github.com/MaxEtMoritz/openMensaMax/actions/workflows/updateFeed.yml/badge.svg)](https://github.com/MaxEtMoritz/openMensaMax/actions/workflows/updateFeed.yml)

[OpenMensa](https://openmensa.org) parser for canteens using [MensaMax](https://mensamax.de/).

## Validate generated feeds

After running `npm start` or `npm run start:allweeks`, run `npm test` with
`xmllint` installed (`libxml2-utils` on Ubuntu). It checks every XML file in
`pages/feeds/`, including metadata, weekly feeds and cached previews, against
the local copy of the [OpenMensa schema](https://openmensa.org/open-mensa-v2.xsd).
The check runs offline and fails if no XML files exist or any feed is invalid.

## Credits
Created with a modified version of [mensamax-api](https://github.com/philippdormann/mensamax-api) (Licensed under AGPL3.0 license).

The idea to host the parser via GitHub action and Pages (including the inspiration for the GitHub action definition file) came from [this project](https://github.com/cvzi/mensa) (licensed under GPL3.0 license)