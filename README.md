# :scream: Scary Strings! :scream:

**Flag potentially dangerous API calls** in source code, a.k.a. lines containing **_scary strings_** from a security perspective!

## Overview
This repository contains a list of strings (usually function names) that are relevant to security auditing, usually because
they perform a sensitive operation like changing the state of a database or accessing the filesystem.

In addition to technology-specific wordlists, there `comments` folder contains strings likely to be related to
developer notes left in source code.

### For Hackers
Search for these strings and generate ideas for hacking. Maybe you can spot where the database is being modified and work
your way backward to finding a SQL injection. Maybe a 'TODO' message reveals a bug that the devs didn't fix. The possibilities
are endless. Save yourself time and repetitive-stress injury by jumping to the dangerous parts of the app. This collection
of wordlists will show you all thermal exhaust ports on the Death Star so you don't have to explore the whole thing.

### For Developers
Scanning for these strings is a good way to improve the security of your app. Typically there are good practices and patterns
for doing things safely according to the language you're using. If you can verify that such function calls are handled safely, 
great! Your app is more secure than when you started.

## Usage

Each file is one search term per line. Every directory also has an `all` file
that merges its subcategories (regenerate with `make`).

```sh
# Fixed-string search for every Go scary string, with line numbers
rg -n -F -f wordlists/go/all path/to/repo

# Same with grep
grep -rnF -f wordlists/python/all --include='*.py' path/to/repo

# Whole-word matches only, to cut noise from short names like `exec`
rg -n -w -F -f wordlists/php/os_command_execution path/to/repo

# Count hits per term to find hot spots
rg -o -N -F -f wordlists/javascript/dom-xss src | sort | uniq -c | sort -rn

# Lint suppressions and developer comments are language-agnostic
rg -n -F -f wordlists/linters/all -f wordlists/comments/all .
```

`wordlists/web` holds HTTP error strings for black-box testing: load it into
Burp's match/grep settings to flag responses that leak stack traces.

For reusable named patterns, see [gf](https://github.com/tomnomnom/gf) and its
[examples](https://github.com/tomnomnom/gf/blob/master/examples/sec.json); the
lists here can be dropped into a gf pattern's `patterns` array.

### Wordlists

<!-- To update:
:r!tree -d wordlists
-->
```
wordlists
├── blockchain
│   ├── cosmossdk
│   ├── evm
│   ├── solana
│   └── sui
├── c
├── comments
├── cpp
├── cryptography
├── go
├── java
├── javascript
├── linters
├── llm
│   └── slopsquat
│       ├── fake
│       │   ├── javascript
│       │   └── python
│       └── unofficial
│           └── go
├── lotp
├── lua
├── misc
├── perl
├── php
├── python
├── ruby
├── rust
├── secrets
└── web
```

## Sources

Most of the entries in the wordlists come from my work experience as a security engineer
and penetration tester. References for some of these choices can be found in the git commit
history as well as the project's GitHub Issues.

For many programming of the supported programming languages, the lists come from well-known hacking books
listed below. Note that these books were published in 2011 so some of the information may be dated.

- The [Web Application Hacker's Handbook](http://mdsec.net/wahh/).
- [The Art of Software Security Assessment](https://www.oreilly.com/library/view/the-art-of/0321444426/).

## Similar projects

- [awesome-list-of-secrets-in-environment-variables](https://github.com/Puliczek/awesome-list-of-secrets-in-environment-variables)
- [Capslock](https://github.com/google/capslock) (Go capability analysis; source of several Go lists)

- [SecLists](https://github.com/danielmiessler/SecLists)
- [Assetnote Wordlists](https://wordlists.assetnote.io/)
- [fuzz.txt](https://github.com/Bo0oM/fuzz.txt)
- [FuzzDB](https://github.com/fuzzdb-project/fuzzdb)
- [PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)
