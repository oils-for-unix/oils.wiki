## What is a "Config Language"?  What Belongs on this Page?

Config languages let you provide parameters to software, usually at runtime.  For example:

- What flags should we pass to an executable?
  - `--port 80` to a web server, or `--port 8080`?
  - `-O0` to a compiler for debug builds, or `-O2` for release builds?
- What environment variables?  `PATH`, `PYTHONPATH`, etc.
- What kind of container or VM should a program run in?
- How should a program be scheduled?  (both locally and remotely)

This page is organized by **least** expressive to **most** expressive:

1. Languages for String Data
1. Languages for Typed Data
1. Programmable String-ish Languages
1. Programmable Typed Data
1. Internal DSLs in General Purpose Languages

This doesn't imply anything about what solution you should use!

Oils is on the right of that spectrum: [Hay Ain't YAML - Custom Languages for Unix Systems][hay-doc].  It's the only config language embedded in a shell!  It uses a staged evaluation model.

[hay-doc]: https://www.oilshell.org/release/latest/doc/hay.html


This page is **editable**, so feel free to add links below.  And feel free to add notable usages, especially under *Who Uses it?*


## Languages For String Data

- The informal [INI file format](https://en.wikipedia.org/wiki/INI_file) expresses key-value pairs in sections.
  - It's used by git for `.git/config`, and I believe Mercurial.
  - the [Desktop Entry Specification](https://specifications.freedesktop.org/desktop-entry-spec/latest/value-types.html) is a widely used formal extension; particularly note [locale strings](https://specifications.freedesktop.org/desktop-entry-spec/latest/localized-keys.html).
- [XML][] started as a document language
  - But it's often used in IDE "project files", like Eclipse and Visual Studio.
  - It has a model of tags and attributes, but no arrays, integers, booleans, etc.
    - But if an [XML schema](https://en.wikipedia.org/wiki/XML_Schema_(W3C)) is specified, it may provide such features.
- [YAML][] is (surprisingly) the de facto control plane language of the cloud!
  - Since it also supports object serialization, unsafe deserialization is possible.
  - Although it has JSON-like types, it's arguably string-ish because it has type confusion, e.g. the boolean `no` vs the string `"no"`.
  - Almost all continuous integration / build services use it: sourcehut, Gitlab CI, Github Actions, Circle CI, Travis CI, etc.
  - Google App Engine uses it for `app.yaml`
  - Kubernetes uses it, often with Go Templates (e.g. Helm)
  - One of the original creators wrote a [blog post in 2020](https://yaml.com/blog/2020-12/in-the-beginning/) with some of YAML's early history.
- [NestedText][] is visually similar to YAML, but "it only supports one scalar type: strings."
  - "As such, quoting strings is unnecessary, and without quoting there is no need for escaping."
  - It's one of a few formats used by [Parametrize From File](https://github.com/kalekundert/parametrize_from_file).
- Some languages support a limited subset of shell variable syntax. Assignments can refer to previously-defined variables simply, or perhaps with limited extensions.
  - [environment.d files](https://www.freedesktop.org/software/systemd/man/environment.d.html) support `:+` and `:-`

[XML]: https://en.wikipedia.org/wiki/XML
[YAML]: https://yaml.org/
[NestedText]: https://nestedtext.org/

## Languages For Typed Data

These languages allow you to express structured and dynamically typed data, but they aren't programmable.  

- [JSON](https://www.json.org/json-en.html) is derived from JavaScript, but it's now available in almost every language.  It's used by node.js in `package.json`.
  * *JavaScript Object Notation is a lightweight data-interchange format. It is easy for humans to read and write. It is easy for machines to parse and generate.*
  * [JSON5](https://json5.org/) is an extension of JSON that allows trailing commas and comments, among other things. Used by Chromium, Next.js, WebStorm, etc.
  * [JSONC](https://github.com/microsoft/node-jsonc-parser) a more minimal extension which only adds comments. Used by VS Code and Deno.
- [TOML](https://toml.io/en/) looks like an .INI file, but it has JSON-like types.  It's used by Rust in `Cargo.toml`.
  * *A config file format for humans.  TOML aims to be a minimal configuration file format that's easy to read due to obvious semantics.*
- [p-list](https://en.wikipedia.org/wiki/Property_list) is a family of formats used to store serialized objects on [NeXTSTEP]-derived systems. In particular, Apple tools widely use it for configuration.
- [sdlang](https://sdlang.org/) -- appears to be used by Oracle, Bank of America, etc.?
  * *SDLang is a simple and concise way to textually represent data. It has an XML-like structure – tags, values and attributes – which makes it a versatile choice for data serialization, configuration files, or declarative languages. Its syntax was inspired by the C family of languages*
- [kdl](https://kdl.dev/) -- a close relative of SDLang with a specification and a nice looking website.
- [ron](https://github.com/ron-rs/ron) -- simple readable data serialization format that looks similar to Rust syntax

## Programmable String-ish Languages

- [Go templates](https://pkg.go.dev/text/template) are for arbitrary text and HTML.
  - They are often used to generate variants of a [YAML][] file.
- M4 is used by autotools to generate shell and Make.
- CMake generates Make and Ninja files.

## Programmable Typed Data

- [Cue][]
  - *Validate, define, and use dynamic and text-based data*
  - [The Logic of CUE](https://cuelang.org/docs/concepts/logic/) -- *Types are Values; The Value Lattice*
  - [CUE History](https://cuelang.org/docs/about/#history) -- *Although it is a very different language, the roots of CUE lie in GCL, the dominant configuration language in use at Google. It was originally designed to configure Borg, the predecessor of Kubernetes.*
  - Who uses it?
- [Dhall][]
  - *Dhall is a [programmable configuration language](https://docs.dhall-lang.org/discussions/Programmable-configuration-files.html#) that you can think of as: JSON + functions + types + imports*
  - Note: [Dhall isn't turing complete, but this restriction has no useful engineering properties](https://lobste.rs/s/gcfdnn/why_dhall_advertises_absence_turing).
    - Unconstrained side effects are the thing that matter for configuration, not computation.
  - Who uses it?
- [HCL][] (Hashicorp Configuration Language) is used by Terraform for AWS.  Similar to UCL.
  - *HCL is a toolkit for creating structured configuration languages that are both human- and machine-friendly, for use with command-line tools. Although intended to be generally useful, it is 
- [Jsonnet](https://jsonnet.org/) - *The Data Templating Language*.
  - *Generate config data; Side-effect free; Organize, simplify, unify; Manage sprawling config*
- [Nickel](https://nickel-lang.org/) -- influenced by Nix, but it's independent of an application.
  - *Write complex configurations. Modular, correct and boilerplate-free*
  - *Merge; Verify & Validate; Reuse*
- [Nix Expression Language](https://nixos.wiki/wiki/Nix_Expression_Language) is used to write Nix package definitions.
- [Pkl](https://pkl-lang.org/) – "An embeddable configuration language which provides rich support for data templating and validation. It can be used from the command line, integrated in a build pipeline, or embedded in a program."
- [Starlark][]
  - *Starlark is a [dialect of Python] intended for use as a configuration language. It was designed for the [Bazel](https://bazel.build/) build system*
- [UCG][] (Universal Grammar for Configuration) is designed to solve the "templating" problem for JSON, YAML, etc.
  - *Templates can be difficult to manage without introducing hard to see errors in the serialization format they are generating. Most templating engines aren't aware of the format they are templating*
  - Who uses it?
- [UCL][] (Universal Configuration Language)
  - *UCL is heavily infused by [nginx](https://en.wikipedia.org/wiki/Nginx) configuration as the example of a convenient configuration system. However, UCL is fully compatible with JSON format and is able to parse json files.*
  - Who uses it?
primarily targeted towards devops tools, servers, etc.*
- [ytt](https://carvel.dev/ytt) (YAML Templating Tool)
  - template and patch YAML and text files using Starlark for flow control
  - modular, hermetic, deterministic, side-effect free
  - guaranteed valid YAML output (handles value escaping and indentation); aware of YAML structure
  - Who uses it?
    - originally designed by VMware for Carvel — packaging, distribution, and deployment for Kubernetes

Proprietary / non-open-source: Google's BCL

[Cue]: https://cuelang.org/
[Dhall]: https://dhall-lang.org/
[HCL]: https://github.com/hashicorp/hcl
[Starlark]: https://github.com/bazelbuild/starlark
[UCG]: https://ucg.marzhillstudios.com/
[UCL]: https://github.com/vstakhov/libucl


## Internal DSLs in General Purpose Languages

- [Hay Ain't YAML - Custom Languages for Unix Systems][hay-doc].  The only config language that's embedded in a shell!  It uses a staged evaluation model.
  - *Oil adds the missing declarative part to shell.*
  - *We need a better control plane language for the cloud.*
  - *Distributed systems are just code and data / processes and files*.  We avoid introducing concepts that don't compose.
- [G-Expressions](https://guix.gnu.org/manual/en/html_node/G_002dExpressions.html) in Guile Scheme are used by the [Guix](https://guix.gnu.org/) distro
- [Ruby][] blocks in Vagrant, Rake, etc.
- [Tcl][] commands can also be used to define data.
  - [Data Definition and Code Generation in Tcl](https://www.tcl-lang.org/community/tcl2004/Tcl2003papers/duquette.pdf) (2003, PDF)


[Ruby]: https://www.ruby-lang.org/en/
[Tcl]: https://en.wikipedia.org/wiki/Tcl


## Links

* Related surveys
  * [[Alternative Shells]]
  * [[Alternative Regex Syntax]]
* Notes on Oil: [[Config Dialect]] / [[Hay]]
* [lobste.rs thread on Hay, with more comparisons](https://lobste.rs/s/phqsxk/hay_ain_t_yaml_custom_languages_for_unix)


