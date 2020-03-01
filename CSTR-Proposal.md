Related: [[TSV2 Proposal]]

[Issue 582](https://github.com/oilshell/oil/issues/582) is to implement CSTR

# Intro

Rationale: `ls --escaped` and `stat` print filenames with `0xFF` bytes differently!   We want to document and formalize this small format.

## Naming

CSTR doesn't stand for anything; it's basically short for "C String".  It's spelled a bit like JSON>

## Diff from JSON

It could be easier to describe CSTR as a "diff" from the JSON string format.

- Take a JSON string `"foo bar\n"`
- Change double quotes to single quotes: `'foo bar\n'`
- And add the ability to express bytes: `'foo bar \xFF \n'`.  We should probably keep the ability to express code points like `\u00FF`.

## Parser

## Printer

- If it doesn't know the encoding, it will always print `\x00` for non-printable characters.
  - Common special cases: `\t \r \n`.  Not sure about `\0`.
- If it does know the encoding, it can print code points like `\u1234`.

## Relation to TSV2

CSTR is a subset of TSV2.  TSV2 might not be implemented in Oil v1, but CSTR is necessary for basic shell functionality like displaying filenames and `argv` arrays.


