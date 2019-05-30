* Related: [[TSV Proposal]]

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
cat tasks.tsv2 | each -parallel $num_procs (...) {
  echo $name $age
}
```

Is that hard to parse?

