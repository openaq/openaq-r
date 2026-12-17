# Contributing

Thanks for your interest in contributing to the OpenAQ R client.

## OpenAQ-wide guidelines

All contributions must follow the OpenAQ-wide guidelines:

- [Contribution Guide](https://github.com/openaq/.github/blob/main/CONTRIBUTING.md)
- [Community Code of Conduct](https://github.com/openaq/.github/blob/main/CODE_OF_CONDUCT.md)
- [LLM Policy](https://github.com/openaq/.github/blob/main/LLM_POLICY.md)

If this repository's guidelines differ from the OpenAQ contribution guidelines, this repository's
guidelines apply. The exception is the Code of Conduct, which always applies in full.

## AI/LLM usage

The [AI_POLICY.md](AI_POLICY.md) file supplements the [OpenAQ LLM Policy](https://github.com/openaq/.github/blob/main/LLM_POLICY.md).
Please read both before contributing.

## Questions and discussions

For general questions and discussions, please use the project
[discussions](https://github.com/openaq/openaq-r/discussions) rather than the issue tracker.

## Issues and pull requests

1. **Start with an issue.** Every pull request <u>must</u> be linked to an existing issue. Search
   existing issues first to make sure your bug or feature hasn't already been reported. If there is
   no existing issue, open a new one using the relevant [issue template](.github/ISSUE_TEMPLATE):
   - **Bug Report:** Clearly describe the bug, including steps to reproduce it.
   - **Feature Request:** Explain the desired feature and its benefits.
   - **Documentation:** Provide feedback on documentation improvements.
2. **Get assigned.** Comment on the issue if you would like to work on it, and wait for a maintainer
   to assign it to you. Do not open a pull request until you have been assigned to an issue.
3. **Open a pull request.** Fork the repository, create a branch for your change, and follow the
   [pull request guidelines](#pull-request-guidelines) below. Fill out the pull request template and
   link to the issue in the PR body (e.g. `Closes #123`).

Pull requests that aren't linked to an issue, or that come from someone not assigned to it, may be
closed without review.

### Pull request guidelines

- **Code style:** Lint your changes with `lintr::lint_package()` before submitting.
- **Tests:** Include unit tests for any new or changed functionality. See the testing
  [README](tests/README.md) for details.
- **Dependencies:** Keep new external dependencies to a minimum and use base R when possible.
  Discuss any new dependency with the maintainers on the issue before adding it.
- **Documentation:** Update roxygen2 comments and vignettes where relevant.
- **Commit messages:** Use clear, concise messages that describe what changed and why.
- **Be patient and respectful** of maintainer and reviewer time.

## Security

If you find a security vulnerability, do not open a public issue. Instead, follow the
[SECURITY.md](SECURITY.md) guide.

## Development

To get started with this repository's code, including setting up the package locally, running
tests, and checking code style, refer to the [DEVELOPMENT.md](./DEVELOPMENT.md) guide.
