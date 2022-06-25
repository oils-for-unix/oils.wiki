## What is a "Config Language"?  What Belongs on this Page?

Config languages let users provide parameters to software, usually at runtime.  For example:

- What port should a web server listen on?
- What optimization level should we pass to the compiler?  `-O0` for debug builds, or `-O2` for release?
- What kind of container or VM should a program run in?

This page is **editable**, so feel free to add links below.

Related surveys: [[Alternative Shells]] / [[Alternative Regex Syntax]]

## Programmable Internal DSLs

- Hay -- the only one that's embedded in a shell!


## String-ish, Data-Only Languages

- The informal [INI file format](https://en.wikipedia.org/wiki/INI_file) expresses key-value pairs in sections.
  - It's used by git for `.git/config`, and I believe Mercurial.
- [XML][] started as a document language
  - But it's often used in IDE "project files", like Eclipse and Visual Studio.
  - [XML][] has tags and attributes, but no arrays, integers, or booleans.
- [YAML](https://yaml.org/) is (surprisingly) the de facto control plane language of the cloud.
  - Although it has JSON-like types, it's arguably string-ish because it has type confusion, e.g. the boolean `no` vs the string `"no"`.
  - Almost all continuous integration / build services use it: sourcehut, Gitlab CI, Github Actions, Circle CI, Travis CI, etc.
  - Google App Engine uses it for `app.yaml`
  - Kubernetes uses it, often with Go Templates (e.g. Helm)

[XML]: https://en.wikipedia.org/wiki/XML

## Typed Data

These languages allow you to express structured data, but they don't

- [JSON](https://www.json.org/json-en.html), e.g. as used by npm in `package.json`.
https://toml.io/en/
- [TOML](https://toml.io/en/) looks a bit like an .INI file, but it has JSON-like types.
- [sdlang](https://sdlang.org/) -- appears to be used by Oracle, Bank of America, etc.?

## Programmable String-ish Languages

Often used for metaprogramming

- Go templates.
- M4 is used by autotools.
- CMake is used to generate Make and Ninja files.

## Programmable Typed Data

- UCL -- influenced on Nginx config
- HCL -- Hashicorp Configuration Language, used by Terraform for AWS.  Similar to UCL.
- [UCG](https://ucg.marzhillstudios.com/) -- Universal Grammar for Configuration.
  - It's designed to solve the "templating" problem for JSON, YAML, etc.
  - Who uses it?
- Nix expressions
- Guile Scheme and GObjects
- Cue, Jsonnet, Starklark
- Dhall

- Proprietary / non-open-source: Google's BCL


### Hill I Will Die On: Non-Turing-Complete Config Languages Have No Useful Engineering Properties

* Side effects are the thing that matter, not computation.
  * TODO: comment links

* Analogy: a language being context-free has no useful engineering properties.  If you think that is true, then you probably misunderstand what context-free means.
  * In contrast, a language being regular has a very useful engineering property: it can be recognized with a NFA or DFA: in constant space and in O(N) time, where N is the input length.
  * All "real" parser generators have holes that make them



