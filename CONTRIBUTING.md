# Contributing to Firefox Energy Scanner

Thank you for your interest in contributing to **Firefox Energy Scanner** (`mgifford/firefox-energy-scanner`). We are building an open-source tool to measure observed client-side browser energy (via Gecko Profiler power counters) alongside modelled carbon emissions (`CO2e` via CO2.js) and Lighthouse performance metrics.

Whether you are fixing a bug, improving documentation, refining our energy measurement methodology, running scans on physical hardware, or auditing our web interface for accessibility, your contributions are valued.

## Table of Contents

- [Our Commitment to Accessibility and Inclusion](#our-commitment-to-accessibility-and-inclusion)
- [Project Overview & Scope](#project-overview--scope)
- [Ground Rules & Community Guidelines](#ground-rules--community-guidelines)
- [How You Can Contribute](#how-you-can-contribute)
- [Setting Up Your Development Environment](#setting-up-your-development-environment)
- [Coding Standards and Style Guidelines](#coding-standards-and-style-guidelines)
- [Testing Requirements](#testing-requirements)
- [How to Submit Changes (Pull Request Process)](#how-to-submit-changes-pull-request-process)
- [Code Review Process](#code-review-process)
- [Reporting Bugs and Requesting Features](#reporting-bugs-and-requesting-features)
- [Communication Channels](#communication-channels)
- [Licensing](#licensing)

## Our Commitment to Accessibility and Inclusion

**People with disabilities are essential contributors to this project.** Digital sustainability and digital accessibility go hand in hand—an energy-efficient web must also be an inclusive, perceivable, operable, and understandable web.

We actively welcome contributors with lived experience of disability, assistive technology users, and accessibility specialists. Whether you are evaluating our GitHub Pages dashboard with a screen reader, testing keyboard navigation, reviewing color contrast, or suggesting clearer ways to present complex energy data, your perspective directly improves this project.

If you encounter any barriers in our codebase, documentation, GitHub workflows, or web interface that prevent you from participating, please [open an issue](https://github.com/mgifford/firefox-energy-scanner/issues/new) so we can remove them together.

## Project Overview & Scope

Firefox Energy Scanner uses **Node.js**, **Playwright**, **Firefox (Gecko Profiler)**, **CO2.js**, and **Google Lighthouse** to measure three distinct sustainability indicators:

1. **Observed client energy:** Measured directly from Firefox's power counters on physical hardware (Apple Silicon, Linux, or Windows).
2. **Modelled CO2e:** Estimated from transferred bytes using CO2.js.
3. **Grid-derived carbon (opt-in):** Derived from observed client energy combined with a declared grid carbon intensity.

### What We Accept

- Bug fixes and enhancements to the Playwright/Firefox runner, Gecko Profiler parsing, and reporting scripts.
- Accessibility, usability, and performance improvements to the GitHub Pages frontend.
- Documentation improvements (methodology explanations, setup guides for physical runners, and clear language updates).
- Automated tests, linting rules, and CI/CD workflow refinements.
- Reproducible scan findings and physical runner hardware testing data.

### Out of Scope

- Combining distinct metrics (such as observed energy and modelled CO2e) into a single composite score. Our methodology strictly keeps these indicators separate.
- Unverified AI-generated code or analysis submitted without human review and local verification.

## Ground Rules & Community Guidelines

To keep our community welcoming, productive, and safe for everyone, all contributors and maintainers are expected to follow these ground rules:

- **Be respectful and empathetic:** Welcome newcomers, value differing viewpoints, and assume good intent.
- **Give and accept constructive feedback:** Focus critique on code, methodology, and user impact—never on individuals.
- **Prioritize clarity and plain language:** Explain technical acronyms and measurement caveats clearly so both developers and sustainability researchers can participate.
- **Respect human review:** Maintainers are responsible for every merged change. If you use generative AI tools to assist with drafting code or documentation, you must verify all outputs, ensure tests pass, and take full responsibility for your submission.

## How You Can Contribute

Before starting on a major change, check the [Issue Tracker](https://github.com/mgifford/firefox-energy-scanner/issues) to see if someone is already working on it or to discuss your approach.

- **Good First Issues:** Look for issues labeled `good first issue` or `help wanted` if you are new to the codebase.
- **Documentation & Methodology:** Help clarify how energy resolution, idle baselines, or shared-runner noise work.
- **Accessibility Audits:** Test the scan request form and results tables against WCAG 2.2 AA standards.
- **Physical Hardware Runner Testing:** Help test and document energy counter behavior across Apple Silicon, Linux, and Windows machines.

## Setting Up Your Development Environment

### Prerequisites

Before you start, ensure you have the following installed:

- **Git** and a **GitHub account**
- **Node.js** (v24 or newer recommended) and **npm**
- **A supported browser environment:** Playwright manages browser binaries, though measuring actual hardware power requires running on a **physical machine** (Apple Silicon Mac, Linux with RAPL/powercap permissions, or Windows 11 with EMI support). Virtual machines and standard GitHub-hosted runners cannot read hardware energy counters.

### Step-by-Step Local Setup

1. **Fork the repository:**
   Click **Fork** at the top right of [mgifford/firefox-energy-scanner](https://github.com/mgifford/firefox-energy-scanner) to create your own copy.

2. **Clone your fork locally:**
   
```bash
   git clone [https://github.com/](https://github.com/)<your-username>/firefox-energy-scanner.git
   cd firefox-energy-scanner
   
```

3. **Add the upstream remote:**
   
```bash
   git remote add upstream [https://github.com/mgifford/firefox-energy-scanner.git](https://github.com/mgifford/firefox-energy-scanner.git)
   
```

4. **Install dependencies:**
   
```bash
   npm ci
   
```

5. **Install Playwright browsers (if not automatically installed):**
   
```bash
   npx playwright install firefox chromium
   
```

6. **Verify your installation:**
   Run the test suite and linter to confirm everything works out of the box:
   
```bash
   npm test
   npm run lint
   
```

> [!NOTE]
> Check `package.json` for the complete list of available scripts, including local scan runners and report builders.

## Coding Standards and Style Guidelines

Consistent code makes the project easier to read, audit, and maintain.

### JavaScript & Node.js

- Use modern ES module syntax (`import`/`export`) and clean, readable `async`/`await` patterns.
- Keep functions focused and modular—separate browser automation (Playwright), profiler data parsing, and report generation.
- Handle missing hardware power counters gracefully (`not measured` vs. `not resolved` must remain distinct and never default to `0`).

### HTML, CSS, and Accessibility (Frontend)

- **Semantic HTML first:** Use native HTML landmarks (`<main>`, `<nav>`, `<header>`, `<footer>`), proper heading hierarchies (`<h1>`–`<h6>`), and semantic form controls (`<label>`, `<fieldset>`, `<legend>`).
- **Keyboard & Screen Reader Support:** All interactive filters, sorting controls, and scan submission forms must be fully operable via keyboard with visible focus indicators and appropriate ARIA attributes only where native HTML is insufficient.
- **Color & Contrast:** Maintain WCAG 2.2 AA contrast ratios (at least `4.5:1` for normal text and `3:1` for large text and UI components). Never rely on color alone to convey scan status or energy resolution.
- **Respect User Preferences:** Honor `prefers-reduced-motion` and `prefers-color-scheme` where applicable.

### Documentation & Commit Messages

- Write documentation in valid, accessible GitHub Flavored Markdown with descriptive link text (avoid "click here") and proper table headers.
- Write clear, concise commit messages using the Conventional Commits style where helpful (e.g., `feat: add Linux powercap baseline check`, `fix: handle empty profiler samples`, `docs: clarify grid intensity units`).

## Testing Requirements

All code contributions must be verified before opening a pull request:

1. **Unit and Integration Tests:**
   Run the test suite locally and ensure all existing tests pass:
   
```bash
   npm test
   
```
   If you add a new feature or fix a bug in profiler parsing, CO2e calculation, or report formatting, include corresponding unit tests.

2. **Linting and Formatting:**
   Ensure there are no lint errors or formatting violations:
   
```bash
   npm run lint
   
```

3. **Frontend & Accessibility Verification:**
   If your changes touch the web interface (`index.html`, stylesheets, or client-side scripts):
   - Verify keyboard-only navigation across all updated controls.
   - Check contrast and responsive layouts across desktop and mobile viewports.
   - Test with a screen reader (e.g., VoiceOver, NVDA, or Orca) if modifying dynamic tables, live regions, or forms.

4. **Measurement Integrity:**
   If modifying scanner logic, verify that:
   - Unmeasurable hosts report `not measured`.
   - Sub-noise-floor results report `not resolved` rather than `0`.
   - Modelled CO2e, observed client energy, and Lighthouse scores remain strictly separated.

## How to Submit Changes (Pull Request Process)

1. **Sync with upstream:**
   
```bash
   git fetch upstream
   git checkout main
   git merge upstream/main
   
```

2. **Create a feature or fix branch:**
   Use a descriptive branch name:
   
```bash
   git checkout -b fix/profiler-idle-subtraction
   
```

3. **Make your changes and commit:**
   Keep commits focused on a single logical change.

4. **Run tests and linters:**
   Confirm `npm test` and `npm run lint` pass without errors.

5. **Push to your fork:**
   
```bash
   git push origin fix/profiler-idle-subtraction
   
```

6. **Open a Pull Request:**
   - Navigate to [mgifford/firefox-energy-scanner](https://github.com/mgifford/firefox-energy-scanner/pulls) and click **New pull request**.
   - Provide a clear title and description explaining **what** changed, **why** it is needed, and **how** you tested it.
   - Link any related issues using keywords like `Fixes #123` or `Relates to #456`.
   - If your change updates the UI, include screenshots or a brief summary of your accessibility checks.

## Code Review Process

Once you submit a pull request:

1. **Automated Checks:** GitHub Actions will automatically run linting, tests, and any build checks on your PR. If a check fails, inspect the logs and push a fix to your branch.
2. **Maintainer Review:** A maintainer will review your code for correctness, alignment with project methodology, maintainability, and accessibility.
3. **Feedback & Iteration:** Reviews are collaborative. If changes are requested, push additional commits to your branch and reply to review comments so the reviewer knows it is ready for another look.
4. **Merge:** Once approved and all checks are green, a maintainer will merge your pull request.

> [!NOTE]
> Automated scan result PRs generated by GitHub Actions follow a separate automated publishing workflow and do not require manual developer review unless a scan anomaly occurs.

## Reporting Bugs and Requesting Features

We track all bugs, feature requests, and scan tasks through GitHub Issues.

### Reporting a Bug

Before filing a bug report, search existing issues to avoid duplicates. When opening a [new bug report](https://github.com/mgifford/firefox-energy-scanner/issues/new), please include:

- **Summary:** A clear description of what happened vs. what you expected.
- **Steps to Reproduce:** Exact commands, URLs scanned, or UI interactions needed to trigger the issue.
- **Environment Details:**
  - Operating System and hardware type (e.g., macOS Apple Silicon, Ubuntu Linux, Windows 11, or GitHub Actions runner)
  - Node.js and Firefox versions
  - Assistive technology and browser (for UI/accessibility issues)
- **Logs or Error Output:** Relevant terminal output or GitHub Actions logs.

### Requesting a Feature or Methodology Improvement

To propose a new feature, UI improvement, or documentation update:

- Open a [new issue](https://github.com/mgifford/firefox-energy-scanner/issues/new) describing the problem you are trying to solve and your proposed solution.
- Explain how the feature aligns with our core principles (separating modelled vs. measured metrics, transparency, and accessibility).

### Requesting a Website Scan

If you simply want to scan a website rather than report a code bug, use the [Request a scan form](https://mgifford.github.io/firefox-energy-scanner/) to generate a pre-filled scan issue automatically.

## Communication Channels

- **GitHub Issues:** The primary place for bug reports, feature proposals, methodology discussions, and task coordination: [github.com/mgifford/firefox-energy-scanner/issues](https://github.com/mgifford/firefox-energy-scanner/issues)
- **GitHub Pull Requests:** For code-specific feedback and review discussions: [github.com/mgifford/firefox-energy-scanner/pulls](https://github.com/mgifford/firefox-energy-scanner/pulls)
- **Project Documentation & Live Dashboard:** [mgifford.github.io/firefox-energy-scanner](https://mgifford.github.io/firefox-energy-scanner/)

## Licensing

Firefox Energy Scanner is licensed under the **GNU Affero General Public License v3.0 or later (`AGPL-3.0-or-later`)**. By contributing to this repository, you agree that your contributions will be licensed under the same license.
