# nuxog-subject-lint examples

Worked examples for nuxog-subject-lint: each one shows a small input with a subject lint problem and the exact report it produces.

## Example 1

```
$ nuxog-subject-lint sample1.txt
nuxog-subject-lint: address 1: warn (subject lint)
```

Exit status: 1.

## Example 2

```
$ nuxog-subject-lint sample2.txt
nuxog-subject-lint: address 2: warn (subject lint)
```

Exit status: 1.

## Example 3

```
$ nuxog-subject-lint sample3.txt
nuxog-subject-lint: address 3: fix (subject lint)
```

Exit status: 1.

