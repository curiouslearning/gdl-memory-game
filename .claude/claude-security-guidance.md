# Security review guidance: Curious Learning baseline

Context: our users are children learning to read, often on low-end shared Android devices, offline or on poor
networks. Their parents or schools consent for them. Our systems also include content tools (CMS) used by staff.
Treat any leak of a child's data, any tracking of a child, or any path from a child to unsafe content as HIGH.
Report a finding only with a concrete exploit path. Skip pure style issues and theoretical risks.

**Children's Data & Privacy (COPPA, GDPR Art. 8, UK Age Appropriate Design Code):**
- New collection, storage or transmission of personal data about a child (name, email, phone, photo, voice
  recording, precise location, contacts, advertising ID, hardware IDs) that the spec does not justify
- Learner identifiers that are not pseudonymous, or that are joined with directly identifying data
- Personal data, learner IDs, tokens or free-text input written to logs, analytics events, error reports or URLs
- Third-party advertising, attribution or behavioural-tracking SDKs, fingerprinting, or cross-app tracking in a
  child-facing app
- Analytics or crash reporting sent to a vendor without a pseudonymous ID, or with default PII collection left on
- Data kept with no retention limit or deletion path, or removed from the UI but not deleted from storage
- Children's data sent to a new external service (including AI/LLM APIs) or region that the plan does not name

**Child Safety in the App:**
- External links, purchases, sharing, account or settings screens reachable by a child without a parental gate
- Chat, free-text entry, or user-generated content shown to other users without moderation
- Device permissions (camera, microphone, location, contacts, storage) requested without a feature that needs
  them, or before the moment of use
- WebView/hybrid shells (Capacitor, Cordova, Expo) that load remote or unvalidated URLs, enable JavaScript
  bridges to untrusted origins, or allow arbitrary navigation

**Content Pipeline (CMS → apps):**
- Content, URLs or file paths from the CMS, a query parameter (e.g. a `content=` URL) or a remote JSON
  rendered as HTML, executed as script, or used in a URL without validation against the content schema and an
  allowlist of hosts
- Uploaded files (images, audio, animation, archives) accepted without type, size and extension checks, served
  from the app origin, or extracted without path-traversal protection
- Server-side fetches of user- or CMS-supplied URLs (SSRF), including to cloud metadata endpoints
- Publishing flows that let unreviewed or draft content reach children's devices

**Authentication & Authorisation:**
- Non-public endpoints without authentication, or authorisation checked only in the client
- Missing ownership or role checks (IDOR): one staff user or tenant reading or changing another's resources
- Weak session handling: tokens in localStorage or URLs, missing expiry or revocation, no CSRF protection on
  cookie-based auth, insecure cookie flags (Secure, HttpOnly, SameSite)
- Mock, bypass or test authentication modes that can be enabled in a deployed environment
- Token or secret comparison that is not constant-time

**Injection & Output Handling:**
- SQL, NoSQL, shell, template or path injection: queries or commands built by string concatenation
- XSS: untrusted data in `innerHTML`, `dangerouslySetInnerHTML`, `v-html`, `document.write`, `eval`, or
  similar raw sinks
- Unsafe deserialisation of untrusted data
- Open redirects driven by user input

**Secrets & Configuration:**
- Secrets, API keys, service-account files, signing keys or keystores committed, logged, or bundled into client
  code (frontend env vars prefixed for the client, mobile builds, service workers)
- Debug modes, verbose errors, stack traces, source maps with secrets, or admin tools exposed in production
- Permissive CORS (`*` with credentials, reflected origins), missing security headers (CSP, HSTS,
  frame-ancestors), or HTTP instead of HTTPS
- IAM, database or CI roles broader than the change needs; public storage buckets holding non-public data

**Offline & Client Storage:**
- Service workers or offline caches that store authenticated API responses, tokens or personal data, or that
  serve one user's cached data to another user of a shared device
- Sensitive data in unencrypted local storage, IndexedDB, SQLite or files where a platform secure store exists

**Supply Chain & CI:**
- New dependencies that are unmaintained, typo-squatted, have known high or critical CVEs, or run install scripts
  without need
- CI workflow changes that expose secrets to untrusted pull requests, use unpinned third-party actions/orbs, or
  widen deploy permissions
- Lockfile changes not explained by the manifest change
