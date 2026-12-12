<picture>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wtb04-uni/FlexiTeX/refs/heads/main/misc/FlexiTeX-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wtb04-uni/FlexiTeX/refs/heads/main/misc/FlexiTeX-dark.svg">
  <img alt="FlexiTeX Logo" height="100">
</picture>

This repository demonstrates collaborative workflows for LaTeX projects using [FlexiTeX](https://github.com/wtb04-uni/FlexiTeX), a command-line tool for restructuring large LaTeX documents.
The example showcases how three collaborators can maintain personalized formatting styles in separate branches — [collaborator-a](https://github.com/wtb04-uni/FlexiTeX-Example/tree/collaborator-a), [collaborator-b](https://github.com/wtb04-uni/FlexiTeX-Example/tree/collaborator-b) and [collaborator-c](https://github.com/wtb04-uni/FlexiTeX-Example/tree/collaborator-c) — while keeping content synchronized through an intermediate representation.

## Overview

The system is built on one GitHub Actions workflow, powered by FlexiTeX:

1. **From personal to internal:**  
   When a collaborator pushes to their personal branch, the workflow runs FlexiTeX to convert the document into a standardized internal format and commits the result to the `internal` branch.
2. **From internal to collaborators:**  
   In the same run, the workflow converts the internal document back using each other collaborator's configuration file and commits the formatted result to their branch. A push straight to `internal` goes out to every collaborator branch.
   Each personal branch includes its own `config.yml` defining the desired output style.

The workflow uses the repository's built-in token, so no personal access token or secret is needed. It can also be started by hand from the Actions tab.

### This setup allows:

- Personalized formatting for each collaborator
- Clean separation between authoring and formatting
- Automatic bidirectional sync via the internal format

## License

MIT License. See [LICENSE](LICENSE).
