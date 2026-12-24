# App-quality-ci — CI pipeline, dependency policy and quality gates

- **ID:** T-0010
- **Owner:** owner (agent: Claude)
- **Claimed by:** none
- **Started / updated:** – / 2026-10-29
- **Due:** none
- **Depends on:** `App-foundation-scaffold`
- **Tier:** T2 · CI definition (needs the git host chosen by the owner)
- **Size / round:** M / R8 of `Tasks/_plans/App-static-prototype.md`
- **Touches:** customer-app: CI workflow files, `dependabot`/renovate config, `tool/`, docs

## Goal
Every change is checked automatically the same way it is checked locally, and dependencies are kept current and scanned.

## Docs and design
- Architecture: `Docs/architecture/06-customer-app-architecture.md` · Plan: `Tasks/_plans/App-static-prototype.md`

## Done when
- [ ] CI on pull requests: format, analyze, tests (+ coverage threshold on `domain` and `view_models`), architecture test, web build, Android debug build
- [ ] Cached Flutter SDK pinned to the version in the repo (`.fvmrc` or `.tool-versions`), same version locally and in CI
- [ ] Dependency update bot (weekly, grouped) and vulnerability scan (OSV scanner) on `pubspec.lock`; policy: pin by lockfile, review changelogs of majors, no unmaintained packages
- [ ] Secret scanning in CI (gitleaks) in addition to the local hook; SBOM generated from the lockfile as a build artifact
- [ ] Golden test policy for CI (same OS image, or tagged and run on one platform)
- [ ] Branch protection recommendations and required checks documented (owner applies them on the git host)
- [ ] Definition of Done in doc 06 met

## Gates (T2)
- G1 scope · G2 static checks · G3 tests · G4 run on Chrome / device · G5 code review by a separate agent · G6 security review (input/data touched) · G7 docs sync · G8 commit message · G11 changelog
