**Not findings for Curious Learning projects (filter out):**
- Denial of service, resource exhaustion or missing rate limiting, unless it affects authentication or costs money
  per request
- Missing hardening with no concrete exploit path
- Findings only in test files, fixtures, mocks, seed data or local-only tooling (local stack scripts, mock auth
  that the deployed build cannot enable)
- Outdated dependencies without a known exploitable CVE (the dependency audit gate covers these)
- Static, bundled, reviewed learning content (letters, words, audio, images) displayed as intended
- Learner IDs that are random, pseudonymous and documented in the plan, used in analytics as the plan describes
- Client-side code that only hides UI, when the server enforces the same rule
