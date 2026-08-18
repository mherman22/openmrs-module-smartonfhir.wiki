## SMART on FHIR for OpenMRS

**[Using Keycloak for SMART-on-FHIR Support](Using-Keycloak-for-SMART-on-FHIR-Support)** — what the
pieces are, how a launch works on the wire, how to set it up, and how to tell whether it is working.
Targets Reference Application 3.x, Keycloak 26 and SMART App Launch 2.x, and supersedes the 2021 guide
written for Keycloak 14 and the RefApp 2.x user interface.

The code it describes lives in five repositories:

| | |
|---|---|
| [openmrs-module-smartonfhir](https://github.com/mherman22/openmrs-module-smartonfhir) | this module: discovery, bearer tokens, launch handles |
| [openmrs-contrib-keycloak-smart-auth](https://github.com/mherman22/openmrs-contrib-keycloak-smart-auth) | Keycloak's SMART OAuth2 extensions |
| [openmrs-contrib-keycloak-auth](https://github.com/mherman22/openmrs-contrib-keycloak-auth) | OpenMRS users as Keycloak's user store |
| [openmrs-distro-smartonfhir](https://github.com/mherman22/openmrs-distro-smartonfhir) | a working stack: the realm, `up.sh`, `verify-env.sh` |
| [openmrs-esm-smart-app-launch-app](https://github.com/mherman22/openmrs-esm-smart-app-launch-app) | the O3 patient-selection screen and chart action |

Those are forks. The work is not upstream yet, so cloning the `openmrs/…` repositories today gives you
the pre-upgrade code.
