SMART-on-FHIR lets a third-party clinical application connect to an EHR as a data source, so the
application is written once and runs against any EHR that speaks the standard. OpenMRS implements the
[SMART App Launch Framework](https://hl7.org/fhir/smart-app-launch/) by pairing the FHIR API it already
has with [Keycloak](https://www.keycloak.org/) as its authorization server.

This page explains the whole thing: what problem it solves, which piece does what, how to run it, what
happens on the wire, and what is not finished. It assumes no prior knowledge of SMART.

> This supersedes the 2021 version of this page, which targeted Keycloak 14, SMART App Launch 1.0 and the
> Reference Application 2.x user interface. All three have moved: Keycloak removed the Java adapters and
> the WildFly packaging those instructions relied on, and the RefApp 2.x pages the launch used no longer
> ship. The current line targets **Reference Application 3.x, Keycloak 26, and SMART App Launch 2.x**.

## 1 · The problem it solves

A clinician is looking at a patient in OpenMRS and wants a tool the EHR does not have — a growth chart, a
risk calculator, a specialist decision aid. Historically that meant somebody writing an OpenMRS module,
for OpenMRS, in Java.

SMART turns that around. The tool is an ordinary web application. It reads the patient's record through
the EHR's FHIR API, using an OAuth2 access token the EHR's authorization server issued to it. The same
application runs against Epic, Cerner and OpenMRS without changes, because all three implement the same
launch handshake.

Three things have to be true for that to work, and they are what this stack provides:

1. **The application must be told which patient**, without the clinician retyping anything. That is
   *launch context*.
2. **The application must get a token** scoped to what it needs, without ever seeing the clinician's
   password. That is the OAuth2 authorization code flow, with the EHR's authorization server in the
   middle.
3. **The FHIR API must accept that token** and act as the right user.

## 2 · The two ways an application starts

**EHR launch.** The clinician is already working in the chart and clicks the application. The EHR knows
which patient, and tells the application. *Scenario: a nurse recording a child's weight opens a growth
chart, and it comes up on that child, already plotted.*

**Standalone launch.** The clinician opens the application directly — a bookmark, a desktop shortcut — and
the application has to ask who the patient is. *Scenario: a clinician opens the same growth chart from a
browser bookmark at the start of a shift, and is shown a patient search before any data appears.*

This stack implements EHR launch end to end. The standalone machinery exists on the server — including a
patient-selection screen — but the demonstration application only implements the EHR half. See §11.

## 3 · Who does what

Five repositories, because five different questions need answering.

| | Answers | Required? |
|---|---|---|
| [openmrs-module-smartonfhir](https://github.com/mherman22/openmrs-module-smartonfhir) | How does the FHIR server take part in a launch, and how does it verify tokens? | Yes |
| [openmrs-contrib-keycloak-smart-auth](https://github.com/mherman22/openmrs-contrib-keycloak-smart-auth) | How does the authorization server implement SMART's OAuth2 extensions? | Yes |
| [openmrs-contrib-keycloak-auth](https://github.com/mherman22/openmrs-contrib-keycloak-auth) | Where do Keycloak's users come from? | Recommended |
| [openmrs-distro-smartonfhir](https://github.com/mherman22/openmrs-distro-smartonfhir) | How are all of these wired together into something that runs? | To run it |
| [openmrs-esm-smart-app-launch-app](https://github.com/mherman22/openmrs-esm-smart-app-launch-app) | Where does a clinician click? | For the UI |

**The module** publishes the SMART discovery document, verifies the bearer tokens presented on FHIR
requests, issues the opaque handle that starts a launch, and signs the statement that says *this clinician,
this patient*. It never issues tokens and never holds credentials.

**The Keycloak SMART plugin** supplies the authenticators that carry a launch through the authorization
server, the protocol mapper that puts the chosen patient into the token, and the validator that enforces
the `aud` parameter SMART requires. Without it a launch completes and the application receives no patient
at all, so it is not optional.

**The user federation plugin** makes the OpenMRS `users` table Keycloak's user database, so clinicians sign
in with the password they already have. Keycloak could find users elsewhere — its own store, LDAP — and the
launch still works; without it, every clinician exists twice and the copies must be kept in step by hand.

**The distribution** is the realm, the compose file, and the configuration that makes the other four agree.

**The frontend module** is the *Launch an app* action in the patient chart and the patient-selection screen
a standalone launch lands on.

The two Keycloak plugins share no code. The only thing linking them is a claim: the module maps a token to
an OpenMRS user by `preferred_username`, so whatever identity source you use, that claim must match a real
OpenMRS username.

## 4 · What you need

| | Version | Notes |
|---|---|---|
| OpenMRS Reference Application | 3.7.1 | Runs on OpenMRS Platform 2.8.8 |
| Keycloak | 26.7.1 | Pinned deliberately — see §12 |
| fhir2 module | 4.2.0 | Serves every FHIR resource |
| authentication module | 2.3.0 | Owns the bearer scheme's registration |
| Java | 21 runtime, 17 bytecode | The module targets 17 and runs on the 21 the RefApp ships |
| Docker | Compose v2 | For the distribution |

## 5 · Getting it running

From an empty directory:

```bash
for repo in openmrs-distro-smartonfhir openmrs-module-smartonfhir \
            openmrs-contrib-keycloak-smart-auth openmrs-contrib-keycloak-auth \
            openmrs-esm-smart-app-launch-app; do
  git clone https://github.com/mherman22/$repo.git
done

(cd openmrs-module-smartonfhir          && mvn clean install)
(cd openmrs-contrib-keycloak-smart-auth && mvn clean install)
(cd openmrs-contrib-keycloak-auth       && mvn clean install)

cd openmrs-distro-smartonfhir
cp .env.example .env          # then set SMART_LAUNCH_SECRET
docker compose up -d --build
```

That is the whole setup. One compose file, six services, no scripts. Maven needs JDK 17 or newer; the
frontend module needs no build of its own, because the frontend image packs it.

The first run installs the OpenMRS database and assembles the frontend from source — several minutes each.
Then open **http://localhost/openmrs/spa**.

### Two things a fresh database needs

Neither is a defect, and both bite exactly once:

**Set a password for the demo clinician.** OpenMRS's demo data creates `doctor` without one this stack can
use. Note the field is `newPassword`; `password` returns a 500.

```bash
UUID=$(curl -su admin:Admin123 "http://localhost/openmrs/ws/rest/v1/user?q=doctor&v=custom:(uuid,username)" \
  | python3 -c "import sys,json;print(next(u['uuid'] for u in json.load(sys.stdin)['results'] if u['username']=='doctor'))")
curl -su admin:Admin123 -X POST -H 'Content-Type: application/json' \
  -d '{"newPassword":"OpenmrsDoc123"}' "http://localhost/openmrs/ws/rest/v1/password/$UUID"
```

**Patient search is empty until the Lucene index is built.** FHIR reads work immediately; the search box
does not. Rebuild it from *Administration → Search Index*, or launch from a chart reached by URL.

### How the configuration works

There is no rendering step and nothing generated, which is worth understanding because earlier versions of
this stack had both.

**The realm is a template Keycloak fills in itself.** `keycloak/realm/openmrs-realm.json` contains
`${OPENMRS_BASE_URL}`, `${SMART_LAUNCH_SECRET}` and six more placeholders. Keycloak substitutes them from
its own environment during `--import-realm`, so the realm is committed as-is.

**The module is configured by environment variables.** The reference application image turns
`OMRS_EXTRA_SMART_ISSUER` into the runtime property `smart.issuer`, so the compose file states which
authorization server to trust and no configuration file is written. The module still reads its old JSON
files if they exist.

**One property cannot be expressed that way**, and it is worth knowing why. The image lowercases those
names, and the authentication module reads `authentication.whiteList` with a capital L. That property, and
the two registering the bearer scheme, are seeded into a fresh volume by `backend/Dockerfile`.

## 6 · A launch, step by step

Sign in to OpenMRS as usual.

![The OpenMRS login screen](https://raw.githubusercontent.com/mherman22/openmrs-distro-smartonfhir/main/docs/images/01-login.png)

Nothing here contacts Keycloak. At this point the browser holds one cookie, `JSESSIONID`, and **no Keycloak
session exists at all.** Remember that for §8.

Open a patient's chart.

![The patient chart](https://raw.githubusercontent.com/mherman22/openmrs-distro-smartonfhir/main/docs/images/04-patient-chart.png)

OpenMRS shows this patient's vitals as it records them: blood pressure 151/81, pulse 54, oxygen saturation
88.1%, BMI 21.4. Keep those numbers.

`Launch an app` sits in the Actions menu.

![The Actions menu](https://raw.githubusercontent.com/mherman22/openmrs-distro-smartonfhir/main/docs/images/05-actions-menu.png)

The action comes from the frontend module, placed there by `frontend/config-core_demo.json`. The apps it
offers come from the server — `backend/smart-apps.json` — so a deployment decides what may be launched and
a page cannot ask for more.

![The app picker](https://raw.githubusercontent.com/mherman22/openmrs-distro-smartonfhir/main/docs/images/06-app-picker.png)

The application opens, already holding the patient. No login screen appeared.

![The application, holding the launched patient](https://raw.githubusercontent.com/mherman22/openmrs-distro-smartonfhir/main/docs/images/07-app-received-the-patient.png)

Notice it is not showing the record back. It reports that **four of six latest vitals are outside their
reference range**, stages the blood pressure the way the 2017 ACC/AHA guideline does, declines to judge the
two vitals that have no adult range, and derives a **body mass index the server does not store** from
paired height and weight. Those readings match the chart above — two independent readings of one record.

![Trends and derived values](https://raw.githubusercontent.com/mherman22/openmrs-distro-smartonfhir/main/docs/images/08-derived-values.png)

## 7 · What happens on the wire

Six hops. Recorded during the walkthrough above, credentials redacted:

```
302  /openmrs/ms/smartEhrLaunchServlet?appId=vitals-review&patientId=…
200  localhost:3000/launch.html?iss=…&launch=<launch handle>
302  keycloak /protocol/openid-connect/auth?response_type=code&client_id=smartClient&…
302  /openmrs/smartonfhir/smartAccessConfirmation?token=…&launch=<launch handle>
302  keycloak /login-actions/authenticate?…&app-token=<signed launch token>
200  localhost:3000/index.html?state=<state>&code=<authorization code>
```

**Hop 1 — `SmartEhrLaunchServlet`.** Looks the application up in `SmartAppRegistry` (404 if unregistered —
the address comes from the registry, never from the request, which closed an open redirector). Requires
`Context.getAuthenticatedUser()` (401 otherwise). Mints a **launch handle** through
`SmartLaunchContextService.issue`: 256 bits from a CSPRNG, single-use, bound to the clinician who minted
it. Redirects to the application with `iss` and `launch`.

**Hop 2 — the application.** Reads `{iss}/.well-known/smart-configuration`, served by
`SmartConfigServlet`, and learns the authorization endpoint, the token endpoint, and that only `S256` PKCE
is accepted.

**Hop 3 — the authorize request**, carrying `client_id`, `scope`, `redirect_uri`, `aud`, the launch handle,
`state` and a PKCE challenge. Keycloak's flow is:

```
SMART browser flow
  REQUIRED     smart-audience-validator      → rejects unless aud names a permitted FHIR server
  REQUIRED     SMART authentication
      priority 10  ALTERNATIVE  smart-access-authenticator
      priority 20  ALTERNATIVE  auth-cookie
      priority 30  ALTERNATIVE  SMART forms
```

That order is load-bearing. With `auth-cookie` first, a second launch in one browser session was satisfied
by the existing session, the SMART authenticator never ran, no context was written, and the application
received the **previous launch's patient**.

**Hop 4 — `SmartLaunchAccessAuthenticator` hands the browser back to OpenMRS.** It generates an access
code, builds the action URL with `&app-token={APP_TOKEN}` appended, sets an auth note so the return trip is
not read as a fresh attempt, and redirects to `smartAccessConfirmation`.

**Hop 5 — `SmartAccessConfirmation` vouches.** Reads OpenMRS's *own* session cookie, redeems the launch
handle (single-use, and refused if a different user presents it), then signs an HS256 token carrying
`sub`, `patient`, `visit` and `fhirUser` with the shared secret, and redirects back with it. Keycloak
verifies it with the same key, writes the context onto the session as `smart-oidc-note.*` notes, resolves
the user through the federation provider, and treats that as the login.

**Hop 6 — the token exchange.** `SmartContextClaimMapper` reads those notes and puts the context in the
token response, where SMART says it belongs:

```json
{ "access_token": "…", "token_type": "Bearer", "expires_in": 300,
  "patient": "9ff54c5b-…", "id_token": "…",
  "scope": "openid launch fhirUser patient/Patient.rs …" }
```

The id_token carries `fhirUser` — `Practitioner/705f5791-…` — so the application knows *who* is using it.
The access token carries `patient` too, so the FHIR server can know which patient a token was scoped to.

**Then every FHIR request** passes `SmartBearerTokenFilter`, mapped to `/ws/fhir2`. It verifies the token
against the authorization server's published keys — asymmetric algorithms only, `iss` exact, `exp`
required, `aud` a **membership** test per RFC 7519 §4.1.3 because Keycloak issues multi-audience tokens —
then calls `Context.authenticate`, which routes to `SmartBearerTokenAuthenticationScheme`. That maps
`preferred_username` to an OpenMRS user by username **and then `systemId`**, because the stock `admin`
account has a null username. The session it creates is discarded in a `finally` block, so a bearer
credential never becomes an ambient cookie.

## 8 · Why no login page appears

This is the most common question, and the answer is not single sign-on.

Authentication happens **at launch time, synchronously**, inside the redirect chain above. It does not
happen at OpenMRS login: before the first launch there is no Keycloak cookie at all.

So Keycloak does have to authenticate the clinician on hop 4 — it has never seen them. It simply does not
ask. It delegates to OpenMRS, which reads its own session cookie and signs a token asserting who this is.
Keycloak accepts it because it holds the same secret. **The EHR vouches; Keycloak does not peek.**

The proof is what happens when you remove that cookie: launch from a browser with no OpenMRS session and
Keycloak falls through to a password form. The silence is an OpenMRS session cookie doing the work, not SSO.

## 9 · Scopes, and what this stack does with them

A scope like `patient/Observation.rs` packs three separate claims:

| Part | Means |
|---|---|
| `patient/` | only the launch patient's data — a *compartment* |
| `Observation` | only this resource type |
| `.rs` | read and search only; no create, update or delete |

SMART 2.x spells interactions `c r u d s`; the older syntax says `.read`, `.write`, `.*`. And the governing
rule: **a scope is a ceiling, never a grant.** `patient/Observation.rs` does not give an application
permission to read Observations — it limits it to at most that, within whatever the clinician could already
do. Correct enforcement is the intersection of the two.

This stack advertises `patient/Patient.rs`, `patient/Observation.rs`, `patient/Condition.rs` and
`patient/Encounter.rs`, grants them, and returns them in the token — and **does not enforce them.** See §11
for why, and why no `permission-*` capability is claimed as a result.

## 10 · What protects what

- **`aud` is validated** before authentication, by a Keycloak authenticator that fails closed. This is
  SMART's defence against an application being tricked into sending its token to a counterfeit FHIR
  server, and it is the reason a custom authenticator is needed at all: vanilla Keycloak ignores the
  parameter.
- **PKCE `S256` only.** `plain` is neither advertised nor accepted.
- **Launch handles** are 256-bit, opaque, single-use, and bound to the clinician who minted them. They used
  to be the patient UUID, which is guessable and discloses the very thing it stands for.
- **The launch address comes from the registry**, so the launch servlet cannot be told where to send a
  handle.
- **The shared secret has no default.** Anything able to sign with it can assert any username to Keycloak
  without a password, so the module fails closed when it is absent rather than trusting a built-in key.
- **Bearer tokens are verified locally** against published keys, with asymmetric algorithms only —
  permitting an HMAC algorithm would mean accepting a token signed with a secret this module also knows.
- **Refusals say nothing.** A rejected token gets `WWW-Authenticate: Bearer error="invalid_token"` and the
  reason is logged, never returned, so a caller cannot probe which check failed.

## 11 · What is not implemented, and why

**Scope enforcement.** Scopes are requested, granted and returned; nothing restricts a request by them, so
a launched application acts with the privileges of the clinician who launched it. Two things were in the
way. The first is now fixed: the access token carries `patient`, so the server can finally know which
patient a token was scoped to. The second remains — fhir2 4.2.0 offers no supported way for another module
to contribute a HAPI interceptor. `FhirRestServlet` unregisters every interceptor and registers a fixed
list, and it does so on every module start or stop, so an interceptor registered at runtime would work
until the next module event and then silently stop.

A servlet filter could refuse by resource type and interaction, and reject a search that does not name the
launch patient. It could not police `GET /Observation/{id}`, because the request carries no patient and the
resource has to be loaded to know whose it is. Enforcement that blocks searches but lets instance reads
through looks like a boundary and is not, which is why the partial version has not been built.

**Standalone launch** has no application. The module, the realm and the patient picker all support it.

**Encounter context** works — an EHR launch naming a visit returns it as `encounter` — but is not
advertised, because no environment exercises it and a capability nothing walks is one nobody notices
breaking.

**Backend Services** (`client_credentials`, `system/` scopes) is not implemented at all.

**A conformance run.** Every claim on this page is measured by hand. Inferno's SMART App Launch STU2.2
suite has not been run against this stack, and until it has, the honest phrasing is "conforms as far as we
have measured."

## 12 · Keycloak upgrades

Every SPI these plugins implement is one Keycloak marks internal — the server logs `KC-SERVICES0047` for
each — so a minor upgrade can break them with no deprecation cycle and no compiler warning. The version is
pinned deliberately. Things measured the hard way, worth checking on any bump:

- Authenticator provider ids must be **≤ 36 characters** — the column is `VARCHAR(36)`.
- An authentication flow's `description` must be **≤ 255 characters**.
- `AuthenticationExecutionExportRepresentation` **rejects unknown fields**, so a `_comment` key in an
  execution fails the whole realm import.
- The include-in-token-response config key is `access.tokenResponse.claim`. The wrong spelling imports
  cleanly and silently emits nothing.
- Declaring `clientScopes` in a realm suppresses Keycloak's built-ins, so `profile` must be declared
  explicitly or there is no `preferred_username`.
- The admin API refuses requests through a published port with `HTTPS required`; use `kcadm.sh` inside the
  container.

## 13 · Troubleshooting

**No *Launch an app* in the chart.** The frontend module has to be *in the app shell*, which is decided
when the image is built, not at runtime. Check `frontend/spa-assemble-config.json` names it, and remember
`docker compose build` does not replace a running container — `up -d` does.

**The launch spins between OpenMRS and Keycloak.** Fixed, but the shape is worth knowing: it happened when
OpenMRS returned no token and the authenticator re-challenged instead of letting the flow move on.

**`Schema validation: missing table [person]`** on a first run. Keycloak's federation provider validates
its mappings against the OpenMRS schema at startup, and on a fresh database that schema does not exist yet.
The compose file makes Keycloak wait for the backend to be healthy.

**The application receives the wrong patient.** Check the flow order in §7 — this is what
`smart-access-authenticator` running after `auth-cookie` looks like.

**`invalid_scope`.** Keycloak only grants a scope that exists as a client scope in the realm. Wildcards
such as `patient/*.rs` are not expanded for you.

## 14 · Where things live

| | |
|---|---|
| Discovery document | `{fhirBase}/.well-known/smart-configuration` |
| Launch entry point | `/openmrs/ms/smartEhrLaunchServlet` |
| The vouching endpoint | `/openmrs/smartonfhir/smartAccessConfirmation` |
| Launchable applications | `backend/smart-apps.json` in the distribution |
| The realm | `keycloak/realm/openmrs-realm.json` in the distribution |
| Where the launch action appears | `frontend/config-core_demo.json` |
| Which frontend modules exist | `frontend/spa-assemble-config.json` |
