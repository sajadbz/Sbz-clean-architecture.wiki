# Functional Design and CI

The source of truth for requirements is the [Functional Design in Git](https://github.com/sajadbz/Sbz-clean-architecture/blob/e0ede5cc68b8bda9fe783ac8752bc24bfc161c4f/docs/functional-design.md). The [Given/When/Then scenarios](https://github.com/sajadbz/Sbz-clean-architecture/blob/e0ede5cc68b8bda9fe783ac8752bc24bfc161c4f/docs/acceptance/design-and-admin.feature) share the same requirement IDs.

| Requirement | Automated evidence |
| --- | --- |
| FD-01 Public site | MVC test for the public entry point and the retired design route |
| FD-02 Administration layout | MVC test for the separate admin layout and navigation |
| FD-03 Task ownership | MVC and SQLite test for owner selection and a Node test for search behavior |
| FD-04 Clear filters | MVC test for the unfiltered destination of each clear action |
| FD-05 Dashboard and reports | MVC and SQLite test for totals and admin-only access |
| FD-06 Verification on GitHub | PowerShell test for the report, metadata, and missing-evidence handling |

The Gherkin file describes the scenarios. The .NET, Node, and PowerShell runners execute the corresponding tests. Pull requests and pushes to `master` trigger the pipeline. The CI report checks agreement between the published design IDs, Gherkin tags, and test evidence.

## Find the results

1. Open [GitHub Actions](https://github.com/sajadbz/Sbz-clean-architecture/actions/workflows/dotnet-ci.yml) and select a run for your branch or pull request.
2. In **Summary**, find **Functional Design verification** for the result per requirement.
3. Expand **Optional test details** for the .NET case name, category, duration, and start and finish timestamps when available.
4. Download **test-results** for the raw TRX. The JavaScript and report-verification steps have their own logs.
