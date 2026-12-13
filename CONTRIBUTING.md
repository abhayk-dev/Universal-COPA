# Contributing to Universal-COPA

Thank you for helping make this learning resource accurate, welcoming, and useful to beginners. Contributions may include corrections, explanations, practical exercises, project ideas, and high-quality references.

## Before you begin

- Check existing material and open pull requests to avoid duplicating work.
- For a large change, open an issue first to discuss scope.
- Use original writing, code you have permission to share, or material with a compatible license. Attribute and link external sources; do not upload copyrighted books, pirated PDFs, or private course materials.
- Do not present content as an official ITI syllabus requirement unless it has been verified against the applicable official source. State the source and applicable context.
- Never include credentials, personal information, or unsafe instructions.

## Make a contribution

1. Fork the repository on GitHub.
2. Clone your fork and enter the directory:

   ```sh
   git clone https://github.com/<your-username>/Universal-COPA.git
   cd Universal-COPA
   ```

3. Create a focused branch:

   ```sh
   git switch -c docs/clear-topic-explanation
   ```

4. Make and review your changes. Keep each change focused, use relative links for repository navigation, and test commands or code examples before documenting their expected output.
5. Commit with a clear message:

   ```sh
   git add path/to/changed-files
   git commit -m "docs: clarify file management basics"
   ```

6. Push the branch to your fork and open a pull request against this repository:

   ```sh
   git push -u origin docs/clear-topic-explanation
   ```

   Explain what changed, who it helps, sources consulted, and any checks performed. Use the pull request checklist.

## Documentation standards

- Write in plain language and explain unfamiliar terms.
- Use consistent heading levels, descriptive filenames, and fenced code blocks with language identifiers.
- State prerequisites, platform/version assumptions, and expected results for practical work.
- Use relative links for internal navigation and descriptive link text.
- Cite trustworthy external sources; distinguish verified facts from suggestions or examples.
- Use the relevant template in `templates/` for notes, practicals, or projects.

## Code and practical quality

- Keep examples small, readable, and safe to run.
- Include sample input and expected output where applicable.
- Avoid unnecessary dependencies, paid services, real credentials, and external API requirements.
- Do not claim code has been tested unless it has been run in the stated environment.

## Contribution rules

By participating, you agree to follow the [Code of Conduct](./CODE_OF_CONDUCT.md). Be respectful when reviewing contributions and open to corrections. Do not submit material you do not have the right to share. Until a repository license is selected, do not assume the repository's original content is available for reuse under a particular license.
