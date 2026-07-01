---
name: security-remediation
description: Investigate, scope, fix, and verify security vulnerabilities, CVEs, vulnerable dependencies, runtime package issues, Docker or container security fixes, and CI-only remediation failures across repositories. Use when Codex must remediate or validate a vulnerable package, dependency exposure, runtime packaging drift, build-only or deploy-only security breakage, or requests such as "fix this CVE", "patch this vulnerable dependency", "investigate this container security issue", "soluciona esta vulnerabilidad", "parchea este CVE", or "remedia esta dependencia vulnerable".
---

# Security Remediation

Investigate actual install and runtime surfaces before touching versions.

## Operating Principles

- Treat each report as concrete remediation work, not as a generic dependency bump.
- Prefer the minimum safe fixed version unless the user explicitly asks for a broader refresh.
- Keep the diff surgical. Do not widen scope without a specific reason.
- Inspect every real install surface before deciding the fix is complete.
- Distinguish application dependency issues from packaging, mirror, auth, CI, or deployment issues.
- Distinguish "patched in source" from "verified in runtime".
- State every unverified assumption or surface explicitly.
- Do not add silent fallbacks, hidden error suppression, or vague claims that something is "probably fixed".

## Workflow

### 1. Ground in the repository

- Find the relevant manifest files, lockfiles, Dockerfiles, workflow files, bootstrap or preload files, tracing entrypoints, and deployment or runtime packaging surfaces.
- Search for the vulnerable package name, related imports, bootstrap hooks, and runtime usage before changing anything.
- Inspect the reported failure where it actually happens. If the problem is CI-only, container-only, packaged-build-only, or production-only, start there instead of trusting local dev behavior.

### 2. Classify the problem

- Determine whether the issue is a direct dependency, transitive dependency, runtime dependency, or build-only dependency.
- Determine whether the failure is caused by the application graph, packaging flow, prune or minimize steps, deployment skew, or environment-specific auth or mirror wiring.
- Determine whether the remediation is single-surface or multi-surface.

### 3. Audit every install and runtime surface

- Check root manifests and lockfiles.
- Check Docker build stages and runtime stages separately.
- Check runtime-only installation steps and copied artifacts.
- Check prune or minimize steps such as `npm prune --omit=dev`.
- Check CI install commands and workflow-pinned tool versions when the issue is CI-specific.
- Check preload hooks, tracing bootstrap files, startup flags, and external runtime package declarations when a package may exist outside normal imports.
- Confirm whether fixing one surface would still leave a vulnerable or missing runtime package elsewhere.

### 4. Choose the narrowest correct remediation

- Coordinate manifest, lockfile, image, and runtime packaging changes when the package is installed in more than one place.
- Prefer targeted upgrades over unrelated cleanup.
- Preserve user-specified exclusions literally.
- Do not modernize adjacent tooling or refactor code paths unless the user explicitly asks for it or the remediation cannot work otherwise.

### 5. Validate with the right evidence

- Prefer validation on the target surface that exposed the issue.
- If target-surface validation is not feasible, verify through source inspection, lockfile inspection, and packaging inspection, then state that runtime validation is still pending.
- Call out any remaining uncertainty about deployed artifacts, image contents, CI environment, or rollout state.

## Recurring Heuristics

### Docker, BuildKit, mirrors, and auth

- If logs mention private mirrors, `auth.conf`, secret mounts, custom apt methods, mirror host injection, or internal package endpoints, inspect secret scope and mirror wiring before changing dependency versions.
- Distinguish auth or configuration failures from version-resolution failures.
- If the build path and runtime path can fail independently, verify both paths independently.

### Runtime dependency misclassification

- If a package disappears after prune or minimize steps, treat it first as a dependency-classification problem.
- Search runtime imports and bootstrap usage before assuming the Dockerfile is the only broken surface.

### Packaged or deployed skew

- If an error appears only in packaged or deployed builds, inspect artifact parity, image contents, runtime packaging, and rollout skew before blaming ordinary app logic.

## Output

Report the result concisely and explicitly:

- What is vulnerable or broken.
- Where it is installed, imported, packaged, or executed.
- Which surfaces must change.
- What the minimum safe remediation is.
- What was verified.
- What remains unverified.

## Boundaries

- Do not assume one manifest file is the only source of truth.
- Do not claim completion without checking runtime, install, and packaging surfaces.
- Do not broaden the change into generic cleanup outside the remediation path.
- Do not hide incomplete verification.
