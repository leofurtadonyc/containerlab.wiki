## Contributing

Thoughtful, technically grounded contributions are welcome.

Valuable contributions include:

- Extending lab scenarios
- Improving validation workflows
- Documenting real failure modes
- Refining operational clarity
- Strengthening observability
- Improving modularity and reuse
- Adding depth without adding noise

### Before You Open an Issue or Pull Request

Before opening an issue or submitting a Pull Request, please do the following:

1. **Understand the existing lab or workflow first**
    
    Make sure you understand the purpose of the lab, the intended behavior, and how your change fits into the repository's broader design.
    
2. **Validate the change locally**
    
    Test your changes in your own environment whenever possible. Do not submit untested modifications to topologies, configs, automation, dashboards, or documentation that affect technical accuracy.
    
3. **Check for overlap**
    
    Review existing folders, files, and documentation to avoid duplicating work, introducing conflicting approaches, or creating unnecessary drift.
    
4. **Open an issue first for significant changes**
    
    If your contribution is large, architectural, cross-cutting, or changes the intended direction of a lab, open an issue first to explain the idea before investing time in a Pull Request.
    
5. **Make sure you have the right to contribute the content**
    
    Only submit material you wrote yourself or are clearly allowed to contribute. Do not submit vendor-proprietary content, licensed images, restricted software, or third-party assets that cannot be redistributed.
    

### Common First Checks

Before opening an issue, confirm the following:

- `containerlab version` is working
- your container runtime is healthy
- required images are present locally
- required licenses are in place where needed
- your host has enough RAM and CPU for the chosen lab
- you followed the lab-specific README
- you captured relevant logs, outputs, and validation evidence

### Git / GitHub Collaboration Workflow

Please follow a clean Git/GitHub workflow:

1. **Fork the repository** to your own GitHub account
2. **Create a dedicated branch** for your work
3. **Keep changes focused** on one clear improvement or fix
4. **Use clear commit messages** that explain intent
5. **Sync with upstream before submitting** so your PR is based on the latest state of the repository

Example branch names:

- `fix/evpn-bgp-neighboring`
- `feat/add-sr-lab-validation`
- `docs/improve-readme-clarity`

Example commit messages:

- `Fix EVPN leaf-spine BGP peering in dc1 lab`
- `Add validation checks for Nokia SR MPLS lab`
- `Improve observability setup instructions`

### Pull Request Expectations

A good Pull Request should clearly explain:

- **What behavior is expected**
- **What behavior was observed**
- **What changed**
- **How it was validated**
- **Why the change improves the repository**

Where applicable, include:

- affected lab or folder name
- relevant topology or scenario
- validation output, screenshots, logs, or brief evidence
- assumptions, caveats, or limitations

### Pull Request Rules

Please keep these rules in mind:

- **Do not submit untested technical changes** unless the PR is explicitly documentation-only
- **Do not include unrelated refactors** in the same PR
- **Do not remove existing functionality** without clearly explaining why
- **Do not introduce breaking changes silently**
- **Do not commit secrets, credentials, private keys, or licensed vendor artifacts**
- **Do not add images, binaries, or large files unless they are necessary and justified**

### Quality Standard

Contributions should aim to preserve the spirit of this repository:

- Realistic
- Useful
- Modular
- Technically honest
- Operationally meaningful

This project values clarity, rigor, usefulness, engineering judgment, and technical honesty.

### Branch Naming Convention

Use branch names that are short, descriptive, and scoped to the type of change being made.

Recommended prefixes:

- `feat/` for new functionality or new lab additions
- `fix/` for bug fixes or technical corrections
- `docs/` for documentation-only changes
- `refactor/` for structural improvements that do not intentionally change behavior
- `test/` for validation or test-related additions
- `chore/` for repository maintenance or housekeeping work

Examples:

- `feat/add-evpn-multisite-lab`
- `fix/nokia-mpls-label-validation`
- `docs/improve-containerlab-setup-section`
- `refactor/cleanup-automation-layout`

Keep branch names:

- lowercase
- hyphen-separated
- specific to one change set

### Pull Request Checklist

Before submitting a Pull Request, confirm that:

- [ ]  I reviewed the existing repository structure and avoided unnecessary duplication
- [ ]  I tested the change locally, or this is a documentation-only change
- [ ]  My change is focused on one clear improvement or fix
- [ ]  My branch is up to date with the latest upstream changes
- [ ]  My commits are clear and relevant to the change
- [ ]  I did not include secrets, credentials, private keys, or licensed vendor artifacts
- [ ]  I explained what changed and why
- [ ]  I described how the change was validated
- [ ]  I documented any important caveats, assumptions, or limitations
- [ ]  I preserved the technical quality and intent of the repository

### Preferred Pull Request Style

A strong Pull Request is easy to review, narrow in scope, technically justified, supported by evidence, and consistent with the repository’s direction.

If your contribution is large, consider splitting it into smaller PRs to make review easier and safer.