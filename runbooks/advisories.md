# Runbook: advisories

Publishing a `CAMP-YYYY-NNNN` advisory: a security advisory for a plugin
the registry lists, a security advisory for a plugin it does not list,
or the withdrawal of a release. An advisory is a YAML record in
camp-index `advisories/` (RFC §5.3, DESIGN.md D14 and D32). What a
reporter is told is in camp-index `SECURITY.md`. This is the registry's
side.

## What an advisory does

- It gets a page at `/advisories/<id>.html` and is listed at
  `/advisories/` and on the plugin's page.
- It goes into `security-advisories.json`. tool_camp reads that file and
  warns every site that has an affected version installed, wherever the
  site got the plugin. The kind of the advisory never decides who is
  warned.
- `composer audit` reports it for a package the registry serves. It does
  not see an advisory for a plugin that is not in `packages.json`: one
  below Tier 2, one the registry does not list, or one whose every
  version is revoked.
- With `revoke: true`, the affected versions leave `packages.json`,
  `plugins.json`, the artifact tree and the signed targets at the next
  publish. The archive keeps the artifacts and the ledger is not edited.

## Intake

Reports arrive through private vulnerability reporting on camp-index.
Each one is a draft GitHub security advisory (GHSA), visible to
organization owners, repository admins, security managers and
collaborators added to that advisory. It is not an issue and does not
appear in issue search. List them with
`gh api repos/camp-registry/camp-index/security-advisories`.

The GHSA is the private workspace for the report and is never published.
The public record is the CAMP advisory. Publishing the GHSA would name
camp-index itself as the vulnerable repository.

A withdrawal usually arrives another way: a maintainer asks in an issue
to have a release withdrawn, or the registry finds a defective release
record itself.

## Before drafting

For every advisory:

- The component is exact. Copy it from the index entry, or from the
  plugin's `version.php` for a plugin the registry does not list.
- The range is written against release strings as the plugin declares
  them (the first word of `$plugin->release`), in the plugin's own
  spelling: `=v5.2-r1`, not Composer's `=v5.2-patch1`. The feed rewrites
  the range for Composer and also publishes it as written.
- A reporter is credited only with their consent.

A security advisory for a listed plugin:

- Read the fix in the diff between the affected tag and the fixed tag. A
  release note or a commit message is a claim, not evidence.
- The fixed release is in the ledger before the advisory is published,
  so that `fixed-in` names a version a site can install.
- Ask the maintainer whether the affected versions should be revoked.
- When the maintainer does not answer or declines to fix, the advisory
  may be published without a fix once the embargo has run out (90 days
  by default, RFC §5.2). That decision is the lead's.

A security advisory for a plugin the registry does not list:

- It is published on one of two grounds, and the description says which.
  1. The maintainer or vendor has published the fix or the problem
     themselves. `references` cites it.
  2. A member of the security team has confirmed the report in the code
     of a copy they fetched themselves from where the plugin is
     distributed. The description names the release and the
     `$plugin->version` that was read.
- A report alone is never enough. For a plugin whose code the team
  cannot obtain, only the first ground applies.
- Try to reach the maintainer through whatever contact exists (the
  source repository, the Marketplace page, the vendor's site) and keep
  the RFC §5.2 embargo, unless the report is already public.
- The record says `unlisted: true`, names in `references` where the
  plugin is distributed and what the advisory rests on, and cannot set
  `revoke`. Validation enforces all three.
- Give the affected `$plugin->version` numbers in the description where
  they are known. The feed has no ledger numbers for such a plugin, so
  sites are matched by release string alone.

A withdrawal:

- `kind: withdrawal`. It always revokes.
- The description says why the release is withdrawn, what a site that
  installed it has, and what to do.
- `fixed-in` names the version that supersedes it, when there is one. A
  withdrawn version name is retired, so the replacement is a new
  version.
- The title says that this is a withdrawal and not a security issue.
  `composer audit` prints the title under the heading "security
  vulnerability advisory" and shows nothing else that could say so.
- `severity` says how urgent it is to move off the release: `low` unless
  the defect itself does harm.

## Procedure

1. Scaffold the record in a current clone of camp-index main. The id is
   the next free number of the year.

   ```
   camp advisory INDEX <component> --severity <level> \
     --affected '<range>' --fixed-in <version> --title '<one line>'
   ```

   Add `--revoke` when that was agreed, `--kind withdrawal` for a
   withdrawal, `--unlisted` for a plugin the registry does not list.
2. Write the description. Fill in `timeline`, `credits`, `references`
   and `cve` as they apply.
3. Validate it.

   ```
   camp validate-advisory INDEX/advisories/<id>.yml --index-dir INDEX
   ```

   A component that is missing from the index fails unless the record
   says `unlisted: true`. Read the "did you mean" before setting it: a
   mistyped component looks exactly like an unlisted plugin, and its
   advisory would warn no one.
4. Check what the range covers. Generate the feed locally and read the
   advisory's `camp` object.

   ```
   camp composer INDEX https://camp-registry.org /tmp/feed/packages.json
   ```

   In `/tmp/feed/security-advisories.json`, `affected-moodle-versions`
   lists the ledger releases inside the range and `fixed-moodle-version`
   is the fixed release. A number that is missing, or one that should
   not be there, means the range or `fixed-in` does not say what was
   meant.
5. Show the lead the record. On the go, commit it as the registry and
   push main. A push that touches `advisories/` starts a publish, and a
   new publish cancels one that is running, so do not push on top of a
   publish in progress or during the nightly enrich.
6. When the publish is done, read the live page
   (`https://camp-registry.org/advisories/<id>.html`) and the record in
   `https://camp-registry.org/security-advisories.json`.
7. Close the GHSA without publishing it.

   ```
   gh api -X PATCH \
     repos/camp-registry/camp-index/security-advisories/<ghsa-id> \
     -f state=closed
   ```

   A comment cannot be posted to a GHSA through the API. The lead sends
   the reporter or the maintainer a note with the link to the advisory.

## Changing a published advisory

The id and the address of the page never change. Later facts go into the
same record: the full details after disclosure, the credit, a CVE, the
timeline.

When a plugin that has an `unlisted` advisory is later listed, the feed
moves the advisory to the maintainer's package name by itself, and the
page links to the plugin. The marker in the record is then wrong. Remove
it the next time the record is edited; validation asks for that.

## Escalates to the registry lead

- Every publication. Nothing in `advisories/` is pushed without the
  lead's go.
- Publishing without the maintainer's agreement, or before a fix exists.
- Any advisory for a plugin the registry does not list.
- Whether to revoke, when the maintainer and the security team disagree.
- A severity the maintainer disputes.
- Delisting a plugin because of an advisory.
