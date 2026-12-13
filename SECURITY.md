# Security policy

This policy covers every repository of the [questkeep](https://github.com/questkeep)
organization: the Questkeep app (with `qk`, the plugin host and the updater), the plugins published
here, and the shared tooling (`changeset`, `workflows`).

## Reporting a vulnerability

**Please don't open a public issue, discussion or pull request for a security problem.**

Report it privately on GitHub instead: open the **Security** tab of the affected repository and
choose **Report a vulnerability**. If that repository has no such button, or you aren't sure which
one is affected, report it on [questkeep/questkeep](https://github.com/questkeep/questkeep/security/advisories/new).

Please include:

- what is affected (app, `qk`, a plugin, a workflow) and which version,
- your system (Windows 11, Ubuntu 24.04, …),
- how to reproduce it, and what an attacker could do with it,
- a proof of concept, if you have one.

Leave out real account names, tokens and other personal data; a made-up account is enough.

## What happens next

Questkeep is maintained in spare time. You can expect:

- a first answer within **7 days**,
- an assessment and, for a confirmed problem, a plan for the fix,
- a fixed release and a published advisory that credits you (unless you'd rather not be named).

Please give us a reasonable time to ship a fix before you publish details.

## Supported versions

Only the **latest release** of the app and of each plugin gets security fixes. Installed apps
update themselves; portable copies tell you when a new version is out.

## Scope

In scope, for example:

- a plugin getting more access than its declared permissions (files, network, the library),
- store account tokens or sign-in sessions leaking (to logs, other plugins, other programs),
- `questkeep://` links or command-line arguments running something they shouldn't,
- a way to make the updater install something that the release key didn't sign,
- workflows of this organization exposing secrets or letting pull requests write to a repository.

Out of scope:

- plugins that aren't published by this organization: report those to their authors. If such a
  plugin gets past Questkeep's plugin sandbox or permissions, that **is** a Questkeep problem.
- problems that need an attacker who can already run programs as your user or change Questkeep's
  data folder,
- the stores themselves (Steam, Epic, GOG, …) and their launchers.
