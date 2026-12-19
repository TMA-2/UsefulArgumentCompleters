# TODO

## General
- [ ] Add CodeTour explaining module structure and dynamic psm1 creation.
- [ ] Add verbose BuildModule output
  - [ ] Create custom problemMatcher for BuildModule.ps1 output
  - [ ] Test new build script
- [ ] Separate new files / change groups into branches for simple PRs to the upstream
- [ ] See how the automated Module help cache action works at [ExplainPowerShell](https://github.com/Jawz84/explainpowershell/issues/43) and implement something similar, but for cmdlet + parameter?
  - Ref: [add_module_help.yml](https://github.com/Jawz84/explainpowershell/blob/main/.github/workflows/add_module_help.yml)

## Tests
- [ ] Write Pester tests (IN THEIR OWN BRANCH FIRST) for each cmdlet & parameter
- [ ] Programatically test with parsing & AST
- [ ] Generate tests for each completer folder, or noun
- Use `(TabExpansion2 "Command-Name -Parameter" Length).CompletionMatches` to get results
- Only `@{RelativeFilePaths = <bool>` is a valid key for the Options hashtable

## HyperV
- [ ] TBD

## MECM
- [ ] TEST!
- [ ] Split ConfigurationManager.ps1 into useful names related to cmdlet nouns

## Shared
- [ ] WinGetPackage.ps1
  - [ ] `*-WinGetPackage -Source`

## WindowsPowerShell
- [ ] Variable.ps1
- [ ] Help.ps1
