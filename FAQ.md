# Testing

## How can I test code that calls "exit 0" or "exit 1"?
Wrap the code in ( ) chars to execute it in a sub-shell (e.g. https://github.com/kward/shflags/blob/master/shflags_public_test.sh#L51).

```shell
(
  FLAGS_HELP='this is a test'
  FLAGS "${flag}" >"${stdoutF}" 2>"${stderrF}"
)
```

# Shell specifics

## Can I have hyphen '-' characters in my test function names?
No, hyphens are not supported.

shUnit2 was designed to be as portable as possible, which means it tries to support POSIX wherever possible. Hyphens are not part of the POSIX standard for shells for the [Function Definition Command](https://pubs.opengroup.org/onlinepubs/9699919799/utilities/V3_chap02.html#tag_18_09_05) as a shell [Name](https://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap03.html#tag_03_235) requires characters from the [Portable Character Set](https://pubs.opengroup.org/onlinepubs/9699919799/basedefs/V1_chap06.html#tag_06_01).

# shUnit2 Internals
## How do the oneTimeSetUp() and oneTimeTearDown() functions work if they don't actually exist?
These functions are created as executables in the temporary directory that is created for each shUnit2 execution. When a shell script makes a call to a function, but that function doesn't exist, the shell will look in the current `PATH` for a command of the same name. This fact is taken advantage of by shUnit2 so that any provided function is called, but if they don't exist, no error is generated because a command of the same name also exists.

**Detail**

The `_shunit_mktempFunc()` ([L939](https://github.com/kward/shunit2/blob/master/shunit2#L939)) function generates stub functions that are written to disk as executables.

```shell
_shunit_mktempFunc() {
  for _shunit_func_ in oneTimeSetUp oneTimeTearDown setUp tearDown suite noexec
  do
    _shunit_file_="${__shunit_tmpDir}/${_shunit_func_}"
    command cat <<EOF >"${_shunit_file_}"
#! /bin/sh
exit ${SHUNIT_TRUE}
EOF
    command chmod +x "${_shunit_file_}"
  done

  unset _shunit_file_
}
```

The function is called as part of the main of shUnit2 during startup ([L1302](https://github.com/kward/shunit2/blob/master/shunit2#L1302)) to create the stub executables.