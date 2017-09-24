# Cookbook

## Asserts

### Using command output in assert message.
Let's say a function was called, and the output should be included to help in debugging the test. This is the recommended way to do so.

`test_good_bad.sh`
```sh
#!/bin/bash
  
good() { echo "Wohoo!!"; }
bad() { echo "Booo :-("; return 123; }

test_functions() {
  # Naively hope that all functions return true.
  while read desc fn; do
    output=$(${fn} 2>&1); rtrn=$?
    assertTrue "${desc}: unexpected error (${rtrn}); ${output}" ${rtrn}
  done <<EOF
good() good
bad()  bad
EOF
}

. ~/lib/sh/shunit2
```

Testing the code show that the `bad` output is added to the `assertTrue` output.
```
$ ./test_good_bad.sh 
test_functions
ASSERT:bad(): unexpected error (123); Booo :-(

Ran 1 test.

FAILED (failures=1)
```

### Writing custom asserts
The following code is pulled from the unit tests of [log4sh][log4sh], and demonstrates the testing of various conversion patterns. The custom assert was written to reduce code duplication (think the [DRY](http://en.wikipedia.org/wiki/Don't_repeat_yourself) principle) for many tests in that codebase.

```sh
assertPattern() {
  msg=''
  if [ $# -eq 3 ]; then
    msg=$1
    shift
  fi
  pattern=$1
  expected=$2

  appender_setPattern ${APP_NAME} "${pattern}"
  appender_activateOptions ${APP_NAME}
  actual=`logger_info 'dummy'`
  msg=`eval "echo \"${msg}\""`
  assertEquals "${msg}" "${expected}" "${actual}"
}

testCategoryPattern() {
  pattern='%c'
  expected='shell'
  msg="category '%c' pattern failed: '\${expected}' != '\${actual}'"
  assertPattern "${msg}" "${expected}" "${pattern}"
}
```

## Misc

### Passing arguments to test script.
Passing command-line arguments to a test script is not a problem, as long as one small requirement is met. Before calling shunit2, use `shift` to shift all the command-line arguments off the stack.

`test_date_cmd.sh` -- The following code demonstrates proper usage.
```sh
#!/bin/bash
  
# Echo any provided arguments.
[ $# -gt 0 ] && echo "ARGC: $# 1:$1 2:$2 3:$3"

test_date_cmd() {
  ( date '+%a' >/dev/null 2>&1 )
  local rtrn=$?
  assertTrue "unexpected date error; ${rtrn}" ${rtrn}
}

# Eat all command-line arguments before calling shunit2.
shift $#
. ~/lib/sh/shunit2
```

Calling the command without arguments.
```
$ ./test_date_cmd.sh 
test_date_cmd

Ran 1 test.

OK
```

Calling the command with arguments.
```
#:3 1:a 2:b 3:c
test_date_cmd

Ran 1 test.

OK
```

### Writing tests for existing commands
Writing unit tests for a pre-existing binary is not much different than writing unit tests for functions. The only real difference is that you do not have the degree of flexibility of being able to rewrite the command to make testing of unique conditions easier.

If you would like to see an example of testing the **mkdir** command, look [examples/mkdir_test.sh](https://github.com/kward/shunit2/blob/master/examples/mkdir_test.sh).

[log4sh]: https://github.com/kward/log4sh