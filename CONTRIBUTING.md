# Contributing to ZemaSync

Thanks for taking the time to look at this project. ZemaSync is an academic prototype built for the **M11 Project 2** module at HTW Berlin, so the bar for contributions is "does this improve the demo or its documentation" — not full-scale product development.

## What we welcome

- Typo and grammar fixes in `README.md` or `index.html`
- Accessibility improvements (semantic HTML, ARIA labels, colour contrast, keyboard navigation)
- Performance fixes (image optimisation, removing unused CSS, deferring non-critical scripts)
- Browser-compatibility bug reports
- Clarifications or corrections to the documented regulatory posture, references, or scientific claims
- Documentation improvements — clearer setup steps, architecture notes, citations

## What we won't merge

- Real medical content, diagnostic logic, or anything implying clinical validity
- Backend integrations or stored patient data — this repo is a static demo by design
- Large refactors or framework migrations (e.g. moving to React); those belong in the V1 roadmap, not MVP-0
- Anything that changes the academic submission (the May 2025 deliverable is frozen)

## Workflow

1. **Open an issue first** for anything larger than a typo, so we can confirm the change fits the project scope.
2. Fork the repository and create a topic branch:
   ```bash
   git checkout -b fix/short-description
   ```
3. Make the change. Keep diffs small and focused.
4. Manually verify the demo still renders correctly:
   - Open `index.html` in Chrome / Firefox / Safari
   - Or run `python -m http.server 8080` and visit <http://localhost:8080>
   - Check the landing page, science section, architecture section, and the in-page app demo
5. Commit with a clear message (imperative mood, e.g. `Fix contrast on hero CTA`).
6. Open a pull request against `main` describing **what changed and why**, with a screenshot if the change is visual.

## Coding style

- **HTML / CSS / JS** live in one file by design. Don't split them out unless you're discussing a V1 refactor in an issue first.
- Two-space indentation, double quotes for HTML attributes.
- Tailwind utility classes are preferred over new custom CSS. If you must add CSS, put it inside the existing `<style>` block.
- No new third-party CDN dependencies without prior discussion.

## Reporting issues

Please include:

- Browser and version
- Steps to reproduce
- Expected vs. actual behaviour
- Screenshot or short screen capture if the issue is visual

## Code of conduct

Be kind, be specific, assume good faith. Disagreement on technical decisions is welcome; personal attacks are not.

## License

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE) covering this repository.
