# vobik examples

Worked examples for vobik: each one shows a small input with a spf guard problem and the exact report it produces.

## Example 1

```
$ vobik sample1.txt
vobik: record 1: ok (spf guard)
```

Exit status: 0.

## Example 2

```
$ vobik sample2.txt
vobik: record 2: warn (spf guard)
```

Exit status: 1.

## Example 3

```
$ vobik sample3.txt
vobik: record 3: warn (spf guard)
```

Exit status: 1.

