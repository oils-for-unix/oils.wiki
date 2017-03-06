I've mentioned to several people that Oil will have **tables**, and they will be influenced by the [[R language|https://www.r-project.org/about.html]] for statistical computing.

Why add tables to Oil?  The slogan I'm using is that **the output of "ls" and "ps" are both tables**.  It would be nice to have a uniform way of selecting columns (projection in relational algebra), filtering rows with boolean expression, sorting by a column, making histograms, etc.

Why will they be influenced by R?  Because R is a language built around tables (**data frames** in R terminology).  That is, it uses the data model of heterogeneous typed columns (contrast with Matlab, which is based on homogeneous vectors/matrices, and Mathematica, which is based on Lisp-like symbols).  It's

Although data frames have a scientific metaphor (rows are observations and columns are variables), they're still applicable to the shell.  Oil won't have advanced statistical functions, but it will very good at manipulating data.

Another way to think about it is that the Unix [[cut, join, paste, etc.|https://code.snipcademy.com/tutorials/linux-command-line/text-processing/cut-paste-join]] tools are all gross hacks that we'll subsume with a proper table data structure in Oil.

## SQL?

Another way I think of it is that **R is the only language without the ORM problem.**.  In many languages, it's common to map SQL tables, which use the relational model, to native objects in the language.

In R there is no impedance mismatch, because data frames look just like SQL tables.  There's even a popular R package called [[sqldf|https://cran.r-project.org/web/packages/sqldf/index.html]] that lets you use SQL syntax on data frames.

## Interactivity

Another interesting thing about R is that it's primarily an interactive language, much like shell.  This is in contrast to Python/Perl/Ruby/JavaScript.

R has good completion of function names, function arguments, and path names in its default REPL, unlike Python.


## Related

- Links
  - tidy data
  - Pandas
  - data.table, plyr, dplyr .  data frame.


## CSV

Design idea: have a convention of foo_data.csv and foo_metadata.csv/foo_schema.csv.  This gets around the R problem where it has to guess about the data type of a CSV column.  It often does a bad job (`stringsAsFactors=FALSE` should be the default).


