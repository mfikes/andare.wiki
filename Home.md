# Testing

You can test `andare` by running the `core.async` unit test suite within a self-hosted environment in Node.js. To do this, run `script/test-self-host`.

You can also test `andare` within other self host environments by checking out the code tree, setting things up to load from its source directories and requiring the test namespace. Here is an example with [Planck](http://planck-repl.org):

```
$ planck -qc src/main/clojure:src/test/cljs
cljs.user=> (require 'cljs.core.async.test-runner)

Testing cljs.core.async.pipeline-test
nil

Testing cljs.core.async.buffer-tests

Testing cljs.core.async.tests

Ran 41 tests containing 132 assertions.
0 failures, 0 errors.
```
