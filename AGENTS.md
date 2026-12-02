<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

### Code rules — binding for this agent (`.rule_book/`)

The rulebook in `.rule_book/*.mdc` is binding for this agent. Read the relevant file(s)
before writing code. Language files add to `000-sig-core`; they never relax it.

The `.mdc` extension and the frontmatter (`description:`, `globs:`, `alwaysApply:`) are
inherited from Cursor's rules format and are kept as scope metadata. These files no longer
live under `.cursor/`, so **Cursor does not auto-load them** — this `AGENTS.md` is what makes
them apply.

| File | Applies to |
|------|-----------|
| `000-sig-core.mdc` | every language, always |
| `010-secure-sdlc.mdc` | process: OWASP ASVS L2, STRIDE threat model, NIST SSDF, ISO 27001 |
| `011-secure-coding.mdc` | .NET / Angular / API secure-coding checks |
| `012-form-security.mdc` | any public POST (contact, signup, login) |
| `100-angular.mdc` | `**/*.ts`, `**/*.html`, `**/*.scss` |
| `110-csharp.mdc` | `**/*.cs`, `**/*.csproj`, `**/*.props` |
| `120-java.mdc` | `**/*.java`, `**/pom.xml`, `**/*.gradle` |
| `130-python.mdc` | `**/*.py`, `**/pyproject.toml` |
| `140-flutter.mdc` | `**/*.dart`, `**/pubspec.yaml` |

Hard limits for all NEW or CHANGED code (SIG guidelines → ISO/IEC 25010 maintainability):

- max **15 LOC** per function/method (excluding blanks, comments, signature, closing brace)
- max **4 branch points** per function, i.e. cyclomatic complexity ≤ 5 — `if`, `else if`,
  `case`, ternary `?:`, loops, `&&`, `||`, `??`, `catch` and guard clauses all count
- max **4 parameters** per function — group the rest into a record / value object / dataclass
- **no duplicated block of 6+ lines** — extract the shared logic
- one responsibility per file; no `Utils` / `Helpers` / `Manager` / `Common` dumping grounds;
  keep files under ~300 LOC
- classes ≤ ~200 LOC and ≤ 5 injected dependencies; Angular components ≤ ~150 LOC and ≤ 4
  injected dependencies; templates ≤ ~80 lines
- no circular module / package / project dependencies; prefer 5–12 balanced top-level components
- every new public function gets a unit test; a bug fix starts with a failing test that
  reproduces the bug; one behaviour per test, Arrange-Act-Assert

Do **not** game the metrics: never cram logic onto one line, never hide parameters in a
generic `options` / `Map<String, Object>` / `dict` bag, never split into `process1` /
`process2`. Allowed exceptions (generated code, framework-mandated signatures, exhaustive
`switch` over a closed set, data/mapping tables) must carry a one-line comment explaining
why and must be listed in the task summary.

Security is non-negotiable and every change must satisfy the OWASP Top 10 checklist in
`.rule_book/011-secure-coding.mdc` (A01–A10): validate all external input at boundaries; never build SQL,
shell commands or HTML by string concatenation; never hard-code secrets, tokens or
connection strings; check authorisation server-side on every endpoint (never trust the UI);
keep framework sanitization (no casual `bypassSecurityTrust*`); return generic errors to
clients and log details server-side without secrets or PII; time-box every outbound call.
Public forms ship **honeypot + signed time trap + antiforgery + rate limiting** first and
add Turnstile/ALTCHA only if spam still gets through; CAPTCHA tokens are always verified
server-side; login/register/forgot-password respond identically whether or not the account
exists.

Before declaring any task done: run the stack linter/analyzer and fix **all** reported
violations, run the unit tests and make them pass, run `./quality-check.sh` (lizard + jscpd)
when it exists and fix violations in the code you touched, and list any intentional
exceptions in the summary. Boy-scout rule for legacy code: every function you modify must
comply when you are done; do not refactor unrelated code unless asked.


#### Precedence when a rule conflicts with this repo

The rule files state *forward* targets (framework / language versions) that may be ahead of
what this repo actually builds with. The repo's build configuration wins over a version
number in a rule file: never write code for a version the build does not support. Hard
limits and the security rules still apply. Note every such conflict in the task summary.

#### Secrets

Passwords, tokens, keys and `.env` files never go into git. Production secrets live in Vault
(or GitHub Actions secrets for CI); local ones on the encrypted SECRETS stick. See
`~/PROJECTS/CONTABO/.goosehints`.
