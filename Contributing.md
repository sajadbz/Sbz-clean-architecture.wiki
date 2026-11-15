# Contributing

1. Create a branch from the current `master`.
2. For behavior changes, update requirements and scenarios using the same `FD-NN` ID as the acceptance test. See [Functional Design and CI](Functional-Design-and-CI).
3. Run the relevant test before implementing the behavior and confirm it fails for the expected reason. Implement the change, then rerun the tests.
4. Open a pull request with a description of the behavior and verification. Review the GitHub Actions result and the Functional Design summary before merging.

Run these checks from the repository root.

```powershell
dotnet test Sbz.sln --configuration Release
node --test tests/owner-picker.test.cjs
pwsh -NoProfile -File ./scripts/Test-TestSummary.ps1
```

The JavaScript test uses Node's built-in test runner. The report verification script uses PowerShell 7. The Windows admin provisioning helper supports Windows PowerShell 5.1.
