# Special Event Operations Teams test

This repository tests the `teams-integrated-authorization` workflow and the
ArcGIS component migration on Special Event Operations before any change to
production (`jonpedder/special-event-monitoring`, which is unchanged). It is a
copy of production commit `79729d8`, published at
`https://jonpedder.github.io/special-event-monitoring-teams-test/`.

## What differs from production

| Area | Test copy |
| --- | --- |
| ArcGIS OAuth client | Test client `G0v7gtANMj18q3sy` (`config.json`, `src/teams-oauth.js`) |
| Teams app | New app ID (see `teams-app/manifest.json`), named **Special Event Ops Test**, with a personal app and a channel tab |
| Browser storage | Own SDK namespace (`special-event-monitoring-teams-test`), so it does not share sign-in with production on `jonpedder.github.io` |
| Deprecated APIs | The Zoom, Home, LayerList, BasemapGallery, Bookmarks and Expand widgets on the Operations Map are replaced by the matching `arcgis-*` components |
| Sign-in in Teams | The Teams host signs in once and renews the session (below). The Operations Map shows **Checking your ArcGIS session…** until the credential arrives; Settings stores browser preferences only and opens immediately |
| Data | Uses the same live layers as production. The test copy is **not** read-only |

Standalone (outside Teams) the pages behave as production and the gate in
`src/teams-gate.js` stays inactive. `aar-app.html` is the standalone
single-file build and is unchanged; it still uses the production client.

## Sign-in and session renewal

The Teams tab opens `teams-host.html`. It shows **Restoring your ArcGIS
session…**, signs in once with the ArcGIS authorization-code flow (PKCE) and
passes the credential in memory to the Operations Map and Settings pages, which
load in its iframe.

- The refresh token is limited to 12 hours, so users sign in about once a day.
- The host renews the access token before it expires and when the tab becomes
  visible, Teams resumes the app or a page asks for the credential.
- Signing out removes the saved state and revokes the refresh token.

Storage risk: pages on `jonpedder.github.io` share one browser origin, so any
page there could read the saved refresh token. The 12-hour limit and
revocation on sign-out reduce, but do not remove, that risk.

## Before installing (owner)

Add these redirect URIs to the **test** OAuth registration
(`G0v7gtANMj18q3sy`). Keep its existing redirects:

- `https://jonpedder.github.io/special-event-monitoring-teams-test/teams-oauth-callback.html`
- `https://jonpedder.github.io/special-event-monitoring-teams-test/oauth-callback.html` (standalone pop-up sign-in)
- `https://jonpedder.github.io/special-event-monitoring-teams-test/`
- `https://jonpedder.github.io/special-event-monitoring-teams-test/index.html`
- `https://jonpedder.github.io/special-event-monitoring-teams-test/settings.html`

## Install in Teams

1. Zip `teams-app/manifest.json`, `teams-app/color.png` and
   `teams-app/outline.png` with the files at the ZIP root
   (`Special-Event-Operations-Teams-Test-v1.0.0.zip`).
2. In Teams, select **Apps** > **Manage your apps** > **Upload an app** >
   **Upload a custom app**, choose the ZIP and select **Add**.
3. In a channel select **+**, choose **Special Event Ops Test** and **Save**.
4. Select **Sign in with ArcGIS** and confirm the Operations Map opens.

## Test plan

1. **Navigation**: move between the Operations Map and Settings without
   another sign-in.
2. **Tab switching**: switch to other Teams tabs and back; the app restores
   without asking for sign-in.
3. **Map tools**: zoom, home, layers, basemaps and bookmarks (add and edit)
   work; playback, asset selection and CSV export behave as production.
4. **Console**: no ArcGIS deprecation warnings.
5. **Sign-out**: the header sign-out returns the tab to the sign-in card.

## Test results

| Date | Client | Result |
| --- | --- | --- |
