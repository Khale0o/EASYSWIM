# Easy Swim · Web distribution

This repository contains the compiled Flutter Web files for an academy management interface. The deployable directory is [web](web), including the Flutter bootstrap, JavaScript bundle, assets and hosting configuration.

[Open Easy Swim](https://swimsaas-production.web.app/)

## Preview the build

From the repository root run `python -m http.server 8000 --directory web` and visit `http://localhost:8000`. Access to academy records requires an authorized account.

Make feature changes in the Flutter source project and regenerate the distribution. Keep generated bundles and their corresponding assets together when deploying.
