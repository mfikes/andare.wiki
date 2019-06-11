# Updating with Latest `core.async`

1. Create a new git remote named `upstream` that points at https://github.com/clojure/core.async
2. Track upstream locally
3. Merge upstream into Andare master, taking Andare's `README.md` to resolve conflicts there.
4. Test as usual using, `lein test`, `lein cljsbuild once, open script/runtests.html`, `lein tach lumo|planck` 
5. Commit as "Track upstream 0.2.xxx"

# Releasing

## Clojars

1. Update `project.clj` (and `README.md` if `core.async` version changed)
2. Update GitHub tag / release
3. `lein deploy clojars`

## NPM

1. Update `package.json` to reflect current release version
2. (Optional) `npm pack` and check package contents that would be deployed
3. `npm publish`

# Gotchas
A [problem](https://github.com/technomancy/leiningen/issues/2066) with leiningen plugin exclusions prevents use of andare with `lein figwheel`. Solutions are (1) add figwheel et al as a dependency, exclude core.async, and script fw yourself, (2) in your bootstrap load fn, have a special path for andare when it encounters core.async , or (3) run  `lein cljsbuild auto` until leiningen gets patched