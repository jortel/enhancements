---
title: tech-discovery-dependencies
authors:
  - "@jortel"
reviewers:
  - TBD
approvers:
  - TBD
creation-date: 2026-11-18
last-updated: 2026-12-04
status: provisional
see-also:
  - "/enhancements/dependency-archetype-criteria/README.md"
---

# Dependency Reporting from Tech-Discovery

Tech-discovery is the cheap pass that tags an application during onboarding. It runs the
analyzer in source-only mode, applies tags, and returns without creating a report.

This enhancement makes it resolve dependencies and report them into a new
application-scoped hub model, distinct from `Analysis`. Analysis mode writes the same
model, so an application has one current dependency set however it was produced.

## Release Signoff Checklist

- [ ] Enhancement is `implementable`
- [ ] Design details are appropriately documented from clear requirements
- [ ] Test plan is defined
- [ ] Transitive closure in source-only mode confirmed
- [ ] Model named and its API settled
- [ ] User-facing documentation is created

## Summary

Two behaviors in `konveyor/tackle2-addon-analyzer` suppress dependency data in discovery
mode: it does not resolve dependencies, and it finishes at tagging without reporting.
Both change.

The hub gains a model associated with the application, carrying the source commit hash and
a list of `TechDependency`. Both addon modes write it: discovery mode reports into it
instead of finishing at tagging, and analysis mode updates it in addition to reporting
dependencies in its analysis as it does today.

The model is deliberately not an `Analysis`. What an application depends on at a commit is
a fact about the application, independent of whether rules were ever evaluated against it,
and the two should not share a lifecycle. Writing it from both modes means a consumer
reads one place and gets the most recent resolution, rather than choosing between an
analysis and a discovery run. The hub change is the substance of this proposal; the addon
change is small.

## Motivation

Dependency data is produced only by a full analysis, which is not routinely run across a
whole portfolio, so for most applications there is none. That is the binding constraint on
anything built over dependencies.
[Dependency-Based Archetype Criteria](../dependency-archetype-criteria/README.md) is the
immediate consumer: dependency criteria would match nothing for an application that has
been onboarded but not analyzed, which is the common state during onboarding and precisely
when automatic classification is most valuable.

Tech-discovery already runs broadly and already runs the analyzer, and the dependency
information is present in the provider output and discarded. A secondary benefit is that
dependencies become as current as the last tech-discovery rather than the last full
analysis, and the commit hash makes that currency explicit rather than inferred from a
timestamp.

### Goals

- Resolve dependencies in discovery mode and report them against the application.
- Add a hub model for them that is independent of `Analysis`.
- Have both addon modes write it, so there is one current set per application.
- Leave analysis insights, archiving, and effort untouched.

### Non-Goals

- **Changing what an analysis reports.** Analysis mode continues to report dependencies in
  its analysis exactly as it does today; writing the new model is additive.
- **The exact ER model.** Naming, cardinality, and the API shape are implementation
  details, settled during implementation and not fixed here.
- **Migrating existing analyses into the model.** See
  [Upgrade / Downgrade Strategy](#upgrade--downgrade-strategy).
- **Reporting insights from discovery mode.** The addon does not evaluate rules there.
- **What invokes tech-discovery.** The addon reports for the run it is given; triggering is
  hub and UI behavior.
- **Per-profile control of dependency collection.** Discovery mode arrives through task
  data rather than profile settings.

## Proposal

### User Stories

#### TDD001

*As an Architect, I want dependencies reported for applications that have been onboarded
but not analyzed, so that features built on dependency data work across the portfolio
rather than on the analyzed subset of it.*

#### TDD002

*As an Architect, I want an application's dependency list refreshed by tech-discovery, so
that keeping it current does not require a full analysis, and without disturbing the
analysis it already has.*

#### TDD003

*As a developer building on dependency data, I want one place to read an application's
current dependencies, so that I do not have to know which kind of run produced them.*

### The Change

**Hub.** A new model associated with the application, holding the commit hash the
dependencies were resolved from and a list of `TechDependency`. Replaced wholesale on
each report. Deleted with the application. Not an `Analysis`: it is not selected as the
current analysis, is not archived when one is created, and contributes nothing to
`Application.effort`.

**Addon.** Both modes resolve dependencies and post them to the new endpoint:

| | discovery mode *(changes)* | analysis mode *(additive)* |
|---|---|---|
| resolve dependencies | now resolved, was skipped | unchanged |
| the analysis | none sent | unchanged — dependencies, insights, metadata |
| the new model | written | written |
| tagging | unchanged | n/a |

Whichever ran most recently owns the current set. That is the intent: a full analysis
leaves its own authoritative copy on the `Analysis` and a later tech-discovery refreshes
the current set at a newer commit, while a full analysis after a tech-discovery brings
the current set back in line with it.

The commit hash records what was resolved, lets a consumer judge whether the list matches
the current source, and allows a later run to skip re-resolution when the commit has not
moved.

### The Current Set and the Analysis Copy

The dependencies on an `Analysis` do not go away, and nothing that reads them today
changes behavior. They remain the snapshot belonging to that analysis — the set the
insights were derived against — and are archived with it. The new model is the
application's current set, independent of analysis lifecycle, and is what new consumers
should read. [Dependency-Based Archetype Criteria](../dependency-archetype-criteria/README.md)
reads only the new model.

The two can disagree, because the current set may have been refreshed at a later commit
than the latest analysis. The commit hash is what distinguishes them.

### Security, Risks, and Mitigations

Dependency resolution reaches the network for ecosystems that resolve against a remote
index, which discovery mode does not do today, so proxy and credential behavior needs
confirming on this path. Failure is bounded: dependency reporting can fail without failing
the task, so tagging still succeeds in a restricted-network environment. Resolution also
makes tech-discovery slower.

## Design Details

### To Confirm During Implementation

**Whether dependency resolution returns a complete transitive closure in source-only
mode.** Full analysis mode is selected only when dependencies are requested. If the
closure is incomplete, the discovery set is quietly partial and the direct/transitive
distinction is unreliable; the options are to enable full mode, spending the time
tech-discovery exists to avoid, or to mark the set partial so consumers can weigh it.
It also decides whether last-writer-wins is right: if discovery-mode resolution is
weaker, a tech-discovery would downgrade a current set a full analysis had just written.
The analysis keeps its own copy either way, so nothing is lost, but the current set would
be worth less than what is on hand. Resolving this is a prerequisite for `implementable`.

**Applications without source** already no-op in the addon. That path continues to return
without reporting, rather than reporting an empty set that would erase a previous one.

### Test Plan

| area | cases |
|---|---|
| discovery mode | a tech-discovery writes the current set with the commit hash and sends no analysis; tagging is unchanged |
| analysis mode | a full analysis reports dependencies, insights, and metadata exactly as it does today, and also writes the current set |
| independence | a tech-discovery after a full analysis leaves the analysis current, with its insights, dependencies, and effort intact |
| ordering | whichever run is most recent owns the current set, in both orders |
| replacement | a second run replaces the current set wholesale rather than accumulating |
| resolution | dependencies from discovery mode match those from a full analysis of the same commit, or the difference is characterized |
| failure | resolution or reporting failure does not fail the task, suppress tagging, or prevent the analysis from being sent, including with no route to a package index |
| no source | an application without a repository, or analyzed from an uploaded binary, no-ops without writing the model |
| lifecycle | deleting the application removes the current set; archiving an analysis does not |
| no regression | an application that is never re-run after upgrade is unaffected |

### Upgrade / Downgrade Strategy

The hub gains a table and an endpoint; migration creates them empty. Existing analyses are
not backfilled, since their dependencies are still readable where they are and a
commit hash is not recorded for them; an application's current set appears on its next run
of either mode. Consumers must tolerate its absence, which they must do regardless for
applications that have never been run.

Downgrade drops the new data and returns discovery mode to tagging without reporting. The
loss is bounded to current sets that a later run recreates, since no analysis is modified
at any point.

## Open Questions

- The model's name.
- Whether the current set should also be exposed through the existing per-application
  dependency endpoint, or only through its own.
- Whether to record which mode produced the current set. The commit hash covers currency;
  provenance would additionally expose that a set came from a cheaper run.

## Drawbacks

- A new hub model and endpoint to maintain, versus reusing a carrier that already exists.
- Dependencies are stored twice for an analyzed application — the analysis copy and the
  current set — and can disagree once a later tech-discovery refreshes the latter.
- Tech-discovery becomes slower and acquires a network dependency.
- If source-only resolution is incomplete, a tech-discovery replaces a stronger current
  set with a weaker one, in a way that is hard for a consumer to detect.

## Alternatives

**Report dependencies by sending an analysis**, which is the carrier the hub provides for
them today, and requires no schema change. Rejected: creating an analysis makes it the
application's current one, archives the prior analyses destructively, and drives
`Application.effort` to zero because a discovery run evaluates no rules. A cheap
onboarding pass would discard the results of an expensive one, and that cost falls on
every user, including those who never read dependencies.

**Merge the resolved dependencies into the latest analysis**, preserving its insights.
This mutates a record that is meant to describe one evaluation at one commit, and leaves
the merged dependencies attributed to an analysis that did not produce them.

**Write the model only from discovery mode**, leaving analysis mode entirely alone. This
is a smaller change, but it makes the model mean "dependencies from a cheap run" rather
than "current dependencies", so every consumer has to read both it and the latest
analysis and decide between them. Paying for one addon-side write in analysis mode moves
that decision out of each consumer and into the producer.

## Implementation History

- 2026-11-18: Extracted from
  [Dependency-Based Archetype Criteria](../dependency-archetype-criteria/README.md), where
  it was a sub-section. Separated because it affects all users, including those who never
  use dependency criteria, and because bundling it meant a reviewer objecting to it had to
  block the consuming feature.
- 2026-12-04: Settled on a dedicated hub model rather than reusing `Analysis` as the
  carrier, written by both addon modes. See [Alternatives](#alternatives).
