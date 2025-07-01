## Shell Test Suites

- [[Oils Spec Tests]]
  - with a couple files from `toysh` -- more could be imported from Landley's blog
- [Smoosh Test Suite](https://github.com/mgree/smoosh/tree/master/tests/shell) (run by Oils)
- `brush` test suite is specified in YAML, and uses bash as an **oracle**
  - <https://github.com/reubeno/brush/tree/main/brush-shell/tests/cases>
- toybox tests
  - one big file with `testing` function ? <https://github.com/landley/toybox/blob/master/tests/sh.test>
    - includes `$BROKEN` annotation
  - although there are more at <https://landley.net/notes.html>
- `sush` tests - some code from GNU bash test suite?
  - <https://github.com/shellgei/rusty_bash_test/blob/main/test.bash>
- GNU Bash Test Suite
  - <https://github.com/bminor/bash/tree/master/tests>
  - `sh run-all` - <https://github.com/bminor/bash/blob/master/tests/run-all>
- OpenBSD ksh test suite
  - <https://github.com/openbsd/src/tree/master/regress/bin/ksh>  (link from `tleguern`)



bash has per-file tests like this:

```
${THIS_SH} ./appendop.tests > ${BASH_TSTOUT} 2>&1
diff ${BASH_TSTOUT} appendop.right && rm -f ${BASH_TSTOUT}
```


## App Test Suites

- Koichi recommends <https://github.com/akinomyoga/ble.sh/blob/master/lib/test-bash.sh>
  - which seems to test bash, not just `ble.sh`. -> These are the tests for Bash bugs in the past and the behavioral changes in Bash. These might be used to observe the incompatible changes in Bash and also to observe past bugs of Bash.
- bash-completion test suite
  - run by `brush`

## Test Data Formats

It would be nice to have something uniform...

- Oils uses a custom format based on shell - https://github.com/oils-for-unix/oils/wiki/Spec-Tests
- Smoosh uses `CASE.test CASE.out CASE.err` files, which is similar in concept - https://github.com/mgree/smoosh/tree/master/tests/shell
- brush uses YAML (no assertions because they are oracle tests)
- toysh?



## Idea for Common Format

- JSON that can be re-exported to `CASE.test CASE.out CASE.err` with `jq`
  - JSON can be imported from other test suites
- and use `yq` to print it as YAML -- for readability


I think it should be a FLAT list of records, with TAGS.

### Schema for Tests

ALL are optional?

* code_str
* sh_dialect  = this could be POSIX sh, bash, etc.
* assertions: []
  * {shell1, stdout, stderr, status}
  * {shell2, stdout, stderr, status}
  * {tags: ["mksh", "mksh2"], stdout, stderr, status}
  * {shell_regex, stdout, stderr, status}
* tags:
  * "failures_allowed" ?
  * oils_file: "assign-extended"

### Schema for Results

For all of the following

* actual - for analyzing runs!!
  * {sh_name, stdout, stderr, status}


### Runtime

* each test runs in a clean temp dir?
* `$SH` vs. `$TEST_SHELL`


### jq or xq commands

TODO



## XML with attributes better?

* we tag STDOUT STDERR assertions with different shells ...
  * could be `mksh="1" osh="1"`
  * or shells="mksh osh"
* and then you can tag the ACTUAL text too

XML might be better for rendering to HTML.

No - XML is more ambiguous about whitespace.

JSON seems better.

