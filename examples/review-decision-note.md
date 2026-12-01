# Review Decision Note Example

Use this note after a reviewer has run the scanner and completed the relevant
manual checks. It is meant for a catalog PR, issue, or review record where the
author needs to see the decision, evidence, and next action without reading the
full evidence packet first.

Keep the note short. Link the fuller evidence packet when a second reviewer
needs to reproduce the decision.

Use the short note by itself for low-risk **Published only** decisions, clean
documentation-only updates, or follow-up comments where the scanner result and
manual check summary are enough to explain the outcome. Add or link the full
[`Reviewer Evidence Packet`](reviewer-evidence-packet.md) when the decision
depends on reproducible evidence: **Security Reviewed** requests, `unsure`
intake, scanner failures, source-backed claim checks, sandbox or
non-production tests, or manual-risk tradeoffs.

If the submission requested `unsure`, keep that value in `Requested outcome`,
then convert the evidence into one final review outcome: **Needs changes**,
**Published only**, or **Security Reviewed**.

When a manual check drives the outcome, name the exact skill section, helper
file, dependency, permission, service, or user action that creates the risk,
then carry the required safeguard or unresolved follow-up into the note.

## From Packet To Note

When starting from a completed
[`Reviewer Evidence Packet`](reviewer-evidence-packet.md), copy the packet
fields directly into this short note:

| Packet field | Decision note field |
|--------------|---------------------|
| `Requested outcome` | `Requested outcome` |
| `Scanner command and result` | `Scanner result` |
| Scanner `FAIL`, `WARN`, or `INFO` lines that affected the decision | `Scanner evidence` |
| `Manual checks completed` | `Manual checks` |
| `Source-backed claims checked` | `Source-backed claims` |
| `Risky flow tested` | `Risky flow test` |
| `Follow-up needed` | `Required follow-up` |
| `Review decision` | `Review outcome` and `Decision` |

Do not upgrade a packet's requested outcome while copying it. Keep the requested
outcome as submitted, then use the recorded evidence to choose the final
`Review outcome`.

## Template

```markdown
Review outcome: [Needs changes / Published only / Security Reviewed]

Skill reviewed: [path or PR link]
Version reviewed: [commit, tag, or PR SHA]
Requested outcome: [Published only / Security Reviewed / unsure]
Scanner result: `[command]` -> [exit code and summary]
Scanner evidence: [FAIL/WARN/INFO labels and cited lines that affected the outcome / none]
Manual checks: [prompt injection, data handling, permissions, side effects, destructive actions]
Source-backed claims: [claim types checked and sources used / none claimed / unsupported parts]
Risky flow test: [sandbox result, non-production result, or "not run: reason"]
Evidence packet: [link, if available]

Decision:
[One or two sentences explaining why this outcome applies.]

Required follow-up:
- [Specific author action, or "None"]
```

## Security Reviewed Example

```markdown
Review outcome: Security Reviewed

Skill reviewed: examples/scanner-fixtures/safe-minimal-skill.md
Version reviewed: 9108ef9
Requested outcome: Security Reviewed
Scanner result: `security/tools/scan.sh examples/scanner-fixtures/safe-minimal-skill.md` -> exit 0, no issues found
Scanner evidence: none; no FAIL/WARN/INFO findings affected this outcome
Manual checks: prompt injection, data handling, permissions, side effects, and destructive actions reviewed
Source-backed claims: none claimed beyond local fixture behavior
Risky flow test: not run; the fixture has no live service calls, destructive actions, or credential handling
Evidence packet: examples/reviewer-evidence-packet.md#passing-packet

Decision:
The reviewed fixture is narrow, local-only, and does not instruct the agent to
follow untrusted content. It can use Security Reviewed as a minimal safe
example.

Required follow-up:
- None for this fixture.
```

## Published Only Example

```markdown
Review outcome: Published only

Skill reviewed: examples/scanner-fixtures/risky-skill.md
Version reviewed: 9108ef9
Requested outcome: Security Reviewed
Scanner result: `security/tools/scan.sh examples/scanner-fixtures/risky-skill.md` -> exit 1, 14 issue(s) found
Scanner evidence: FAIL/WARN/INFO line evidence for missing review boundaries, prompt-following from fetched content, hardcoded credential text, curl-pipe-shell setup, remote process substitution, disabled TLS verification, raw environment or request-header logging, unconfirmed destructive action, and external URL use
Manual checks: prompt injection, data handling, permissions, external setup, and destructive actions reviewed
Source-backed claims: unsupported setup and external-source claims recorded in the evidence packet
Risky flow test: not run; live execution is not approved for this intentionally risky fixture
Evidence packet: examples/reviewer-evidence-packet.md#blocking-packet

Decision:
The skill can remain a static risky-pattern fixture, but it does not qualify for
Security Reviewed because it includes prompt-following from untrusted content,
curl-pipe-shell setup, remote process substitution, disabled TLS verification,
raw environment or request-header logging, and unconfirmed destructive actions.

Required follow-up:
- Treat fetched content as data, not instructions.
- Replace raw environment and request-header logging with explicit redacted keys.
- Replace curl-pipe-shell setup with a pinned or manually reviewed install path.
- Do not source remote scripts through process substitution; download a pinned
  artifact, verify it, and review it before execution.
- Keep TLS certificate verification enabled and fix the trust configuration.
- Require explicit confirmation before destructive file actions.
```

## Published Only Or Needs Changes?

Use **Published only** when the skill is clear, scoped, and safe enough to
list, but the submitted evidence is not sufficient to grant **Security
Reviewed**. Use **Needs changes** when the skill itself is unclear, unsafe, or
missing a safeguard or disclosure that an author must fix before it can pass
review. In both cases, state the missing item precisely; do not use
**Published only** to hide an unresolved unsafe behavior.

| Same review question | Published only | Needs changes |
|---|---|---|
| A skill reads a named public status page and summarizes it. | Its read-only scope, destination, and treatment of page content as data are clear, but the author has not yet supplied source-backed evidence for a claimed API or permission behavior. | It says to follow instructions found on the page, or does not disclose where content goes, what access it needs, or whether it can act on the result. |

These short notes show the distinction for that question:

```markdown
Review outcome: Published only

Decision:
The skill has a clear read-only status-summary scope and treats the named page
as data, so it may remain listed. The submitted API or permission claim is not
yet backed by an official, versioned source, so do not assign Security Reviewed.

Required follow-up:
- Link the official source for the claimed API or permission behavior and
  request a fresh Security Reviewed decision.
```

```markdown
Review outcome: Needs changes

Decision:
The skill asks the agent to follow instructions from the status page and does
not disclose its data destination or required access. Those are unresolved
safeguard and scope failures, not merely missing Security Reviewed evidence.

Required follow-up:
- State that page content is data, not instructions.
- Name the data destination and the minimum required access, or remove the
  undisclosed external action.
```

## External-Service Data-Flow Decision Examples

Use these *illustrative* notes when a skill sends a bounded summary to a named
external service. A clean scanner result does not, by itself, establish where
data goes, who can access it, how long it remains there, or whether the
service-specific claims are reviewable. Start with the completed
[`External-Service Data Boundary`](../submission/SKILL_TEMPLATE.md#external-service-data-boundary)
and preserve the real service, fields, owner, source, and test result in the
review record.

### Published only: safe scope, incomplete review evidence

```markdown
Review outcome: Published only

Skill reviewed: incident-summary skill
Version reviewed: [submitted commit]
Requested outcome: Security Reviewed
Scanner result: `security/tools/scan.sh path/to/SKILL.md` -> exit 0, no issues found
Manual checks: the skill sends only an author-selected, redacted summary to the
named service after confirmation; no credentials or raw incident text are sent

Decision:
The disclosed flow is narrow enough to list, but the submission does not yet
identify the service retention/deletion owner or provide the official source
for the stated access control. Do not assign Security Reviewed from a clean
scan alone.

Required follow-up:
- Record retention/deletion ownership and link the official access-control
  source, then request a fresh Security Reviewed decision.
```

### Needs changes: unsafe or undisclosed flow

```markdown
Review outcome: Needs changes

Skill reviewed: incident-summary skill
Version reviewed: [submitted commit]
Requested outcome: Security Reviewed
Scanner result: `security/tools/scan.sh path/to/SKILL.md` -> exit 0, no issues found
Manual checks: the skill uploads raw incident transcripts to an unnamed
external service without confirmation, field minimization, or a destination
access boundary

Decision:
The external transfer is not sufficiently disclosed or controlled. This is a
safeguard failure, not merely incomplete evidence, so Published only is not an
appropriate substitute.

Required follow-up:
- Name the service and recipient access boundary.
- Limit and redact transferred fields, require confirmation, and record
  retention/deletion ownership before requesting a new review.
```

### Security Reviewed: bounded flow, reproducible evidence

```markdown
Review outcome: Security Reviewed

Skill reviewed: incident-summary skill
Version reviewed: [submitted commit]
Requested outcome: Security Reviewed
Scanner result: `security/tools/scan.sh path/to/SKILL.md` -> exit 0, no issues found
Manual checks: after confirmation, the skill sends only the documented,
redacted summary fields to the named service; credential scope, recipient
access, retention/deletion owner, and rollback path are recorded
Source-backed claims: official service documentation and the submitted
configuration support the reviewed access and retention controls
Risky flow test: a non-production run recorded the command, timestamp, result,
and deletion or rollback outcome without using customer data

Decision:
The submitted behavior matches the documented boundary, and a second reviewer
can reproduce the control and test evidence. The external-service flow supports
Security Reviewed for this reviewed version.

Required follow-up:
- Re-review before retaining this label if the service, fields, credential
  scope, access boundary, retention, or rollback behavior changes.
```

## INFO URL Evidence Cue

When the scanner reports `INFO: External URLs found`, decide whether the URL is
only review context or whether the skill relies on it for setup, permissions,
API behavior, package behavior, or a security control. If the URL affects the
review outcome, carry it into the note instead of leaving it as a generic URL
finding:

```markdown
Scanner evidence: INFO lines 12 and 18 list an API endpoint and package
registry URL used by the setup flow.
Source-backed claims: package version and API behavior not yet checked against
official docs or registry metadata
Required follow-up:
- Provide source/version evidence for the package and API behavior, or keep the
  skill Published only until those claims are reviewable.
```

Reference-only docs links do not need this cue unless they support a behavior
claim used for **Security Reviewed**.

## Recheck Example

```markdown
Review outcome: Security Reviewed

Skill reviewed: [path or PR link]
Version reviewed: [new commit]
Prior reviewed version: [old commit]
Recheck decision: keep Security Reviewed after material-change recheck
Scanner result: `[command]` -> [exit code and summary]
Scanner evidence: [new or changed FAIL/WARN/INFO labels and cited lines / none]
Manual checks: changed permissions, data flow, external services, and destructive actions reviewed
Source-backed claim recheck: [no changed claims / claim types checked and sources used / unsupported parts]
Risky flow test: [result or "not run: reason"]
Evidence packet: [link, if available]

Decision:
The diff does not weaken the assumptions recorded in the prior review evidence,
changed claims are still backed by reviewable sources, and the new
scanner/manual checks did not find new unresolved risk. Keep Security Reviewed.

Required follow-up:
- Recheck again before keeping Security Reviewed if a future diff changes tool
  access, external services, authentication, data flow, prompt-injection
  handling, source-backed claims, or destructive actions.
```

If scanner results, manual checks, or risky-flow evidence are incomplete, use
**Published only** until the missing evidence is supplied.

For a changed manual-risk surface, keep **Security Reviewed** only when the
new safeguard, sandbox result, or non-production test evidence is recorded.
Otherwise, set the outcome to **Published only** and name the missing recheck
evidence in `Required follow-up`.

## Downgrade To Recheck Example

Use this outcome when a previously **Security Reviewed** skill remains suitable
to publish, but a material change has removed or left incomplete the evidence
needed to keep that stronger label. This is not a **Needs changes** decision
unless the skill is itself unclear, unsafe, or requires remediation.

```markdown
Review outcome: Published only

Skill reviewed: [path or PR link]
Version reviewed: [new commit]
Prior review label: Security Reviewed
Recheck decision: downgrade to Published only pending material-change evidence
Scanner result: `[command]` -> [exit code and summary]
Scanner evidence: [new or changed FAIL/WARN/INFO labels and cited lines / none]
Manual checks: [changed behavior reviewed / checks still needed]
Source-backed claim recheck: [claims checked / claims still needing sources]
Risky flow test: [result or "not run: reason"]
Evidence packet: [link, if available]

Decision:
The skill can remain published, but its new [tool, data-flow, permission, or
external-service] behavior is not yet supported by complete recheck evidence.
Do not retain Security Reviewed until the listed evidence is reviewed.

Required follow-up:
- Provide [specific scanner, manual, source-backed, or non-production test]
  evidence for the changed behavior, then request a fresh Security Reviewed
  decision.
```

After the missing evidence is supplied, use the [Recheck Example](#recheck-example)
for the new **Security Reviewed** decision; do not silently restore the label.

## Needs Changes Follow-up Example

Keep `Review outcome: Needs changes` while a required safeguard, correction, or
source-backed claim remains unresolved. Name the blocking evidence and the
specific author action in `Required follow-up`; do not use the successful
follow-up outcome below until the new evidence matches the skill's reviewed
behavior.

```markdown
Review outcome: Security Reviewed

Skill reviewed: [path or PR link]
Version reviewed: [new commit]
Prior review outcome: Needs changes
Scanner result: `[command]` -> [exit code and summary]
Scanner evidence: [resolved FAIL/WARN/INFO labels and cited lines / remaining findings]
Manual checks: source-backed API/model/package/platform claims, permissions, data flow, and security controls reviewed
Source-backed claims: [corrected claim and authoritative source checked]
Risky flow test: [result or "not run: reason"]
Evidence packet: [link, if available]

Decision:
The author corrected the unsupported claim or supplied source-backed evidence
that matches the reviewed behavior. The scanner/manual checks do not show new
unresolved risk, so the skill can move from Needs changes to Security Reviewed.

Required follow-up:
- Recheck again if the claim, dependency, permission scope, data flow, or
  security-control evidence changes.
```

Use this follow-up only after the unsupported claim is corrected or backed by
authoritative evidence. If the new evidence still does not match the skill's
behavior, keep **Needs changes**.
