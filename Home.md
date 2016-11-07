# Testing

You can test Andare by running the `core.async` unit test suite within a self-hosted environment in Node.js. To do this, run `script/test-self-host`.

You can also test Andare within other self host environments by checking out the code tree, setting things up to load from its source directories and requiring the test namespace. Here is an example with [Planck](http://planck-repl.org):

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

# Updating with Latest `core.async`

1. Create a new git remote named `upstream` that points at https://github.com/clojure/core.async
2. Track upstream locally
3. Merge upstream into Andare master, taking Andare's `README.md` to resolve conflicts there.
4. Test as usual per https://github.com/mfikes/andare/wiki#testing
5. Commit as "Track upstream 0.2.xxx"

# Releasing

1. Update `project.clj` (and `README.md` if `core.async` version changed)
2. Update GitHub tag / release
3. `lein clojars deploy`


# Gotchas
A [problem](https://github.com/technomancy/leiningen/issues/2066) with leiningen plugin exclusions prevents use of andare with `lein figwheel`. Solutions are (1) add figwheel et al as a dependency, exclude core.async, and script fw yourself, (2) in your bootstrap load fn, have a special path for andare when it encounters core.async , or (3) run  `lein cljsbuild auto` until leiningen gets patched