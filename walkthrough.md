# Security Summary

**Reviewed Files**: 9
**Issues Resolved**: 4

### Issues Resolved
| Area | File | Line | What Was Happening | Impact | Status | How It Was Fixed |
|---|---|---|---|---|---|---|
| Exposed API Key & OAuth Client ID | `firebase-applet-config.json` | 4 | Hardcoded Firebase `apiKey` (`AIza...`), `appId`, `messagingSenderId`, and `oAuthClientId` were stored directly in a tracked source file and not excluded by `.gitignore`. | High | Fixed | Removed hardcoded key and client ID literals from `firebase-applet-config.json`, added `firebase-applet-config.json` to `.gitignore`, defined environment variable placeholders in `.env.example`, and added `getRuntimeFirebaseConfig` in `app.js`. |
| Overly Permissive Database Rules | `firestore.rules` | 16 | Firestore rules allowed blanket public reads on `/dossiers/{dossierId}` (exposing investigator names), lacked strict key allowlists (`hasOnly`), omitted document ownership checks (`ownerId`) on updates/deletes, and did not verify `email_verified`. | High | Fixed | Hardened `firestore.rules` and `firebase-blueprint.json` with strict schema blueprints (`isValidSite`, `isValidDossier`), path ID validation (`isValidId`), verified user checks (`email_verified == true`), owner/admin isolation for `/dossiers`, immutable fields (`id`, `ownerId`, `createdAt`), and deployed the rules. |
| Unvalidated Dynamic CTA URL | `app.js` | 143 | The external Launch App URL was assigned directly to the anchor `href` attribute without validating the URL protocol or host against an allowlist. | Medium | Fixed | Added `getSafeExternalUrl` to parse the URL, enforce the `https:` protocol, and restrict the hostname to an explicit allowlist before assigning `href`. |
| Development Dependency Advisory | `package.json` | 30 | `esbuild` resolved to `0.27.7`, which had a known low-severity development server file-read advisory (`<0.28.1`). | Low | Fixed | Upgraded `esbuild` to `^0.28.1` in `package.json` and `overrides`, resulting in zero advisories in `bun audit`. |

### Safeguards Verified
| Area | File | How It's Protected |
|---|---|---|
| API Keys & Secrets | `firebase-applet-config.json`, `.env.example`, `.gitignore` | No hardcoded `AIza...` keys or secret literals exist in source files; `.env.example` uses empty variable placeholders and `.gitignore` blocks config files from being committed. |
| Firestore Access Control | `firestore.rules`, `firebase-blueprint.json` | Enforces default-deny catch-all, verified email authentication, strict field allowlisting (`hasAll`/`hasOnly`), field length limits, immutable metadata, and owner-only access on investigator dossiers. |
| DOM Rendering & URLs | `app.js`, `index.html` | Uses safe `textContent` bindings for all dynamic data source items, validates external CTA links against an `https:` host allowlist, and enforces a strict Content-Security-Policy and Referrer-Policy in `index.html`. |

## PoC Verification

### Hardcoded Firebase Config Secret & Unauthenticated Dossier Access

#### Summary
| Field | Value |
|---|---|
| Issue Type | Exposed Credentials in Config File & Overly Permissive Firestore Rules |
| Impact | High |
| Affected File | `firebase-applet-config.json:4`, `firestore.rules:16` |
| Test Scenario | 1) Scanning tracked repository files for `AIzaSy` keys; 2) Unauthenticated `get`/`list` or shadow-field `update` (`{ "campaignTitle": "X", "isAdmin": true }`) on `/dossiers/dossier-1`; 3) Passing `javascript:alert(1)` to `getSafeExternalUrl()`. |

#### How It Was Fixed
Hardcoded credential strings were scrubbed from `firebase-applet-config.json` and moved to runtime environment variable declarations (`VITE_FIREBASE_*` in `.env.example`) with `firebase-applet-config.json` added to `.gitignore`. Simultaneously, `firestore.rules` was rewritten with strict Zero-Trust ownership and schema validation blueprints and deployed to Firestore, while `getSafeExternalUrl()` in `app.js` blocks any non-`https:` or non-allowlisted URLs.

#### Step-by-Step Trace
| Step | What Happens in the Code | Outcome |
|---|---|---|
| 1 | Repository file tree is scanned for hardcoded `AIza` keys in `firebase-applet-config.json:4` and `.env.example` | Only empty placeholders (`""` and `VITE_FIREBASE_API_KEY=`) exist; `.gitignore:9` blocks local config commits |
| 2 | Unauthenticated or non-owner request arrives at `/dossiers/{dossierId}` in `firestore.rules:89` | Blocked by `isVerifiedUser() && isValidId(dossierId) && (isOwner(existing().ownerId) || isAdmin())` |
| 3 | Authenticated user attempts a shadow-field write (`isAdmin: true`) or owner spoofing on `/sites/{siteId}` or `/dossiers/{dossierId}` in `firestore.rules:42` | Blocked by `data.keys().hasOnly(...)`, `incoming().ownerId == request.auth.uid`, and `affectedKeys().hasOnly(...)` |
| 4 | Malicious URL `javascript:alert(1)` is passed into `getSafeExternalUrl(rawUrl)` at `app.js:97` | `parsed.protocol !== "https:"` triggers at `app.js:100`, returning `"#"` safely |
| 5 | Final result | **Handled Safely** |

#### Conclusion
**Fix Verified** - No hardcoded API keys remain in the codebase, external URLs are restricted to allowlisted HTTPS hosts, and deployed Firestore rules strictly enforce verified identity, document ownership, and schema bounds.
