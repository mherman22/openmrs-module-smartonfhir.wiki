SMART-on-FHIR lets third-party clinical applications connect to an EHR as a data source, so an
application can be written once and run against any conformant EHR. OpenMRS implements the
[SMART App Launch Framework](https://hl7.org/fhir/smart-app-launch/) by pairing the FHIR API it already
has with [Keycloak](https://www.keycloak.org/) as its authorization server.

This page explains what the pieces are, how they fit together, how to set them up, and how to tell
whether it is working.

> This supersedes the 2021 version of this page. That guide targeted Keycloak 14, SMART App Launch 1.0,
> and the Reference Application 2.x user interface. All three have moved: Keycloak removed the Java
> adapters and the Wildfly packaging those instructions relied on, and the RefApp 2.x pages the launch
> used no longer ship. The current line targets **Reference Application 3.x, Keycloak 26, and SMART App
> Launch 2.x**.

## What you need

| | Version | Notes |
|---|---|---|
| OpenMRS Reference Application | 3.7.1 | Runs on OpenMRS Platform 2.8.8 |
| Keycloak | 26.7.1 | Pinned deliberately — see "A word about Keycloak upgrades" |
| fhir2 module | 4.2.0 | Serves every FHIR resource |
| authentication module | 2.3.0 | Owns the bearer scheme's registration |
| Java | 21 runtime, 17 bytecode | The module targets 17 and runs on the 21 the RefApp ships |

## The three repositories, and what each is for

> **These links point at forks.** The work described here is not upstream yet: the ported plugins and
> module live on `github.com/mherman22/…` until the pull requests are merged, at which point the URLs
> below become the `openmrs/…` ones. Cloning the upstream repositories today gives you the pre-upgrade
> code, which targets Keycloak 14 and will not load into Keycloak 26.


Three components sit between a clinician's browser and a patient's record. They are separate because
they answer separate questions.

| Repository | Answers | Required? |
|---|---|---|
| [openmrs-module-smartonfhir](https://github.com/mherman22/openmrs-module-smartonfhir) | How does the FHIR server take part in a launch, and how does it verify tokens? | Yes |
| [openmrs-contrib-keycloak-smart-auth](https://github.com/mherman22/openmrs-contrib-keycloak-smart-auth) | How does the authorization server implement SMART's OAuth2 extensions? | Yes |
| [openmrs-contrib-keycloak-auth](https://github.com/mherman22/openmrs-contrib-keycloak-auth) | Where do Keycloak's users come from? | No — but see below |

**openmrs-module-smartonfhir** is an OpenMRS module. It publishes the SMART discovery document,
verifies the bearer tokens presented on FHIR requests, issues the opaque handle that starts a launch,
and signs the statement that says *this clinician, this patient*. It never issues tokens and never holds
credentials.

**openmrs-contrib-keycloak-smart-auth** is a Keycloak plugin. It supplies the authenticators that carry
a launch through the authorization server, the protocol mapper that puts the chosen patient into the
token response, and the validator that enforces the `aud` parameter SMART 2.x requires. Without this
plugin a launch completes and the application receives no patient at all, so it is not optional.

**openmrs-contrib-keycloak-auth** is a second, smaller Keycloak plugin: a user storage provider that
makes the OpenMRS `users` table Keycloak's user database. It is optional in the sense that Keycloak can
find users elsewhere — its own store, LDAP, another identity provider — and the launch still works. It
is strongly recommended, because without it every clinician exists twice and the two copies have to be
kept in step by hand.

Two further repositories are not components but packaging, and you need them to set this up: the
[SMART on FHIR distribution](https://github.com/mherman22/openmrs-distro-smartonfhir) holds the realm
template, the `up.sh` that assembles a working stack, and `verify-env.sh`, which checks 66 properties of
a running environment; and
[openmrs-esm-smart-app-launch-app](https://github.com/mherman22/openmrs-esm-smart-app-launch-app) is the
O3 frontend module supplying the patient-selection screen a standalone launch lands on and the chart
action that starts an EHR launch.

The two Keycloak plugins share no code and no dependency in either direction. The only thing linking
them is a claim: the module maps a token to an OpenMRS user by `preferred_username`, so whatever
identity source you use, that claim must match a real OpenMRS username.

## How a launch works

There are two ways an application starts. Both end with the application holding an access token and one
patient's record.

| | Starts from | Does the clinician log in? |
|---|---|---|
| **EHR launch** | A patient's chart in OpenMRS | No. They are already signed in, and OpenMRS vouches for them. |
| **Standalone launch** | The application itself, opened cold | Yes, at Keycloak, with their OpenMRS password. |

### EHR launch

A clinician viewing a patient clicks an application in the chart's Actions menu. The application opens,
already showing that patient, with no second sign-in.

```mermaid
sequenceDiagram
    autonumber
    actor C as Clinician
    participant O as OpenMRS
    participant A as SMART app
    participant K as Keycloak
    participant F as FHIR API

    C->>O: Clicks "Launch an app" on a patient's chart
    Note over O: Issues a one-time handle,<br/>remembering clinician + patient
    O-->>A: Opens the app, passing iss and launch
    A->>K: Asks to be authorised (PKCE S256, aud)
    K-->>O: "Who is this?" — return with {APP_TOKEN}
    Note over O: Reads its own session cookie
    O-->>K: A signed token naming clinician and patient
    K-->>A: An authorisation code
    A->>K: Trades the code for a token
    K-->>A: Access token, plus the patient
    A->>F: GET /Patient/{id} with the token
    F-->>A: The record
```

Steps 1 to 3, OpenMRS starts the launch. It writes down who is launching and for which patient, hands
back an opaque single-use handle, and opens the application with two parameters only: `iss`, naming the
FHIR server, and `launch`, the handle. The application is told nothing about the patient yet.

Step 4, the application asks Keycloak for authorisation, presenting the handle, a PKCE `S256` challenge,
and an `aud` naming the FHIR server it intends to read.

Steps 5 to 7, Keycloak asks OpenMRS who this is. Rather than showing a login form, it redirects the
browser back into OpenMRS with a placeholder to fill in. Because that request goes to an OpenMRS URL it
carries the OpenMRS session cookie, so the module already knows who is signed in. It signs a short-lived
token naming the clinician and the patient, using the secret it shares with Keycloak, and sends the
browser back. Keycloak verifies the signature, not the session.

Steps 8 to 12, the application exchanges its code for an access token. The patient arrives in the
**token response**, beside the token rather than inside it, and the application reads the record from the
FHIR API using the token as a bearer credential.

### Standalone launch

Nobody is signed in and no patient has been chosen, so both happen at launch time. Keycloak presents a
login form, the credentials are checked against the OpenMRS user table through the federation plugin, and
the clinician then picks a patient.

One detail matters here. The patient picker is a frontend route, and the O3 application shell renders no
route until a session exists — it redirects to the login page instead, discarding the launch token in the
URL. So Keycloak is pointed at a small OpenMRS endpoint that establishes the session first and then
forwards to the picker.

## Setting it up

### 1. Build and install the two Keycloak plugins

Both are plain JARs. Keycloak loads any JAR placed in its `providers/` directory.

```bash
git clone https://github.com/mherman22/openmrs-contrib-keycloak-smart-auth.git
cd openmrs-contrib-keycloak-smart-auth && mvn clean install
cp keycloak-smart-auth/target/keycloak-smart-auth-*.jar $KEYCLOAK_HOME/providers/

git clone https://github.com/mherman22/openmrs-contrib-keycloak-auth.git
cd openmrs-contrib-keycloak-auth && mvn clean install
cp openmrs-keycloak-userstore/target/openmrs-keycloak-userstore-*.jar $KEYCLOAK_HOME/providers/
```

The federation plugin reads the OpenMRS database directly, so it needs a JDBC driver **beside it** in
`providers/`. Keycloak ships one for its own datasource, but Quarkus does not expose that to provider
classloaders:

```bash
cp mysql-connector-j-*.jar $KEYCLOAK_HOME/providers/
```

Then let Keycloak pick them up:

```bash
$KEYCLOAK_HOME/bin/kc.sh build
```

### 2. Import the realm

The realm is what actually wires the plugins into a flow, a client and a set of scopes. Plugins without
it are JARs that Keycloak loads and never invokes.

The realm is maintained as a **template** in the
[SMART on FHIR distribution](https://github.com/mherman22/openmrs-distro-smartonfhir/tree/main/realm),
because it names OpenMRS's URLs, the FHIR audience, database credentials and both plugins at once — it
belongs to the deployment rather than to any one plugin. The renderer refuses to emit an unsubstituted
placeholder, so a half-configured realm fails loudly instead of importing and doing nothing. Render it
for your environment and import it:

```bash
SMART_LAUNCH_SECRET=$(openssl rand -base64 32) \
OPENMRS_BASE_URL=https://openmrs.example.org/openmrs \
FHIR_BASE_URL=https://openmrs.example.org/openmrs/ws/fhir2/R4 \
OPENMRS_JDBC_URL=jdbc:mysql://db:3306/openmrs \
  realm/render-realm.py /path/to/import/openmrs-realm.json

$KEYCLOAK_HOME/bin/kc.sh start --import-realm
```

Keep the generated secret — the module needs the same value in step 4. The file must be named
`<realm>-realm.json`, or Keycloak's directory import rejects it.

### 3. Install the OpenMRS module

```bash
git clone https://github.com/mherman22/openmrs-module-smartonfhir.git
cd openmrs-module-smartonfhir && mvn clean install
cp omod/target/smartonfhir-*.omod $OPENMRS_DATA/modules/
```

### 4. Configure the module

Three files under `$OPENMRS_DATA/config`. Every key is spelled as the code binds it: the configuration
classes ignore unknown properties, so a misspelled key is discarded in silence rather than reported. All
keys are hyphenated, not camelCase.

`smart-oauth2.json` — the authorization server. `issuer` and `audience` are both required; if either is
missing the file is discarded and every SMART endpoint stays dark.

```json
{
  "issuer": "https://keycloak.example.org/realms/openmrs",
  "audience": "https://openmrs.example.org/openmrs/ws/fhir2/R4",
  "advertised-jwks-uri": "https://keycloak.example.org/realms/openmrs/protocol/openid-connect/certs",
  "allowed-clock-skew-seconds": 30
}
```

`advertised-jwks-uri` exists for the case where Keycloak is reachable by two names: the module fetches
keys server to server and may use an internal address, while an application reads the discovery document
from outside and needs one its browser can resolve.

`smart-secret-key.json` — the secret shared with Keycloak, the same value used when rendering the realm.
Treat it as a private key: anything that can sign with it can assert any username to Keycloak without a
password.

```json
{ "smart-shared-secret-key": "<the base64 secret from step 2>" }
```

`smart-apps.json` — the applications that may be launched from a chart. An EHR launch names an
application by `id` and the address is looked up here, so an application absent from this file cannot be
launched at all.

```json
{
  "apps": [
    {
      "id": "growth-chart",
      "name": "Growth Chart",
      "clientId": "growth-chart",
      "launchUrl": "https://growth.example.org/launch",
      "launchContext": "patient"
    }
  ]
}
```

### 5. Register the bearer scheme

In `openmrs-runtime.properties`. Without this, every FHIR request carrying a SMART token answers `401`
with nothing to say why:

```properties
authentication.scheme=smartBearer
authentication.scheme.smartBearer.type=org.openmrs.module.smartonfhir.web.smart.SmartBearerTokenAuthenticationScheme
```

## Checking that it works

Start with the discovery document. It is public, and it is the fastest way to tell whether the module
read its configuration:

```bash
curl -s https://openmrs.example.org/openmrs/ws/fhir2/R4/.well-known/smart-configuration | jq .
```

A `503` means the configuration was not read; check the log for the line written at startup. A `200`
should name your issuer and list `launch-standalone` among its capabilities.

Then walk a launch. The SMART on FHIR distribution brings up the whole stack and ships a verification
script that drives both launch flows and asserts around sixty separate things about them, including that
the application receives the patient it was launched for:

```bash
./up.sh
./verify-env.sh
```

## Endpoints the module adds

| | |
|---|---|
| `GET <fhir base>/.well-known/smart-configuration` | The discovery document. Public. |
| `GET /ms/smartApps` | The applications a clinician may launch. Requires a session. Omits each application's launch URL and client id. |
| `GET /ms/smartEhrLaunchServlet?appId=&patientId=` | Starts an EHR launch. Requires a session. |
| `GET /ms/smartPatientSelection?token=` | Where a launch needing patient selection lands. Establishes a session from the launch token, then forwards to the picker. |
| `GET /ms/smartLaunchOptionSelected?token=&patientId=` | Records the clinician's choice and hands back to Keycloak. |
| `GET /ms/smartAccessConfirmation?token=` | Where Keycloak asks the EHR to identify the clinician. |
| filter on `/ws/fhir2*` | Verifies bearer tokens, and adds the CORS headers the FHIR API needs. |

## What is not supported yet

Stated plainly, because a discovery document that claims more than the server does fails in a way that
looks like the application's fault.

- **Granular (v2) scope enforcement.** Scopes are parsed and advertised but not enforced; enforcement
  belongs in fhir2's resource providers, not here. This is why `permission-v2` is not advertised.
- **`launch/encounter` on a standalone launch.** An EHR launch establishes encounter context: the EHR
  names the visit and the token response carries it back as `encounter`, so `context-ehr-encounter` is
  advertised. A standalone launch has no visit to start from and there is no screen for choosing one, so
  it is refused with `501` and `context-standalone-encounter` is not advertised.
- **Backend Services** (`client_credentials`). Not implemented.
- **Token introspection.** Not advertised. Keycloak requires client authentication for it and answers a
  public client `403 {"error":"invalid_request","error_description":"Client not allowed."}`, so the
  endpoint is published only where a deployment states `introspection-endpoint` itself, meaning it has
  registered a confidential client that can use it.
- **Launch context at the resource server.** SMART 2.x delivers launch context in the token response,
  which only the application sees. The FHIR server never learns which patient a token was scoped to,
  which is what blocks scope enforcement above.

## A word about Keycloak upgrades

The SMART plugin implements Keycloak SPIs that Keycloak itself marks internal — the server logs
`KC-SERVICES0047` for each one. There is no public SPI for this work. A minor Keycloak upgrade can
therefore break the plugin with no compiler warning and no deprecation cycle, which is why the version is
pinned rather than floating. Move the pin only with a realm import verified against the new server; the
plugin repository ships a script that does exactly that against a throwaway container.

## Troubleshooting

| Symptom | Where to look |
|---|---|
| Discovery document answers `503` | The module did not read its configuration. `issuer` and `audience` are both required, and keys are hyphenated. |
| No launch action in the patient chart | Is the frontend module installed? Check the SPA import map. If a configuration file places the extension in a slot, confirm that slot exists in your RefApp version. |
| The launch dialog lists no applications | `smart-apps.json` is missing, or every entry lacks an `id` or a `launchUrl`. |
| The launch stops at a Keycloak error page | Check the realm imported cleanly, then the Keycloak log. A realm can import without error and still be wired wrong. |
| The application gets a token, but every FHIR call answers `401` | `audience` in `smart-oauth2.json` must match what the application sends in `aud`, and the bearer scheme must be registered in `openmrs-runtime.properties`. |
| A token verifies but names no user | The client is not granted the scope that emits `preferred_username`. The module logs this case with the remedy. |
| The application receives no patient | The `launch` scope needs its context mapper in the realm. |
| Clinicians cannot sign in, or `admin` cannot | The federation plugin needs its JDBC driver in `providers/`. Note the OpenMRS administrator has a NULL `username` and `admin` as its `system_id`. |

## Where things live

| | |
|---|---|
| [openmrs-module-smartonfhir](https://github.com/mherman22/openmrs-module-smartonfhir) | The OpenMRS module |
| [openmrs-contrib-keycloak-smart-auth](https://github.com/mherman22/openmrs-contrib-keycloak-smart-auth) | SMART's OAuth2 extensions for Keycloak |
| [openmrs-contrib-keycloak-auth](https://github.com/mherman22/openmrs-contrib-keycloak-auth) | OpenMRS as a Keycloak user store |
| openmrs-distro-smartonfhir | A runnable stack, the realm template, and the verification script. Not yet published; ask on Talk for access. |
