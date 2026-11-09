# Slop Squatting wordlists

The wordlists here can be used to help with supply-chain security,
e.g. with a linter like depguard (https://golangci-lint.run/docs/linters/configuration/#depguard).

The entries here don't mean that a package is bad necessarily, but that
it is not preferable. This might be because there's a more official,
modern, or well-maintained version of the package that is probably
a safer default.

- `fake/`: package names LLMs hallucinate. Some have since been registered,
  by researchers or attackers, so installing them may "work".
- `unofficial/`: real packages that are unofficial, deprecated, or
  superseded (e.g. by the standard library).

https://en.wikipedia.org/wiki/Slopsquatting
