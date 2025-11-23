---
title: 'Go testing vol. 1'
tags: [Go, Testing]
---

## Go testing

 - [Standard testing package for unit tests](#standard-testing-package-for-unit-tests)
     - [Very basic unit test](#very-basic-unit-test)
     - [Log progress of unit test](#log-progress-of-unit-test)
     - [Failing unit test](#failing-unit-test)
     - [Skip that test](#skip-that-test)
     - [Short test](#short-test)
     - [Sub-test](#sub--test)
 - [Using testify package for assertions](#using-testify-package-for-assertions)
 - [Using testify package for mocking](#using-testify-package-for-mocking)

---

---

### Standard testing package for unit tests

Standard [`testing` package](https://pkg.go.dev/testing@go1.25.0) offers IMHO all the basic features one
might need to start proper unit testing of almost any project. Because `testing` package offers a lot,
we will go through many smaller topics in the following subsections.


#### Very basic unit test

Imagine we have a simple project `github.com/Radek-Pysny/scalc` with `internal/pkg/calc/add.go` file,
in which is `Add` function to be covered by unit tests.

If one would like to start unit testing, here are requirements:
1. Go toolchain available
2. Unit test has to be in a file which name ends with `_test.go` (e.g., `add_test.go`).
   But also it cannot start with `.` nor `_` (e.g., `.add_test.go` or `_add_test.go` might be ignored).
3. Package of the file can be either common package name (e.g., `calc`),
   so both public and private identifiers of that particular package are available.
   If that file should be touching just public identifiers,
   its package should be suffixed by `_test` (e.g., `calc_test`).
4. Each unit test consists of single public function with `Test`-prefixed name,
   that accepts single parameter of type `*testing.T` (it is idiomatic to name it `t`).

For example, in file `internal/pkg/calc/add_test.go` should be the following content:

```go
package calc_test

import (
    "testing"
    
    "github.com/Radek-Pysny/scalc/internal/pkg/calc"
)

func Test_Add_bothZeroes(t *testing.T) {
    returned := calc.Add(0, 0)
    
    if returned != 0 {
        t.Errorf("expected %d, but got %d as result", 0, returned)
    }
}
```

Now we have written very basic test, but we need to run it. There are several ways how to run the test.
Some ways are mentioned here:
1. Go to directory, where is located the file under test (e.g., `internal/pkg/calc`),
   and execute `go test` to run all tests located only in the current directory.
   This is so-called local directory mode.
2. Explicitly passing one or more full package paths, e.g. `go test github.com/Radek-Pysny/scalc/internal/pkg/calc`.
   Multiple package paths are whitespace-separated.
3. Enter the root level of your project, and execute `go test ./...` to run test in the current directory
   and all its subdirectories recursively.

One can also constraint the set of unit tests by using `-run` option and passing there RegEx of unit test function.
So, one can run:
1. `go test github.com/Radek-Pysny/go-tests/tests/unit -run ^TestVer.{2}se$`
2. `go test ./... -run ^TestV[re]+bose$`

Mind that when utilizing subtests, then there are two separate RegEx patterns with `/` as separator, where
the RegEx before `/` is for matching of test name, while RegEx after `/` is for macthing of subtest title.
Here is one small example.

```shell
go test ./... -run ^TestVerbose$/fl.*-part^$
```

#### Log progress of unit test

Imagine, you write complex test scenario that deserves logging of progress when the tests are running in verbose mode
(include `-v` option to enable verbose mode of the test runner) or when your unit test fails. 
As an example of complex test scenario can be e.g. some integration test that packs several steps to produce something
reasonable. One might simply utilize methods of `t.Log` and `t.Logf`. See the following example for inspiration:

```go
func TestVerbose(t *testing.T) {
	t.Run("flat-part", func(t *testing.T) {
		t.Log("starting the complex test")

		// ...
	})

	t.Run("loop-part", func(t *testing.T) {
		for i := range 10 {
			t.Logf("will run %dth step", i)

			// ...
		}
	})
}
```

Mind that logs are print on stdout on when the test fails or when you explicity request verbose mode by `-v` option.


#### Failing unit test

When using standard `testing` package, one has to write yourself branching (or helper functions) where is explicitly
mark the current test (or subtest) as failed using one of the following methods:
1. `t.Fail()` — mark the test as failed
2. `t.Error("error message")` — mark the test as failed + print constant message
3. `t.Errorf("because of %d != %d", 42, 101)` — mark the test as failed + print formatted message
4. `t.FailNow()` — mark the test as failed + stop immediately

Perhaps, one will never need it, but `t.Failed()` is a predicate that return true when the current (sub)test
is already marked as failed. It is not that useful often, but perhaps, it might fit some specific needs.

The following test will fail for sure:

```go
func Test_failingForSure(t *testing.T) {
    t.Fail()
    if t.Failing
    if 42 != 101 {
        t.Errorf("format %d/%d", 42, 101)
    }
}
```


#### Skip that test

Imagine, you have some particular unit test that should not be run for some time. Perhaps it is flaky test, or it is
broken right now due to some external dependency, or it just takes too long to be finished. For that case, one might
use one of the following methods:
1. `t.SkipNow()`
2. `t.Skip("flaky test")`
3. `t.Skipf("this test can take between %v and %v", 5*time.Second, 5*time.Minute)`


#### Short test

Go test runner has a special `-short` option that might be useful for separation of short and long unit tests.
The trivia is really simple. The `t.Short()` method will return true iff the test runner got `-short` option.

```go
func Test_shortOne(t *testing.T) {
    if !t.Short() {
        t.Skip("short test")
    }
    
    err := fut()
    
    if err != nil {
        t.Errorf("unexpected error: %v", err.Error())
    }
}

func Test_longOne(t *testing.T) {
    if t.Short() {
        t.Skip("long test")
    }
    
    // ... parsing of huge CSV from S3 service and checking it ...
}
```

As one might expect, those two tests will never run together.


#### Sub-test

Sometimes, writing unit tests can be repetitive, so sharing some parts is feasible. Subtests might be helpful in
packing similar test scenarios together. The following approach might be used for stateful test scenario divided
into several steps:

```go
func Test_scenario(t *testing.T) {
    t.Run("loading-ficture", func(t *testing.T) {
        // ...
    })
    
    t.Run("test-initial-state", func(t *testing.T) {
        // ...
    })
    
    t.Run("add-and-test", func(t *testing.T) {
        // ...
    })
    
    t.Run("remove-and-test", func(t *testing.T) {
        // ...
    })
}
```

As one might expect, there are four subtests in the previous code snippet, while each subtest is started by
call of `t.Run` with name of that subtest and function/closure that does the hard work.

This was not the only way how to utilise subtests. The other approach is so-called table-based testing:

```go
func Test_tableBased(t *testing.T) {
    testCases := []struct{
        title    string
        input    int
        expected float64
    }{
        {title: "one", input: 1, expected: 1.21},
        {title: "two", input: 2, expected: 2.42},
        {title: "zero", input: 0, expected: 0.25},
        {title: "negative-one", input: -1, expected: 0.021},
    }
    
    for _, tc := range testCases {
        t.Run(tc.title, func(t *testing.T) {
            // ...
        })
    }
}
```

On the previous code snippet, `testCases` is the table with each record/row defining input for the single subtest,
while all the subtests are sharing test handling code.


---

### Using testify package for assertions

- assert × require
- introduction of some more commonly used assertions
- some less commonly used assertions


---

### Using testify package for mocking

- mocks × stubs × fakes × dummies
- mockery generator
- pattern matching of mock calls
- mock expectations
- call count of mock
- caveats ...
