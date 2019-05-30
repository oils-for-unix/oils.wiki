* Up: [[Structured Data in Oil]]
  * Related: [[TSV2 Proposal]]


Idea:

```
cat tasks.tsv2 | each (...) {
  echo $name $age
}


cat tasks.tsv2 | each (_, name Str, age Int, _) {  # extract 2 of 4 columns, assert that there are 4
  echo $name $age
}

```

* how do you specify parallelism?

```
cat tasks.tsv2 | each -parallel 4 (...) {
  echo $name $age
}
```

Is that hard to parse?


## Other options

`each --verbose` or `each --ui` -- show progress!  Enable cancellation?

