## What is a "Config Language"?  What Belongs on this Page?

Config languages let users provide parameters to software, usually at runtime.  For example:

- What port should a web server listen on?
- What optimization level should we pass to the compiler?  `-O0` for debug builds, or `-O2` for release?
- What kind of container or VM should a program run in?

This page is **editable**, so feel free to add links below.

Related surveys: [[Alternative Shells]] / [[Alternative Regex Syntax]]

## String-ish, Data-Only Languages

- The informal [INI file format](https://en.wikipedia.org/wiki/INI_file) is used by git for `.git/config`, and I believe Mercurial.
- XML started as a document language, but it's often used in IDE "project files", like Eclipse and Visual Studio.
  - XML has tags and attributes, but no arrays, integers, or booleans.


## Typed Data

These languages allow you to express structured data, but they don't

- [JSON](https://www.json.org/json-en.html), e.g. as used by npm in `package.json`.
- [YAML](https://yaml.org/) is very common in the cloud.
  - Almost all continuous integration / build services use it: sourcehut, Gitlab CI, Github Actions, Circle CI, Travis CI, etc.
  - Google App Engine uses it for `app.yaml`
  - Kubernetes uses it, often with Go Templates (e.g. Helm)
  - YAML has type confusion, e.g. the boolean `no` vs the string `"no"`.
- [sdlang](https://sdlang.org/) -- appears to be used by Oracle, Bank of America, etc.?


## Programmable Configuration

- Hay -- the only one that's embedded in a shell!
- UCL -- influenced on Nginx config
- HCL -- Hashicorp Configuration Language, used by Terraform for AWS.  Similar to UCL.
- Nix expressions
- Guile Scheme and GObjects
- Cue, Jsonnet, Starklark

- Proprietary / non-open-source: Google's BCL

