# Contributing to Unreal

Thanks for helping improve this project! New Unreal developers are welcome.

## Before you start

- Check [existing issues](https://github.com/2501615-debug/Unreal/issues) to avoid duplicate work.
- Open an issue for a substantial change and describe the problem, proposed solution and expected result.
- Keep contributions focused; be respectful and constructive.

## Submit a pull request

1. Fork the repository on GitHub.
2. Clone your fork and create a branch from `main`:

   ```bash
   git clone https://github.com/YOUR_USERNAME/Unreal.git
   cd Unreal
   git checkout -b feature/short-description
   ```

3. Make your changes and review the diff. For Unreal examples, document the engine version and test the example in the editor. For docs, verify commands, paths and links.
4. Stage only intended files, commit and push:

   ```bash
   git status
   git add path/to/changed-file
   git commit -m "Describe the change"
   git push -u origin feature/short-description
   ```

5. Open a pull request from your fork into this repository's `main` branch. Describe the change, why it is needed, how it was tested, and any limitations. Include screenshots or short recordings for visual changes where useful.

## Unreal project conventions

- Use clear, consistent asset and variable names. Organize Blueprints with readable graphs and comments for non-obvious logic.
- Avoid committing generated folders such as `Binaries/`, `Intermediate/`, `Saved/`, and `DerivedDataCache/`.
- Do not commit passwords, API keys, security tokens, personal information, or local credentials.
- Avoid unnecessary large binary files or changing unrelated assets. Coordinate edits to the same binary Blueprint with other contributors.
- Preserve copyright and license notices. Only submit assets or code that you are authorized to share.

## Reporting bugs

Include the Unreal Engine version, operating system, steps to reproduce, expected and actual results, and relevant logs or screenshots with sensitive information removed.

## Licensing

By submitting original software or documentation for inclusion, you agree that material you are authorized to license under MIT may be distributed under the repository's [MIT license](LICENSE). Disclose third-party dependencies and their license terms in the pull request; do not submit content you lack permission to redistribute. See [third-party notices](THIRD_PARTY_NOTICES.md).
