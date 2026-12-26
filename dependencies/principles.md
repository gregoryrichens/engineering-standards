# Dependencies

This covers when to use an existing library instead of writing the code yourself, and what to check before you trust one.

## dependencies-01

### Position

Prefer a lightweight, efficient, secure and established library when it meets the need. Take community adoption into account alongside security, and choose a stable, secure version. Don't hand-build an equivalent implementation without a good reason.

### Reasoning

A library that is already written, widely used and kept secure saves you from building the same thing and from finding its faults on your own. A hand-built equivalent has to be written, tested and maintained by your team, and any security flaw in it is yours to find and fix. So when a library meets the need, use it, and ask for a good reason before writing your own.

Choosing a library is a judgement about trust, because you are letting someone else's code run inside your program. Three questions help, and they are best asked separately, because the answer to one says little about the others.

The first is whether many people use the library. A widely used library is easier to find, has more people reporting problems and is more likely to be understood by your colleagues. Use this to build your list of candidates. It does not show that the library is secure, because a popular package can still contain a vulnerability that nobody has fixed. If a popular candidate has a known problem that is still unresolved, find out how serious it is and whether it affects the way you would use the library before you adopt it.

The second is whether the library is still maintained. The OpenSSF Scorecard project, which rates open-source packages on a set of security checks, accepts that a mature utility can stay useful with very little change. A library that does one job well may have had few releases for years because there was nothing left to fix. So don't reject a library only because its last commit is old. Look at whether its maintainers still respond to reports of problems.

The third is whether there are known vulnerabilities. Scorecard's Vulnerabilities check looks for published security advisories that are still unresolved, in the package itself and in the packages it depends on. The second half matters because installing one library also installs everything it needs, so a flaw in one of those becomes a flaw in your program. Check the library's own dependencies as well as the library.

Once you have a candidate, prefer a stable release that is still supported, and judge whether its usefulness is worth the cost of trusting it and everything it brings with it.

### Scope and limits

This applies when a library would meet the need. If none does, or the only ones available are heavy, insecure or poorly established, a hand-built implementation can be the better choice. That is the "good reason" the position allows for, and it should be one you can state.

Scorecard's checks are one way to look at maintenance and vulnerabilities, and they are not the only one. A clean result on a check does not prove a package is safe, and an old commit date does not prove it is abandoned. Use the results as evidence for your own decision.

### Illustration

Editorial example. A team needs to parse a common file format. A widely used parsing library exists, but its newest release is two years old and a recent advisory is still open against one of the packages it depends on. The team does not drop it for being old, because the format is stable and little needs to change. They also do not adopt it because it is popular. They check whether the advisory affects the way they would use it, and whether the maintainers have said how it will be fixed. If the open advisory does affect them and no fix is planned, they look at the next candidate, and a hand-built parser is the last option, because it would have to be maintained by the team.

### Basis

**Owner.** The position: prefer a lightweight, efficient, secure and established library that meets the need, weigh community adoption alongside security, favour stable and secure versions, and avoid building an equivalent without a good reason.

**Source.** The OpenSSF Scorecard documentation supports two of the checks. [Maintained](https://github.com/ossf/scorecard/blob/315fcf486ec33d15721263037cf7d5394251e386/docs/checks.md#L409-L426) recognises that mature utilities can remain useful with little change. [Vulnerabilities](https://github.com/ossf/scorecard/blob/315fcf486ec33d15721263037cf7d5394251e386/docs/checks.md#L705-L717) checks for known unresolved advisories in the package and in its dependencies.

**Editorial inference.** Treating maintenance and vulnerabilities as separate questions, using adoption only to find candidates, and preferring a stable supported release whose usefulness justifies the trust and the cost of its dependencies is this repository's reading of the owner's decision. The advice to check whether an open advisory affects your use is also this repository's.
