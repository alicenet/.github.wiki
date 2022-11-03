# Summary

This document lays out high level guidelines for project management in the alicenet organization.

# Labels

Labels are the primary way to add metadata to issues and pull requests. The following are intended to be common across the entire organization.

## Kinds of Issues

To better differentiate between what an issue actually is, we will use the following labels:

- **kind/feature**
  - New functionality being added.
- **kind/bug**
  - A defect in the product that needs to be fixed.
- **kind/chore**
  - Work to keep things tidy or routine maintenance.
- **kind/breaking**
  - A breaking change to existing functionality.
- **kind/dependency**
  - A dependency update.

**Note**: These can be used to [automatically generate release notes](https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes).

## Priority Levels

We will use the following labels to indicate priority:

- **p0**
  - Priority 0: Stop the world, existential threat to the project.
- **p1**
  - Priority 1: Things that the project _needs_ to do.
- **p2**
  - Priority 2: Things that they project _wants_ to do.

## Status

Currently issues can be closed as done or won't do. We can indicate more status with labels:

- **blocked**
  - The issue cannot be worked on because of a blockage noted in the comments.
- **duplicate**
  - The issue already exists.

## Language

Sometimes it's nice to see what languages are needed for an issue or pull request at a glance. We can use labels for those:

- **lang: go**
- **lang: sol**
- **lang: js/ts**
- **lang: docker**
- **lang: proto**

## Areas of Focus

Areas are a way of representing similar grouping of functionality. Areas are long lived and expected that work will continuously be done on them. The following is a _non-exhaustive_ list of areas usable across all repositories.

- **area/security**
  - Anything security related.
- **area/cicid**
  - Related to Continuous Integration/Continuous Deployment.
- **area/testing**
  - Related to testing.
- **area/docs**
  - Related to documentation.
- **area/deployment**
  - Related to deployment.

## Meta

Other notes to have on the issues unrelated to the above categories:

- **good first issue**
  - A good issue for new hires to tackle.
- **triage**
  - An issue that has been recently opened and should be reviewed to meet all criteria.