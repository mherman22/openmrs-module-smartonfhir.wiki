## SMART on FHIR for OpenMRS

**[Using Keycloak for SMART-on-FHIR Support](Using-Keycloak-for-SMART-on-FHIR-Support)** — the whole thing
in one page: what problem SMART solves, which component answers which question, how to run it, a launch
walked through with screenshots, every hop on the wire, what protects what, and what is not finished.
Targets Reference Application 3.x, Keycloak 26 and SMART App Launch 2.x, and supersedes the 2021 guide
written for Keycloak 14 and the RefApp 2.x user interface.

If you are new to this, read it from the top — the sections build on each other, and §1 assumes no prior
knowledge of SMART.

### Quick answers

| | |
|---|---|
| **Why is there no Keycloak login page?** | §8. Authentication happens during the launch, not at OpenMRS login, and OpenMRS vouches with its own session cookie. |
| **How do I run it?** | §5. Five clones, three `mvn install`, then `docker compose up -d --build`. |
| **What does `patient/Observation.rs` mean?** | §9. A compartment, a resource type and a set of interactions — and a ceiling, not a grant. |
| **Why are scopes not enforced?** | §11. The prerequisite is now in place; fhir2 offers no supported way to add a HAPI interceptor. |
| **The launch button is missing.** | §13. The frontend module has to be in the app shell, which is decided when the image is built. |

### The repositories

| | |
|---|---|
| [openmrs-module-smartonfhir](https://github.com/mherman22/openmrs-module-smartonfhir) | discovery, bearer tokens, launch handles |
| [openmrs-contrib-keycloak-smart-auth](https://github.com/mherman22/openmrs-contrib-keycloak-smart-auth) | Keycloak's SMART OAuth2 extensions |
| [openmrs-contrib-keycloak-auth](https://github.com/mherman22/openmrs-contrib-keycloak-auth) | OpenMRS users as Keycloak's user store |
| [openmrs-distro-smartonfhir](https://github.com/mherman22/openmrs-distro-smartonfhir) | a working stack: one compose file, the realm, the demo application |
| [openmrs-esm-smart-app-launch-app](https://github.com/mherman22/openmrs-esm-smart-app-launch-app) | the chart action and the patient picker |

Those are forks. This work is not upstream yet, so cloning the `openmrs/…` repositories gives the
pre-upgrade code.
