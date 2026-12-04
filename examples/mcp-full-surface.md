<!--
WORKED EXAMPLE of PLAN-TEMPLATE.md.

Source: openpairing2/docs/plans/mcp-full-surface.md (598 lines, written by Fable 5.1, implemented 2026-11-07).
This file rearranges that plan into the template and condenses it:
  - The tool catalogue (175 tools listed by name), the helper signatures and the per-part
    implementation notes are summarised; the original keeps the full lists.
  - Every optional section of the template is filled here, so that a reader sees what goes where.
    A real plan of this kind would leave some of them out.
  - Text marked † did not exist in the original and was added to show the template's fields. It is
    derived from facts the original states elsewhere. Where the original had no information
    (a volume, a reviewer, an estimate), the cell says so instead of inventing it.
  - Everything else is taken from the original, reworded only where the section needed it.
-->

# Every openpairing feature as an MCP tool, for arbiters and admins

| | |
|---|---|
| **Status** | IMPLEMENTED (2026-11-07) |
| **Date** | 2026-11-07 (last change: 2026-11-07) |
| **Owner** | Minh Cuong Tran † |
| **Approver** | Minh Cuong Tran † |
| **Reviewers** | none recorded in the original † |
| **Size** | L |
| **Base** | not recorded in the original † |
| **Links** | `docs/mcp-endpoint.md` (user documentation of the result); no epic or ticket in the original † |
| **Template version** | 2.0 † |

---

# Part I: Management

## 1. Summary

An arbiter or admin can run a tournament from start to finish through an AI client such as Claude Desktop or
Claude Code. Every feature of the web application is reachable as an MCP tool at the existing `/api/mcp`
endpoint, protected by personal API tokens that carry the user's own rights. The same tokens also work against
the REST API. The work is one deliverable in six phases; the original plan gave no effort estimate.

## 2. Context and problem

openpairing has an MCP endpoint today, but it is small: seven read-only tools over rating data, clubs and the
legacy archive, open to anyone. Nothing an arbiter or admin does in the web interface can be done from an MCP
client. A person who wants an AI assistant to set up a tournament, enter results or generate the next round
has no way to do it.

The request is for full coverage: every feature, for arbiters and admins too.

## 3. Goals and non-goals

**Goals**

| # | Goal | Success criterion |
|---|---|---|
| G1 | An MCP client can run a Swiss tournament end to end | One session creates a tournament, adds players, generates a round, enters results and reads the standings |
| G2 | The same holds for team tournaments | The Swiss team flow passes in the same test suite |
| G3 | A token never grants more than its owner has, and can grant less | Read-only tokens are refused on writes; destructive actions need a separate flag; a revoked token returns 401 |
| G4 | No feature is left out by accident | A test fails when an API route exists that is neither offered through MCP nor listed as excluded with a reason |
| G5 | Actions through MCP are attributed to the user | The audit log shows the user for every action taken with their token |

**Non-goals**

- OAuth sign-in for MCP clients. Personal tokens come first; nothing in this design blocks OAuth later.
- A separate MCP server process. The endpoint stays inside the application.
- Refactoring the 216 route handlers into services. See D1.
- Player self-service flows that work through e-mail links or the portal cookie (registration, withdrawal,
  result confirmation). They cannot be driven by a token and several send e-mail.
- Creating a token through a token. Tokens are created only in the browser.

## 4. Decisions of record

Taken with the user before the plan was written. Not to be reopened without an amendment.

| # | Question | Decision | Not chosen | By, date |
|---|---|---|---|---|
| 1 | Transport | The existing in-app Streamable-HTTP endpoint | A separate process | user, 2026-11-07 † |
| 2 | Authentication | Personal API tokens, created on the account page; a token inherits the user's role. Scope read or read-write, a separate flag for destructive actions, optional expiry. Admins can list and revoke anyone's tokens | OAuth (may come later) | user, 2026-11-07 † |
| 3 | Endpoint | One endpoint for public and authenticated tools; the tool list is static, the access tier is enforced per call | Separate endpoints per audience | user, 2026-11-07 † |
| 4 | Scope | Everything: arbiter read and write, destructive actions, admin and super-admin, public reads, rating lists | A read-only or arbiter-only first version | user, 2026-11-07 † |
| 5 | How tools reach the logic | Through the existing REST route handlers, by a loopback HTTP call with the caller's token | Extracting a service layer first | user, 2026-11-07 † |
| 6 | Tool shape | A curated catalogue of about 175 tools, plus two generic tools that can call any allowed API route | Curated tools only; generic tools only | user, 2026-11-07 † |

## 5. Assumptions, dependencies and constraints

**Assumptions**

| # | Assumption | If false |
|---|---|---|
| A1 | The application runs as one container, so a loopback call to `127.0.0.1` reaches itself | Set `INTERNAL_API_BASE_URL`; the design allows for it |
| A2 | AI clients cope with a tool list of about 130 entries | Lower the default profile to `lean` (about 75 tools) |

**Dependencies** †

| # | Depends on | For what, and by when | Owner |
|---|---|---|---|
| DP1 | AI client applications that speak MCP over HTTP and can send a token with each request (Claude Desktop, Claude Code) | Every goal; needed for the manual check at the end of M6 | their vendors |
| DP2 | The existing REST interface of the application | Every tool calls it (decision 5); needed from M3 | this project |
| DP3 | The deployment as one container behind the web server | The application must be able to call itself (A1); needed from M3 | the operator, here the user |

**Constraints**

- All edits happen in a git worktree (project rule).
- Any database migration states its impact on production data before it is written (project rule, section 17).
- Any feature that touches tournament setup, pairings or rounds covers all seven tournament types or justifies
  each exclusion (project rule, section 19).
- An MCP request may run for at most 60 seconds.

**Impact areas** †

- Sign-in for the REST interface: every protected function now also accepts a token.
- The MCP endpoint: from seven public tools to the full catalogue.
- The account page and the admin's user dialog: new token management.
- The admin audit log: two new kinds of entry, and entries for actions taken with a token.
- Translations: new texts in all 31 languages.
- The user documentation of the MCP endpoint, which is rewritten.
- The project's own instructions for adding a route: each new route must now be classified for MCP.

**What does not change**

- The business logic, validation, audit trail and error format of the REST routes.
- The seven existing public MCP tools keep their names and behaviour.
- Browser sign-in. Sessions by cookie work as before.

## 6. Stakeholders, roles and users

The original names only "the user". † The table is derived from the access tiers of section 16.

| Who | Role in this work | Needs from it | Informed how |
|---|---|---|---|
| The user (owner of the project) | decides, reviews, operates | all five goals, without a refactoring first | directly, in the working session |
| Arbiters | use | to run a tournament through an AI client (G1, G2) | the rewritten user documentation |
| Admins and super-admins | use, operate | the admin functions as tools; to list and revoke anyone's tokens | the rewritten user documentation |
| Players with an account | use | the player-level tools with a token of their own | the rewritten user documentation |

**User characteristics** †

| User role | How they use it | Device | Location or conditions | Volume and peak times |
|---|---|---|---|---|
| Arbiter | Creates a token in the browser once; then sets up the tournament, adds players, generates rounds and enters results by asking an AI client | A computer with an AI client that supports MCP; a browser for the token page | not stated in the original | not stated in the original |
| Admin, super-admin | As the arbiter, plus user and system administration and revoking other people's tokens | as above | not stated in the original | not stated in the original |
| Player | Reads own data and public data through the player-level tools | as above | not stated in the original | not stated in the original |
| Anyone without a token | The public tools, as before | any MCP client | – | limited to 30 calls per minute per address |

## 7. Delivery plan

The original lists twelve implementation steps; they are grouped here into six phases.

| # | Phase | Delivers | Depends on | Estimate | Exit gate |
|---|---|---|---|---|---|
| M1 | Tokens in the data model and the REST layer | Token table, token library, every REST route accepts a token | none | not estimated † | Existing test suite green; a `curl` with a token lists tournaments |
| M2 | Token management | Create, list and revoke in the account page and for admins; audit entries; translations | M1 | not estimated † | API test specs for token create, use and admin revoke pass |
| M3 | MCP authentication and dispatcher | The MCP endpoint accepts tokens and can call REST on the caller's behalf | M1 | not estimated † | A `whoami` tool returns the user, role and scope for a token |
| M4 | Route catalogue and tool infrastructure | Every API route classified as offered or excluded; the generic tools; the completeness test | M3 | not estimated † | The completeness test passes with all routes classified |
| M5 | The curated tools | Tools for all 16 areas, each with tests | M4 | not estimated † | One test file per area green; the seven-type matrix test green |
| M6 | Profiles, end-to-end test, documentation | Tool profiles, resources, prompts, the end-to-end specification, rewritten user documentation | M5 | not estimated † | The end-to-end run of G1 and G2 passes; the documentation names every tool |

Order and parallel work: M2 and M3 can run side by side after M1. Within M5 the areas are independent once M4
has fixed the tool names.

Basis of the estimates: not estimated: the original plan gave no effort figures. †

## 8. Effort, timeline and cost

Not estimated: the original plan contained no effort figures, dates or cost. † The only sizing statement is
comparative and belongs to D1: extracting a service layer first "would be a multi-week refactor before any
coverage exists".

- **Fixed dates:** none.
- **Cost beyond effort:** none; no new service, licence or infrastructure.
- **If time runs out, cut in this order:** not stated in the original. † The design allows one: curated tools
  for the less used areas (broadcast, images, admin) can be dropped, because the generic tools still reach
  their routes.

## 9. Risks

| # | Risk | Early signal | Mitigation | Fallback | Owner |
|---|---|---|---|---|---|
| R1 | The tool list is too long for some clients and costs context in every conversation | A test measures the size of the tool list and caps it | Three profiles (lean, core, full); the default is core | Clients choose `lean`; everything else stays reachable through the generic tools | owner † |
| R2 | Large files (exports, backups) exceed what a tool result can carry | File results above 4 MB | A size cap with an error that names the download address; a summary mode for backups | Download through REST with the same token | owner † |
| R3 | The extra internal HTTP call makes slow operations time out | Round generation or large exports approach 60 seconds | Cancellation is passed through; the slow paths were checked against the limit | Run the operation through REST directly | owner † |
| R4 | Error messages reach the AI client in the wrong language | Non-English text in tool errors | MCP calls default to English; the raw error is always included in structured form | none needed | owner † |
| R5 | A request is rate-limited twice, by token and by address | Unexpected 429 answers during a long session | Accepted and documented | Raise the token limit | owner † |
| R6 | More than one application instance: the loopback call reaches the wrong one | Deployment changes from one container | A setting for the internal address | none needed | owner † |

## 10. Open questions

None. The original closes with "Resolved open questions": file uploads are supported up to 8 MB; player
accounts may hold tokens and get only the player-level tools; the default profile is `core`; tournament
registration by a player is not offered as a tool.

## 11. Rollout, rollback and communication

- **Rollout steps:** merged as sequential pull requests from one worktree; the migration is additive and runs
  with the normal deployment. No feature flag: the new tools are inert until a user creates a token.
- **Rollback:** drop the token table and type (statements in section 17). Forward fix preferred.
- **Who is told, when, by whom:** not stated in the original. † The rewritten `docs/mcp-endpoint.md` is the
  announcement for users.
- **Watch after rollout:** not stated in the original. †

---

# Part II: Technical

## 12. Functional requirements

The original has no user stories or scenarios. † The three features below are derived from its goals
(section 3), its interface description (section 16) and its acceptance checks (section 21); nothing in them
goes beyond what those sections state.

### FR1. Personal API tokens

- **Tracker:** none in the original.
- **Covers:** G3, G5.
- **Description:** A signed-in user creates a token on the account page and gives it a name, a scope (read or
  read-write), an optional flag that allows destructive actions, and an optional expiry. The secret is shown
  once. The user can revoke a token at any time; an admin can list and revoke the tokens of any user. A token
  works at the MCP endpoint and at the REST interface.
- **User story:** As an arbiter or admin, I want to create a personal token with limited rights, so that an
  AI client can act for me without my password and without more rights than I choose to give it.
- **Process flow:**
  1. The user signs in with the browser and opens the token page of their account.
  2. They enter a name and choose the scope, the destructive flag and the expiry.
  3. The application shows the secret once. The user copies it into the AI client's configuration.
  4. The client sends the token with every request.
  5. The user revokes the token on the same page when it is no longer needed.
- **Prototype:** none; the QA matrix `docs/qa/api-tokens.md` describes the token pages.

| # | Scenario | Given (precondition) | When (action) | Then (expected result) | Notes |
|---|---|---|---|---|---|
| FR1-S1 | Create a token | A user signed in with the browser, with fewer than 25 active tokens | They create a read-write token | The secret (`opk_` and 64 characters) is returned once; afterwards only its prefix is shown; the audit log has an entry | |
| FR1-S2 | Read-only token on a write | A token with the scope read | It is used on a writing route or tool | 403 with the code `apiTokenReadOnly`; nothing is changed | |
| FR1-S3 | Destructive action without the flag | A read-write token without the destructive flag | It is used on a destructive route or tool | 403 with the code `apiTokenDestructiveRequired`; nothing is changed | |
| FR1-S4 | Revoked token | A token that was revoked | It is used on any route or tool | 401 with the code `apiTokenInvalid`, also when a valid browser session is present | D3 |
| FR1-S5 | A token cannot create a token | A valid read-write token | It is used to create a token | 403 with the code `apiTokenCookieOnly` | D4 |
| FR1-S6 | Token limit | A user with 25 active tokens | They create another | 409; no token is created | |
| FR1-S7 | Admin revokes | An admin, and another user's active token | The admin revokes it | The token is refused from then on (FR1-S4); the audit log has an entry. If the other user is an admin, only a super-admin can do it | |

- **Quality requirements of this feature:** SR1 to SR4 (section 18).

### FR2. Run a tournament through an AI client

- **Tracker:** none in the original.
- **Covers:** G1, G2, G5.
- **Description:** Every step an arbiter takes in the web interface to run a tournament is a tool: create the
  tournament, add players, generate a round, read the pairings, enter results, read the standings. The tools
  act with the rights of the token's owner.
- **User story:** As an arbiter, I want to set up and run a tournament by asking an AI assistant, so that I
  do not have to do every step by hand in the web interface.
- **Process flow:** create tournament → add players in bulk → generate round → read round → enter results →
  read standings → generate the next round.
- **Prototype:** none; there is no screen. The `run_next_round` prompt shows the intended conversation.

| # | Scenario | Given (precondition) | When (action) | Then (expected result) | Notes |
|---|---|---|---|---|---|
| FR2-S1 | Swiss tournament end to end | A read-write token of a user who may manage tournaments | In one session the client creates a tournament, adds players, generates a round, enters the results and reads the standings | Every step succeeds and the standings show the entered results | |
| FR2-S2 | Team tournament end to end | As FR2-S1 | The same for a Swiss team tournament, with board results | Every step succeeds and the standings show the entered results | |
| FR2-S3 | Tool that does not fit the tournament type | A tournament of a type the tool does not serve | The tool is called | The route's own 400 comes back as a tool error with status, error and code; nothing is changed | section 19 |
| FR2-S4 | Attribution | Actions were taken with a token | An admin opens the audit log | Each action is listed under the token's owner | |
| FR2-S5 | Smaller tool list | A client that connects with `?profile=lean` | It lists the tools | It gets the smaller set; every other function stays reachable through FR3 | D7 |

- **Quality requirements of this feature:** a request ends within 60 seconds (section 5); tool errors are in
  English unless the client asks otherwise (R4); SR2, SR5, SR6.

### FR3. Reach any allowed function through two generic tools

- **Tracker:** none in the original.
- **Covers:** G4.
- **Description:** Functions that are rarely used have no tool of their own. Two generic tools reach them:
  `list_api_routes` lists the routes a token may call, `call_api` calls one of them.
- **User story:** As an admin, I want to call a function that has no tool of its own, so that nothing the web
  application can do is out of reach for the assistant.
- **Process flow:** `list_api_routes` → choose a route → `call_api` with method, path and body → the route's
  answer.
- **Prototype:** none.

| # | Scenario | Given (precondition) | When (action) | Then (expected result) | Notes |
|---|---|---|---|---|---|
| FR3-S1 | Call a route without a tool of its own | A valid token, and a route that is in the catalogue | `call_api` is called with its method and path | The route's answer is returned; the rights are those of the token, as at the REST interface | |
| FR3-S2 | Cookie-only route | A valid token | `call_api` is called with a route that is reserved for the browser session | 403 with the code `apiTokenCookieOnly` | D4 |
| FR3-S3 | A new route is added to the code | A route file that is neither in the catalogue nor in the exclusion list | The test suite runs | The completeness test fails and names the route | D5 |

- **Quality requirements of this feature:** SR2, SR4.

## 13. Verified facts and reuse map

| # | Fact | Verified at |
|---|---|---|
| F1 | `/api/mcp` is a small, unauthenticated, read-only server with 7 tools | `src/lib/mcp/tools.ts` |
| F2 | About 95 routes write to the database inline; result entry is an 869-line route with four transactions | route handlers under `src/app/api/` |
| F3 | Round generation returns `NextResponse` objects, so it cannot be called as a plain function | `src/lib/pairing/round-generation/*` |
| F4 | The self-reset guard calls `auth()` a second time; with a token that returns null and the guard passes silently | `admin/users/[id]/reset-password/route.ts:34` |
| F5 | `GET …/players/[playerId]/dwz-history` has no authorisation guard | found during the survey; fixed in M1 |
| F6 | The container runs `node server.js` on port 3000 behind Caddy; `getServerBaseUrl()` returns the public address and must not be used for loopback | deployment configuration |

**Reuse**

| Existing | Where | Used for |
|---|---|---|
| Token generation with hash and prefix | `src/lib/broadcast/ingest-token.ts` | The API token generator is a copy of it |
| Request validation schemas | `src/lib/validations/` | Each tool imports the route's own schema as its input schema; none is duplicated |
| `requireAuth()` and the helpers built on it | `src/lib/auth-helpers.ts` | One edit gives every protected route token support |
| Route patterns for per-user and admin resources | `api/me/aliases`, `api/admin/users/[id]` | Models for the token routes |
| The project's route skill | `.claude/skills/add-api-route` | Followed for every new route |

## 14. Architecture overview

Tools do not contain business logic. Each tool call becomes an HTTP request to the application's own REST API,
carrying the caller's token.

**As-is** † (from F1 and F6)

```
MCP client ──no credentials──▶ /api/mcp ──▶ 7 read-only tools (rating data, clubs, legacy archive)

Browser ──session cookie────▶ src/proxy.ts ──▶ route.ts → requireAuth() ──▶ business logic, audit
```

Workflow today: an arbiter or admin does every step in the browser. An MCP client can only read public data;
the two paths do not meet.

**To-be**

```
MCP client ──Bearer opk_…──▶ /api/mcp
                                 │ tool call: tier check → rate limit
                                 ▼
                      callApi({method, path, body, auth})     src/lib/mcp/api-client.ts
                                 │ loopback http://127.0.0.1:3000/api/… + Authorization
                                 ▼
                      src/proxy.ts   (adds method/path hints, refuses cookie-only paths)
                                 ▼
                      route.ts → requireAuth() → resolveApiSession()   src/lib/api-token/session.ts
                                 │ token? verify, enforce scope → a Session-shaped object
                                 │ no token? browser session as today
                                 ▼
                      unchanged business logic, audit, error format
```

Workflow afterwards: † the user creates a token in the browser once; the AI client sends it with each tool
call; the MCP layer checks the tier and the rate limit; the dispatcher calls the REST route on the same
machine with the token; the route resolves the token to the user and runs as it does for the browser.

Single enforcement point: the REST layer. The tier check in the MCP layer is only an earlier, clearer refusal.

New: the token library, the dispatcher, the route catalogue, the tool modules. Changed: `requireAuth()`, the
proxy, the MCP route file. Unchanged: every route's own logic.

## 15. Design decisions

### D1. Tools call the REST routes over loopback HTTP

- **Why:** the logic lives inside the route handlers (F2, F3). Loopback keeps authentication, validation,
  audit, automatic backup and error format identical for the web interface and for MCP callers, with no
  duplicated logic. As a side effect the whole REST API accepts tokens.
- **Trade-off accepted:** one extra HTTP hop per tool call, and two rate limits on one request.
- **Alternatives rejected:** extracting services from the routes first, "a multi-week refactor before any
  coverage exists".

### D2. A tool's destructive tier is derived, not declared

- **Why:** one function, `isDestructiveApiRoute()`, classifies routes. The REST layer enforces with it, and
  the MCP catalogue computes each tool's tier from the routes the tool calls. Interface text, enforcement and
  tool tiers cannot drift apart.
- **Trade-off accepted:** the list of destructive routes is maintained by hand in one file.
- **Alternatives rejected:** a tier written on each tool.

### D3. An invalid token is refused, never downgraded

- **Why:** if a request carries a token that is invalid, revoked or expired, the request is denied. It does
  not fall back to the browser session.
- **Trade-off accepted:** a client with a stale token gets an error even if a valid cookie is present.

### D4. Some routes stay cookie-only

- **Why:** a token must never create tokens, change passwords or impersonate a user.
- **Deliberately not built:** token creation through MCP.

### D5. A hand-maintained route catalogue, enforced by a test

- **Why:** the completeness test walks every route file and fails unless each method and path is either in the
  catalogue or in the exclusion list with a reason. Adding a route without deciding its MCP fate fails the
  build (G4).
- **Trade-off accepted:** one more file to edit when a route is added; the project's route skill and
  `CLAUDE.md` are updated to say so.
- **Alternatives rejected:** generating the catalogue from the route files, which cannot supply tiers or
  descriptions.

### D6. Curated tools plus a generic escape hatch

- **Why:** curated tools give an AI client clear names and compact answers; `list_api_routes` and `call_api`
  reach everything else and keep rare routes out of the tool list.
- **Trade-off accepted:** two ways to do the same thing.

### D7. Tool profiles

- **Why:** some clients degrade above 100 to 150 tools. Three profiles (`lean`, `core`, `full`) are selected
  per request; the default is `core`.

## 16. Interfaces and contracts

**Token format.** `opk_` followed by 64 hexadecimal characters. Only the SHA-256 hash is stored.

**Token routes.**

| Route | Purpose | Notes |
|---|---|---|
| `GET, POST /api/me/tokens` | list own; create | create is cookie-only; refused while impersonating; 409 at 25 active tokens; the plaintext is returned once |
| `DELETE /api/me/tokens/[id]` | revoke own | audited |
| `GET /api/admin/users/[id]/tokens`, `DELETE …/[tokenId]` | admin list and revoke | an admin-level target needs a super-admin |

**Refusals by the session resolver.** 401 `apiTokenInvalid`; 403 `apiTokenReadOnly` (write with a read
token); 403 `apiTokenDestructiveRequired`; 403 `apiTokenCookieOnly`.

**Access tiers for tools.** `public` (always), `player` (any valid token), `read` (token of a user who may
manage tournaments), `write` (read plus read-write scope), `destructive` (write plus the destructive flag),
`admin`, `super_admin`.

**Dispatcher.** `callApi({ method, path, query?, body?, files?, auth, locale?, timeoutMs? })`. The path must
start with `/api/`. Default timeout 55 s. Files up to 8 MB as multipart. Non-2xx JSON bodies pass through
unchanged.

**REST to MCP result mapping.** An error status becomes a tool error with the status, error, code and details
in structured form. Binary answers become an embedded file resource, capped at 4 MB.

**New REST routes.** `GET /api/tournaments` (scope, page, page size, search) and
`GET /api/tournaments/[id]/disputes`.

Frozen for the tool authors in M5: the tool names in the catalogue and the `ToolDefinition` type. The original
plan lists all names per area.

## 17. Data model and migration impact

One new table `ApiToken` (owner, name, token hash, display prefix, scope, destructive flag, expiry, last used,
revoked, created), one new enum `ApiTokenScope`, two new audit event types. Migration name: `add_api_tokens`.

1. **Survives:** every existing row and column. The change is purely additive.
2. **Changes:** nothing is backfilled. The token table starts empty.
3. **Locks:** creating a table and a type takes no lock on existing tables. Adding the enum values holds a
   catalogue lock for milliseconds. The `User` table is not altered; the foreign key lives on the new table.
4. **Rollback:** `DROP TABLE "ApiToken"; DROP TYPE "ApiTokenScope";` then
   `prisma migrate resolve --rolled-back add_api_tokens`. The two enum values stay, unused and harmless.
   Forward fix preferred.

## 18. Quality attributes

### Security and privacy

**Scoping** †

| | |
|---|---|
| **Level** | CREATE (proposed by the author of this example; the original records no scoping) |
| **Justification** | The work adds a new kind of credential and opens every protected function to it. No earlier security assessment is recorded that could be updated |
| **Security reviewer** | none recorded in the original |
| **Threat model** | none |
| **Risk assessment** | none |
| **Security requirements specification** | none; the requirements are stated in the table below |
| **Standard assessment** | none recorded in the original |

**Applicable security requirements** †

| # | Requirement | Applies to | Acceptance criterion | Test case |
|---|---|---|---|---|
| SR1 | The token's secret is shown once and never stored or logged; only its SHA-256 hash is kept | FR1 | FR1-S1; the database holds the hash and the display prefix only | not named in the original |
| SR2 | A token never grants more than its owner has; a read token cannot write; a destructive action needs the flag | FR1, FR2, FR3 | FR1-S2, FR1-S3 | V3 |
| SR3 | An invalid, revoked or expired token is refused; the request never falls back to the browser session | FR1 | FR1-S4 | V4 |
| SR4 | A token cannot create tokens, change passwords or impersonate a user | FR1, FR3 | FR1-S5, FR3-S2; impersonation is refused by the proxy and again inside the route | not named in the original |
| SR5 | Nothing a client supplies beyond the token reaches the internal call: no cookies, and no hint headers | FR2, FR3 | The internal call carries only the token, the locale, the client address and a marker; hint headers from a client are deleted by the proxy | not named in the original |
| SR6 | Every action through MCP is attributed to the token's owner | FR2 | FR2-S4 | V6 |

The original names test files per phase (section 20), not a test case per requirement; where it names an
acceptance check, the check is given. †

Details, as in the original:

- Token plaintext is shown once and never stored or logged.
- An MCP client's cookies are never forwarded on the loopback call. Only the token, the locale, the client
  address and a marker header are sent.
- Hint headers supplied by a client are deleted by the proxy before it sets its own.
- Impersonation by token is refused twice: by the proxy rule and inside the route.
- F4 and F5 are fixed as part of M1.

### Performance, capacity and scalability

- Rate limits: public tools 30 calls per minute per address, as before; authenticated tools 240 per minute
  per token.
- The tool list is capped by a test: `core` at most 140 tools, the list under 300 KB.
- Scalability: † the design assumes one application instance (A1). With more than one, the internal address
  is set by `INTERNAL_API_BASE_URL` (R6). The original states no target for the number of users or tokens.

### Availability and reliability

† Collected from the constraints, the dispatcher contract and the risks; the original states no uptime target.

- The endpoint is part of the application and is available when the application is.
- An MCP request ends within 60 seconds. The dispatcher's own limit is 55 seconds, so a slow operation ends
  in a tool error that the client can read, not in a cut connection (R3). Cancellation by the client is passed
  through to the route.
- A failed tool call changes nothing that the REST route would not also have changed: the route's own
  transactions apply.

### Usability and accessibility

† Collected from D6, R4 and section 19.

- The users of the tools are AI clients. Curated tools have clear names and compact answers; the tool list is
  kept short by profiles (D7).
- Tool errors are in English unless the client asks otherwise, and always carry the route's raw error in
  structured form (R4).
- The token pages follow the project's QA matrix for user interfaces and are translated into all 31 languages.
  The original states no accessibility target for them.

### Observability

- Token creation and revocation are written to the admin audit log. Every action through MCP goes through the
  route's own audit, attributed to the token's user.
- `lastUsedAt` on the token, written at most once per five minutes.

### Maintainability

† Collected from D2, D5 and the reuse map.

- A route that is added without a decision about MCP fails the build (the completeness test, D5).
- Whether a tool is destructive is computed from the routes it calls, in one function (D2).
- A tool's input schema is the route's own schema, imported, never copied.
- A test checks that the user documentation names every tool.

### Portability

† Collected from decisions 1 and 2 and from A1.

- Any MCP client that speaks Streamable HTTP and can send an `Authorization` header can connect; nothing is
  specific to one client. Clients with a lower tool limit choose a smaller profile.
- The same token works at the REST interface, for programs that do not speak MCP.
- Another deployment layout needs one setting, `INTERNAL_API_BASE_URL`.

### Compliance, safety and licensing

- Licensing: no new dependency.
- Personal data: † a token acts with its owner's rights on the data the owner may already see; nothing new is
  stored about players. The token table holds the owner, a name and the time of last use.
- Safety and regulation: no regulated data beyond what the routes already handle; no control of equipment.

## 19. Project invariants

| Rule (source) | Applies | How covered, or why excluded |
|---|---|---|
| Cover all seven tournament types or justify exclusions (`CLAUDE.md`) | yes | A coverage table per type for generate, results, delete round and type-specific tools; a matrix test asserts it. No tool branches on type except two read tools; a wrong tool for the type returns the route's own 400 |
| State the migration impact (`CLAUDE.md`, `prisma/CLAUDE.md`) | yes | Section 17 |
| Translations for every user-visible string, with a parity test | yes | Authored in German and English, propagated to all 31 languages |
| UI changes carry a QA matrix (`src/components/CLAUDE.md`) | yes | `docs/qa/api-tokens.md` for the token pages |
| Work in a git worktree (`CLAUDE.md`) | yes | Section 22 |

## 20. Work breakdown

### M1. Tokens in the data model and the REST layer

- **Steps:** schema and migration; token library (`token`, `scope`, `verify`, `session`); switch
  `requireAuth()` to the resolver; fix the direct `auth()` call sites (F4); add the missing guard (F5); proxy
  rule and hint headers.
- **Key files:** `prisma/schema.prisma`, `src/lib/api-token/*` (new), `src/lib/auth-helpers.ts`,
  `src/proxy.ts`. Not touched: `src/lib/current-user.ts`, dashboard pages, the navigation bar.
- **Verify:** `npm test` stays green; `curl -H "Authorization: Bearer opk_…" localhost:3000/api/tournaments`.

### M2. Token management

- **Steps:** validation schema; own and admin routes; audit summaries; account page and admin dialog;
  translations; QA matrix.
- **Key files:** `src/lib/validations/api-token.ts`, `src/app/api/me/tokens/*`,
  `src/app/(dashboard)/account/tokens/page.tsx`, `src/components/account/api-tokens-manager.tsx`.
- **Verify:** `e2e/tests/api/api-tokens/{tokens-crud,rest-bearer,admin-tokens}.spec.ts`.

### M3. MCP authentication and dispatcher

- **Steps:** bearer verification for MCP; rate limit by token; `api-client.ts`; the `whoami` tool.
- **Key files:** `src/lib/mcp/auth.ts`, `rate-limit.ts`, `api-client.ts`.
- **Verify:** `e2e/tests/api/mcp/mcp-bearer.spec.ts`.

### M4. Route catalogue and tool infrastructure

- **Steps:** the two new REST routes; lift inline schemas into `src/lib/validations/`; shared tool helpers;
  classify all routes; the generic tools; the completeness test.
- **Key files:** `src/lib/mcp/{types,context,result,http,trim,api-catalog}.ts`, `tools/escape-hatch.ts`.
- **Verify:** `api-catalog-completeness.test.ts`.

### M5. The curated tools

- **Steps:** one module per area, in the order public, tournaments, players, rounds, settings, teams, stages,
  operations, exports, events, rating lists, me, admin, broadcast, images.
- **Key files:** `src/lib/mcp/tools/*.ts`, one test file each.
- **Verify:** module tests; `rounds.matrix.test.ts`; `registry.test.ts`.

### M6. Profiles, end-to-end test, documentation

- **Steps:** registry and profiles; resources and prompts; rewrite the route file; end-to-end specification;
  rewrite `docs/mcp-endpoint.md` with a generated tool table; update the route skill, `CODEMAP.md` and
  `.env.example`.
- **Verify:** `e2e/tests/api/mcp/mcp-server.spec.ts`; the test that the documentation names every tool.

## 21. Test strategy and acceptance

**Tests**

- Unit: the token library, each tool module against a recording mock of the dispatcher, the registry
  invariants, the catalogue completeness, the seven-type matrix, translation parity.
- API end to end (Playwright): token create, use and revoke; MCP with a token; a full MCP session.
- Manual: a real AI client against a local server.

**Acceptance checklist**

| # | Check | Pass condition | Covers |
|---|---|---|---|
| V1 | Swiss flow through MCP | create → bulk add players → generate → read round → enter results → standings, in one session | G1, FR2-S1 |
| V2 | Swiss team flow through MCP | the same with board results | G2, FR2-S2 |
| V3 | Destructive refusal | a token without the flag is refused on a destructive tool | G3, FR1-S3, SR2 |
| V4 | Revocation | after revoking, the same token returns 401 | G3, FR1-S4, SR3 |
| V5 | Completeness | the completeness test passes; adding an unclassified route makes it fail | G4, FR3-S3 |
| V6 | Attribution | the audit log names the user for actions taken through MCP | G5, FR2-S4, SR6 |
| V7 | Profiles | `?profile=lean` lists the smaller set; the size test passes | R1, FR2-S5 |
| V8 | Build health | `npm test`, `npm run test:e2e:api`, `npm run lint`, `npm run build` | all |
| V9 † | Token management | the API specifications for token create, use and admin revoke pass (exit gate of M2) | FR1-S1, FR1-S7 |

Not covered by a check of their own: † FR1-S2, FR1-S5, FR1-S6, FR2-S3, FR3-S1, FR3-S2, SR1, SR4 and SR5. The
original has tests for these areas but names no check for them. A plan written in this template adds one row
for each; the architect's checklist in `GUIDE.md` section 6 finds exactly this gap.

**End-to-end procedure**

1. Create a read-write token with the destructive flag on `/account/tokens`.
2. Configure Claude Desktop with `{"url": "http://localhost:3000/api/mcp", "headers": {"Authorization":
   "Bearer opk_…"}}`.
3. Run the `run_next_round` prompt on a seeded Swiss tournament. Expected: a new round is generated.
4. Open the audit log. Expected: the actions appear under the token's user.
5. Revoke the token and call any tool. Expected: 401.

## 22. Execution instructions

- **Working mode:** one git worktree; sequential pull requests, one per step of the original implementation
  order; tests with each module.
- **Who does what:** the infrastructure of M4 is built first by one agent; the tool modules of M5 are written
  by parallel agents against the names fixed in the catalogue. The original plan carries "implementation
  notes" per part, written by the earlier agents for the later ones.
- **Reading order for a fresh session:** † this plan, then `src/app/api/CLAUDE.md`, then
  `.claude/skills/add-api-route/SKILL.md`.
- **Human-only steps:** none stated in the original. †
- **Stop and ask when:** a route's MCP fate is unclear (offer, exclude, or escape hatch only).

---

# Part III: Record

## 23. Change history

†

| Date | Change | By |
|---|---|---|
| 2026-11-07 | First version, written after the decisions of section 4 were taken | Fable 5.1, for the user |

The original records no change between the first version and approval. Its open questions were resolved
before it was written down (section 10).

## 24. Amendments

None recorded as amendments. The original appended implementation notes per part while the work ran; the
deviations they contain are collected in section 25.

## 25. Outcome

- **Final state:** 178 tools in 16 groups in the `full` profile; `core` 147 (about 120 KB tool list), `lean`
  85 (about 72 KB). By tier: public 26, player 9, read 38, write 72, destructive 18, admin 8, super-admin 7.
  The route catalogue holds 219 method-and-path pairs, 22 of them destructive, 28 reachable only through the
  generic tools; 49 exclusion rows. 7 resources, 5 prompts. 27 end-to-end tests.
- **Goals:** G1 to G5 met; each is covered by a passing test named in section 21.
- **Deviations from the plan:**
  - The route file is `src/app/api/mcp/route.ts`, not `api/mcp/[transport]/route.ts`. With the configured base
    path the handler only answers the exact path, so every MCP request had returned 404, also before this
    work. Found by the first live end-to-end run.
  - Profile caps are `lean` ≤ 100 and `core` ≤ 155, not 90 and 140; the catalogue came out at 85, 147 and 178
    tools instead of about 75, 130 and 175.
  - 24 public tools, not 25: tournament registration is not offered.
  - Read-only admin tools accept a read-scope admin token; the tier ladder as designed would have required
    read-write.
  - The registration loop lives in `src/lib/mcp/server.ts` so it can be tested through the SDK.
  - Token transactions use a 15-second timeout; the 5-second default expired under load in the test run.
  - A defect found and fixed on the way: optional fields with defaults were filled in on every call, so any
    tournament update set a draft tournament to published. A test now lists every key that parsing fills in.
- **Not done, and where it is tracked:** OAuth for MCP clients (non-goal; no ticket in the original).
- **Known issues found on the way, outside this work:**
  - Deleting a team tournament with generated rounds returns 500 because of a restricting foreign key.
  - Twelve read routes use the write guard, so read-only arbiters get 403 where the catalogue says `read`.
  - The site header overflows for admin users between about 768 and 1550 pixels wide.

---

## Glossary

| Term | Meaning |
|---|---|
| MCP | Model Context Protocol: the way an AI client calls tools offered by a server |
| Tool | One named operation an AI client can call, with typed inputs |
| Token | A personal secret that lets a program act as its owner, with limits |
| Tier | The level of rights a tool needs: public, player, read, write, destructive, admin, super-admin |
| Profile | A selection of tools offered to a client: lean, core or full |
| Loopback | A network call from the application to itself |
| Escape hatch | The two generic tools that can call any allowed API route |
| Arbiter | The person who runs a chess tournament |
| D1…, G1…, R1…, V1…, M1…, F1…, A1… | Design decisions, goals, risks, acceptance checks, phases, verified facts, assumptions |
| DP1…, FR1…, FR1-S1…, SR1… | Dependencies, features, the scenarios of a feature, security requirements |

## References

†

1. The source plan: `openpairing2/docs/plans/mcp-full-surface.md`, in its state of 2026-11-07, the day it was implemented.
2. `docs/mcp-endpoint.md` in the same repository: the user documentation that the work rewrote.
