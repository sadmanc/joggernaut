# Docker rebuilds dependencies after a source edit

Pick two builds of one image, target and platform on the same kind of
runner. Check the base digest, build arguments and dependency inputs for
changes without printing their values. Read only the BuildKit timing and
cache status lines needed. An imported cache can still miss the expensive
layer. Trace that layer's inputs back through its stages to the first miss.

## What would make the next build faster?

- **Every fresh builder starts cold.** Check whether the builder already
  keeps layers locally. Where the builder supports it, an existing
  `docker/build-push-action` step can import and export a GitHub Actions
  cache. For an image named `api`, use `cache-from: type=gha,scope=api`
  and `cache-to: type=gha,scope=api,mode=max`. Review what intermediate
  layers would leave the runner first. If they contain private material
  or a new reader could access them, stop. Never add credentials or
  broaden permissions to make a cache work.
- **One image stays warm only until another builds.** With `type=gha`,
  independent exporters using the default `buildkit` scope can overwrite
  each other. Look for A building, B exporting to the same scope, then A
  missing with unchanged inputs on the same ref. Give each independent
  image a stable scope on both import and export. Keep intentional shared
  imports. Check eviction and total cache size before adding more scopes.
- **A source edit reruns the install.** Look for `COPY . .` before the
  install. If it only needs manifests and a lockfile, copy those first,
  install, then copy the source. Include workspace manifests, patches and
  any files install hooks read. If a hook reads the app, keep its inputs
  in place. Never move a test above the source it checks.

## Prove the layer still changes when it should

Change one thing at a time. On a source-only edit, check that the install
hits and the changed code reaches the image. Try a previously uncached
dependency revision. Check that the install runs and the image contains
the new dependency. A return to a version already cached can hit.
Use a clean build of the same revision as a control. Keep every check,
including the image tests. If either probe fails, restore the old build.

Compare equivalent cold and warm runs separately and include both in
the result. Count import, build, export and push time together without
double-counting overlapping steps. Report the change in the last required
finish separately from the sum of build times across images.
