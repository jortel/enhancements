---
title: custom-discovery-rules
authors:
  - "@jortel"
reviewers:
  - TBD
approvers:
  - TBD
creation-date: 2026-11-03
last-updated: 2026-12-07
status: provisional
see-also:
  - "/enhancements/custom-migration-targets/README.md"
  - "/enhancements/centralized-configuration-management/README.md"
  - "/enhancements/dependency-archetype-criteria/README.md"
---

# Discovery Configuration

Discovery annotates applications with tags, and those tags are what Archetype
criteria match on. It is the product's most consequential automatic behavior and
its least visible one: a user cannot see what discovery consists of and cannot
change what it recognizes. This enhancement makes discovery visible and its rules
configurable.

## Release Signoff Checklist

- [ ] Enhancement is `implementable`
- [ ] Design details are appropriately documented from clear requirements
- [ ] Test plan is defined
- [ ] User-facing documentation is created

## Summary

Two capabilities.

1. **Discovery is made of named discoverers, and the user can see them.** The
   product defines them — today `lang-discovery` and `tech-discovery` — and each
   has a detail page describing what it inspects and what it produces.

2. **Technology discovery's rules are configurable.** Discovery rulesets are
   created, updated, and deleted by an architect. A ruleset is defined by either
   uploaded rule files or a reference to a source repository. Each ruleset is
   enabled or disabled; the enabled ones are included in technology discovery.

The second capability is specific to `tech-discovery` and constitutes its detail
page. `lang-discovery` runs no rules, so its detail page is description alone.

Layout, controls, and wording are UXD's and out of scope here.

## Motivation

Discovery tags an application from two independent sources. Language discovery
inspects the repository directly and reports what it recognizes — `Language=Java`,
`Framework=Spring Boot`, `Tooling=Maven`. Technology discovery runs rules and tags
from whatever they match. Both land on the application as ordinary tags, and
Archetype criteria are defined on top of them.

Neither is visible, and which rules technology discovery runs is decided by
configuration installed with the operator. Three consequences.

**Users cannot see what discovery is.** No page names the discoverers, says what
each inspects, or says what tags each can produce. An application acquires tags
from a process the product never explains.

**Users cannot extend what discovery recognizes.** Organizations have internal
frameworks, internal variants of frameworks the product detects, and conventions
worth classifying on. None of it is reachable, so classification for those
applications is manual and the Archetype automation built on discovery tags does
not reach them.

**Users cannot narrow what technology discovery does.** The rule selection is
fixed.

Rules are already a first-class thing a user can supply: custom migration targets
accept uploaded rule files or a repository reference, and analysis profiles do the
same. Discovery is the one place rules matter where the user cannot reach.

### Goals

- A user can see which discoverers exist, what each inspects, and what each
  produces.
- An architect can create, update, and delete discovery rulesets.
- A ruleset carries rules as uploaded YAML files or as a reference to a source
  repository, with credentials where the repository needs them.
- An architect can enable and disable rulesets to control what technology
  discovery runs.
- Shipped behavior continues untouched for anyone who configures nothing.

### Non-Goals

- Detailed UX design.
- **User-defined discoverers.** The set is defined by the product. A user extends
  `tech-discovery` by supplying rules to it; they do not register a discoverer.
  Each discoverer is a distinct implementation with its own inputs and output, not
  an instance of a generic extension point.
- Authoring rules in the UI. Rules are written as YAML and uploaded, or fetched
  from a repository.
- Editing the content of shipped rules.
- Enabling and disabling individual rules within a ruleset.
- Configuring when discovery runs.
- A CLI surface.

## Proposal

### Background

**Discovery is triggered, not launched.** The hub submits discovery tasks when an
application is created or updated, and when an identity it depends on changes.
There is no manual launch.

**Discovery runs for an application only if it has a repository.** The trigger
returns early otherwise.

**The discoverers are already distinct and already labeled.** The installed task
definition distinguishes the technology-discovery kind by label, so the hub can
already tell one discoverer from another.

**Rules are chosen by label.** The add-on asks the hub for the available rulesets
and keeps those matching the task's label selector; the analyzer then applies the
same selector to the rule files themselves. This enhancement does not change the
selector language or how labels work.

**Rules can also be supplied directly.** A custom migration target carries a
ruleset of its own — uploaded files or a repository with credentials — and rules
supplied that way run without being selected, because the add-on marks them
always-included. Analysis profiles carry rules the same way.

Tags produced take the form `Category=Value`; the tagger creates the category and
tag if absent and replaces the application's tags for the `tech-discovery`
source, separate from the one language discovery writes under. Archetype matching
then proceeds normally.

### Discoverers

The configuration enumerates the discoverers the product defines:

| Discoverer | Inspects | Produces |
| --- | --- | --- |
| `lang-discovery` | The application's repository, directly | Language, framework, and tooling tags |
| `tech-discovery` | The application's repository, by running rules | Tags matched by the rules that run |

Each has a detail page saying what it inspects and what kind of tags it produces.
For `tech-discovery` the page also lists the rulesets and their enabled state. A
user who wonders why an application carries a tag, or does not, starts here rather
than in the product documentation.

Naming them is part of the requirement. Today "discovery" is one undifferentiated
thing from the user's side, which is why the gap between "my Java tags are wrong"
and "the rule producing that tag is in this ruleset" is unbridgeable from inside
the product.

### Discovery rulesets

A discovery ruleset is a user-managed entity with a name, a description, and
rules. An architect creates, updates, and deletes them.

A ruleset is defined one of two ways, chosen when it is created:

- **Uploaded rules.** YAML rule files uploaded to the ruleset.
- **A repository reference.** A source repository the hub fetches on each run,
  with optional credentials. Rules stay current without anyone re-uploading.

The choice between them is fixed for the life of the ruleset; moving rules from
uploaded files to a repository means deleting the ruleset and creating another.

A ruleset defined by uploaded rules manages its rule files individually, and all
three operations are supported:

| Operation | How |
| --- | --- |
| **Add** a rule | Upload a file the ruleset does not already have |
| **Replace** a rule | Re-upload the file, overwriting the version held |
| **Delete** a rule | Remove the file from the ruleset |

Each operation affects only the file it names; the rest of the ruleset is
undisturbed. An upload is not a replacement of the whole set.

Each ruleset is **enabled** or **disabled**. Enabled rulesets are included in
technology discovery; disabled ones are not. Enabling and disabling is the control
over what technology discovery runs.

The shipped discovery rules are a ruleset, enabled by default. It is enabled and
disabled like any other, and is not editable or deletable — the same treatment
shipped migration targets receive. An installation where nobody configures
anything runs exactly the rules it runs now.

Contributing a rule and having it participate are close to one act: an architect
creates a ruleset, supplies rules to it, and enables it.

The configuration is global, matching the trigger and the task definition, which
are not parameterized per application. Scoping it more narrowly — per archetype,
for instance — is beyond this proposal, but the design must leave room to revisit
it.

A discoverer that runs with no enabled rulesets produces no tags. That is a valid
configuration.

### Discovery rules are ordinary rules

Rule manifests are identical for analysis and discovery: same syntax, same schema,
same validation. What makes a rule useful to discovery is what it *does* — it
produces a tag, which the tagger applies to the application — not anything about
its form. An architect contributing a discovery rule has nothing new to learn and
the product needs no second validation path.

Two consequences the design accepts rather than fixes. A ruleset's purpose cannot
be inferred from its contents, so whatever marks a ruleset as a discovery ruleset
is a property declared by whoever creates it. And a rule that produces no tag is
accepted, runs, and does nothing.

### What this does not change

Rules are authored as YAML by hand, outside the product. The label selector
language, the order rules run in, and how a rule produces a tag are untouched.
Shipped rules keep running and are not editable. When discovery runs is unchanged.
Language discovery's behavior is unchanged. Archetype matching proceeds exactly as
it does now, from tags it cannot distinguish by origin.

Changing the configuration does not reclassify applications already discovered.
They are reclassified when discovery next runs for them.

### User Stories

#### Seeing what discovery does

An application has acquired a tag its owner does not recognize. They open
discovery configuration, see two discoverers, and open `tech-discovery`. The page
says it runs rules against the repository and lists the enabled rulesets.

#### Registering a rule for an internal framework

An architect has written `acme-platform.yaml`, a rule detecting their in-house
service framework and emitting `Internal Framework=Acme Platform`. They create a
discovery ruleset, upload the file, and enable it. Applications discovered from
then on carry the tag, and an Archetype with that criteria tag picks them up. When
the rule needs correcting, they upload a new version of the file in place.

#### Rules maintained in a repository

The organization keeps its discovery rules in a git repository, released like any
other code. The architect creates a ruleset referencing it, with credentials,
rather than uploading files; discovery fetches the current rules on each run.

#### Replacing the shipped classification

An organization has curated its own discovery rules and finds the shipped
classification noise. The architect enables their ruleset and disables the shipped
one.

## Design Details

This section is deliberately thin. The capabilities above are the requirement;
what follows is the expected shape, recorded so reviewers can judge feasibility
and expected to be replaced by a concrete design before this enhancement is
`implementable`.

### Candidate shape

The hub already models a ruleset carrying either rule files or a repository with
an identity for credentials, and the add-on already fetches rule files, clones a
rule repository, resolves credentials, and marks directly-supplied rules
always-included. The rules reach the analyzer by a path that exists.

What the ruleset needs:

- **A discriminator.** Rulesets serve analysis today, and a discovery ruleset must
  not be applied during analysis nor an analysis ruleset during discovery. A field
  on the entity, defaulting to the analysis meaning so existing rows are
  untouched. It has to be declared rather than derived: the manifests are
  identical, so nothing
  in a ruleset's contents reveals what it is for. Deriving it from labels should
  also be rejected — it makes purpose depend on a field edited for another reason,
  so a label change silently removes a ruleset from discovery.
- **An enabled state.** Whether the ruleset participates in discovery. Where this
  lives is the one choice that constrains the future scoping noted above: a
  boolean on the ruleset is the simplest model and the hardest to narrow later,
  while holding the set of enabled rulesets in the discovery configuration makes
  a narrower scope an additional configuration rather than a schema change.
- **Seeded-versus-user-created handling.** The shipped ruleset is enabled and
  disabled but not edited or deleted, and must survive upgrade. Seeding keyed on
  UUID, as targets already do, handles renames and name collisions.
- **Rule-level editing.** An uploaded-rules ruleset addresses its rule files
  individually, so add, replace-by-re-upload, and delete each act on one file.
  An upload is not a replacement of the whole set, which is what the custom-target
  form does today.

The UI is a discoverer list, a detail page for `tech-discovery`, ruleset CRUD, and
an enable control. The upload and repository-reference forms exist on the
custom-target form and should behave the same way.

### RBAC

Configuring discovery is an architect's act and affects every application in the
portfolio. The configuration should be readable by every role that reads the rest
of the portfolio and writable by architect and admin, matching how analysis
profiles are already granted. The UI needs a write gate equivalent to the one it
applies to custom targets: configuration hidden or read-only without it.

The visibility parts of the detail page are readable by anyone who can read
applications, since their purpose is explaining tags that are already visible.

### Test Plan

**Hub.** Rulesets round-trip through the API and survive upgrade. Defaults
reproduce present behavior for an installation that configures nothing.
Permissions are enforced per role.

**Ruleset CRUD.** Create, update, and delete a discovery ruleset. A ruleset
carrying uploaded rules and one carrying a repository reference each produce tags.
Deleting one removes it from discovery.

**Rule-level editing.** Within an uploaded-rules ruleset holding several files:
adding a file makes its tags appear, re-uploading a file changes what that rule
produces, and deleting a file stops its tags. After each, the tags produced by
the ruleset's other rules are unchanged.

**Enable and disable.** The shipped ruleset alone reproduces today's tags. Shipped
plus a custom ruleset produces both sets. A custom ruleset alone, with the shipped
one disabled, produces exactly the custom tags and none of the shipped ones. With
no rulesets enabled, discovery runs and produces no tags.

**The shipped ruleset.** Present after a fresh install and after an upgrade from a
version predating this work, enabled by default, and not editable or deletable.
Disabling and re-enabling restores the shipped classification.

**Scoping.** A discovery ruleset is not applied during analysis, and an analysis
ruleset is not applied during discovery.

**Rules that produce no tags.** A ruleset carrying a rule with an analysis action
rather than a tag action is accepted on upload and runs without error, and the
application acquires no tag from it.

**Applications without a repository.** Never discovered, and not reported as a
failure.

**Visibility.** The detail page reports the discoverer's rulesets and their
enabled state, and reflects a configuration change.

**UI.** Rulesets can be created, edited, enabled, disabled, and deleted; uploads
and repository references behave as they do on the custom-target form; write
affordances are absent without permission.

**End-to-end.** Supply a single rule file emitting a novel `Category=Value` tag,
create an application whose repository trips the rule, and assert that discovery
tags it, that the category and tag were created, and that an Archetype with that
criteria tag picks the application up. Repeat with the rule in a source repository
to cover the other shape.

### Upgrade / Downgrade Strategy

Nothing changes for an installation that configures nothing: the shipped ruleset
is enabled and reproduces the rule selection the operator installs today.

The hub, add-on, and UI land together. An older add-on against a newer hub ignores
the ruleset configuration and runs discovery as it always did — a quiet failure
mode in a separately released component, and one the design should make noisy.

Downgrade loses the configuration and returns discovery to its installed default.

## Open Questions

> 1. **Whether `lang-discovery` has enough of a detail page to justify one.** It
>    has a description and no configuration. If it does not, the discoverer model
>    is less symmetric than presented here.
