**How can I test code that calls "exit 0" or "exit 1"?** Wrap the code in ( ) chars to execute it in a sub-shell. E.g. https://github.com/kward/shflags/blob/master/shflags_public_test.sh#L51,

```shell
(
  FLAGS_HELP='this is a test'
  FLAGS "${flag}" >"${stdoutF}" 2>"${stderrF}"
)
```