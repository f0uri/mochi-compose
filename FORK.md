# Why this fork exists

Forked from `feice11/mochi-compose` at tag `v0.6.6` (Apache-2.0). One change, in
`mochi-compose/src/commonMain/kotlin/ui/feice/mochi/effect/glass/MochiBackdrop.kt`:

- `rememberMochiBackdrop(backdrop: Backdrop)` - a public factory for a backdrop the caller owns.
- `SnapshotBackdrop` and `rememberSnapshotBackdrop(image)` - a backdrop drawn from a picture, for a
  surface that covers the page it wants to sample.

The reason is structural, not a preference. The layer-based `rememberMochiBackdrop` records a subtree
of the composition. A surface that covers that subtree - a full-height sheet - cannot use it: the
recording contains the sampler and the render tree recurses (on the emulator this is a native crash in
`libhwui` inside `RenderNode::prepareTreeImpl`). Upstream's own sheet avoids it by going opaque at
large detents (`opaque = largeness * 1.85f`), which is exactly the case we need glass for.

Upstream's `MochiBackdrop` constructor is `internal`, so the factory cannot be added from outside the
module without vendoring or reflection. Forking and publishing under our own coordinates is the
supported route: Apache-2.0 permits it, and JitPack builds it for free.

Consumers use `com.github.f0uri:mochi-compose`, `:mochi-icons` and `:mochi-ios` at the tag this fork
is built from, and must take all three from the fork - mixing a fork of one module with the upstream
release of another puts two copies of the same classes on the classpath.

`apiCheck` is not run in the JitPack build. The `.api` dumps in this fork have not been regenerated
because the toolchain to run `apiDump` was not available where the fork was made; anyone building the
library locally should run `./gradlew apiDump` once and commit the result.
