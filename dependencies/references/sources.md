# Dependencies sources

## dependencies-01

Preferring an established library to a hand-built one is the owner's decision. The two passages below cover only part of what the principle asks for, and neither covers how widely a library is used or whether it is lightweight.

- [OpenSSF Scorecard, Maintained](https://github.com/ossf/scorecard/blob/315fcf486ec33d15721263037cf7d5394251e386/docs/checks.md#L409-L426): a mature utility can stay useful with very little change, so an old last commit doesn't by itself show that a library has been abandoned.
- [OpenSSF Scorecard, Vulnerabilities](https://github.com/ossf/scorecard/blob/315fcf486ec33d15721263037cf7d5394251e386/docs/checks.md#L705-L717): the check looks for published security advisories that are still unresolved, both in the package itself and in the packages it depends on.
