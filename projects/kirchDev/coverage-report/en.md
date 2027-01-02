# Coverage on the pull request, from the reports of your own CI

The GitHub Action coverage-report reads the coverage files of your tests and shows total, patch and delta coverage in a comment on the pull request.

## why

A repository with JavaScript and PHP produces two coverage reports in different formats. The existing actions that were tested before development each read only one format family. None of them calculates how well the changed lines are tested.

coverage-report merges several reports into one number and matches them against the diff of the pull request. The evaluation runs in your own workflow, with no external service involved.

## quickstart

```yaml
- uses: kirchDev/coverage-report@<version>
  with:
    reports: |
      coverage/lcov.info
      coverage.xml
    min-patch: '80'
```

The step combines both reports. It fails if less than 80 percent of the changed lines are tested.

## features

- **Four formats** — The action reads lcov, Cobertura, Clover and Istanbul. It detects the format from the content of the file.
- **Several test suites** — Reports from different languages result in one shared number. A line covered by two suites counts once.
- **Patch coverage** — Only lines the pull request adds or changes are evaluated.
- **Comparison with the target branch** — The last state is kept in a separate branch of the repository. The action calculates the change from it.
- **Comment and check run** — The comment is updated on every run. You can make the check run a required check in your branch rules.
- **Minimum values** — You can set one lower limit for total coverage and one for patch coverage. Without a limit the check stays neutral.

## scope

Your test suite still produces the coverage files. There is no web interface and no reporting across several repositories, as Codecov offers.

## install

The action needs no installation, but it does need these permissions in the workflow. In the quickstart, replace <version> with a release tag.

```yaml
permissions:
  contents: write # branch with the baseline
  pull-requests: write # comment
  checks: write # check run
```

To evaluate reports on your own machine, the same functions are available as a command line tool without the GitHub part.

```pnpm
pnpm add -D @kirchdev/coverage-report
```

```npm
npm install -D @kirchdev/coverage-report
```

```yarn
yarn add -D @kirchdev/coverage-report
```

```bun
bun add -D @kirchdev/coverage-report
```
