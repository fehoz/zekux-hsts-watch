# zekux-hsts-watch examples

Worked examples for zekux-hsts-watch: each one shows a small input with a hsts watch problem and the exact report it produces.

## Example 1

```
$ zekux-hsts-watch sample1.txt
zekux-hsts-watch: request 1: ok (hsts watch)
```

Exit status: 0.

## Example 2

```
$ zekux-hsts-watch sample2.txt
zekux-hsts-watch: request 2: warn (hsts watch)
```

Exit status: 1.

## Example 3

```
$ zekux-hsts-watch sample3.txt
zekux-hsts-watch: request 3: ok (hsts watch)
```

Exit status: 0.

