(work in progress)

### Test If Your Scripts Parse

If you have a big repo of shell scripts, a quick and easy test for "smoke test" for compatibility is:

```
find . -name '*.sh' | xargs -- osh -n
```

This will attempt to parse all the files.

### Enable Strict Mode

If you want more errors out of OSH, put this at the top of your shell scripts:

```
shopt -s all:strict
```

To remain compatible with other shells:

```
shopt -s all:strict 2>/dev/null || true
```

