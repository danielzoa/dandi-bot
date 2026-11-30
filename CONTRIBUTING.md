# Contributing

Thanks for taking the time to improve dandi-bot.

## Before you start

Read AGENTS.md and docs/ARCHITECTURE_FOR_AI.md before implementation changes. Preserve fallback behavior and distinguish mock data from provider-backed responses. This project is for research and simulation.

For substantial changes, open an issue describing the problem and proposed behavior before implementation. Small documentation corrections can go directly into a pull request.

## A useful issue or pull request

Include:

- The concrete problem and expected behavior.
- Steps to reproduce, or the documentation section that needs correction.
- The files or component affected.
- Validation performed and any remaining limitations.

Keep changes focused. Preserve existing work and avoid unrelated refactors.

## Validation

With Flutter dependencies installed, run `flutter analyze` and `flutter test`. With Python backend dependencies installed, run `python -m unittest discover -s python_tests`.

For a behavior change, report the affected screen or endpoint, connected provider or mock mode, and the tested commit. Check backend health and diagnostics separately from the frontend. Do not claim live data, financial performance, or a completed deployment without evidence.

Flutter Web or functions/ changes also follow the build, deployment, and official-domain verification requirements in AGENTS.md. Documentation-only changes do not require a runtime deployment.

## Working with AI assistants

Provide the task, relevant files, expected behavior, and a clear acceptance check. Verify generated changes against the source. Report only tests and external actions that actually ran; separate proposed improvements from implemented behavior.

Do not include secrets, private project material, or personal user data in prompts, logs, examples, or screenshots. Use minimal redacted reproductions for reports.

## Licensing

Do not add or change a license, claim ownership of third-party assets, or alter dependency notices as part of an unrelated contribution. Licensing decisions remain with the project author.

## Communication

Issues and pull requests are welcome in English or Portuguese. Clear examples and reproducible steps matter more than polished wording.
