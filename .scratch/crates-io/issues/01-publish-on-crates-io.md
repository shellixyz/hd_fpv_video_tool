# 01: Publish on crates.io

**What to build:** publish `hd_fpv_video_tool` on crates.io, so that `cargo install
hd_fpv_video_tool` and `cargo binstall hd_fpv_video_tool` work without `--git`. Neither this crate
nor `hd_fpv_osd_font_tool` is published yet (a `cargo search hd_fpv` on 2026-11-29 found nothing).

**Status:** needs-triage

## Why it is blocked today

`cargo publish` rejects dependencies that come only from git, even optional ones. For a
dependency that also gives a `version`, it drops the git source and uses the crates.io release.
Three dependencies come from forks on GitHub:

- **`fs-err`**: the `custom` branch of `shellixyz/fs-err` (3.0.0 plus `File::close` behind a
  `close` feature, `Deref`/`DerefMut` on `File`, `AsRef<Path>` arguments, full error messages).
  This crate uses only `fs_err::File` and `fs_err::os::unix::fs::symlink`.
  `hd_fpv_osd_font_tool` enables the `close` feature and already depends on `close-err`.
  Upstream is at 3.3.2.
- **`hd_fpv_osd_font_tool`**: `version = "1.2"` plus `git`. It publishes once 1.2 is on
  crates.io, which needs that crate's own `fs-err` fork replaced first.
- **`cros-libva`** (optional, `hwaccel` feature, on by default): the
  `fix/vp9-libva-2.22-compat` branch of `shellixyz/cros-libva`, commit `aab0b5f`, which supports
  the VP9 encode struct fields of libva 2.23.0+. crates.io has 0.0.13 without that fix. The
  dependency has no `version`, so publishing fails outright.

## Open questions for triage

- **`cros-libva` route.** Recommended: open an upstream PR with `aab0b5f` first, since it is the only
  step that waits on someone else's schedule, and publish the fork under another name if
  upstream does not release. Alternative: publish the fork under another name straight away.
- **`fs-err`.** Recommended: switch both crates to upstream `fs-err` 3.3 and replace the fork's
  `File::close` with `close-err`. First check which fork additions each crate relies on: the
  `AsRef<Path>` change and the error messages may change behavior or wording.
- **Version.** Is the first crates.io release a new version (2.3.1 with the dependency changes), or
  does it matter that 2.3.0 on crates.io and the 2.3.0 AppImage differ in dependencies?

## Steps

- [ ] `hd_fpv_osd_font_tool`: depend on crates.io `fs-err`, release and publish 1.2.x.
- [ ] This crate: depend on crates.io `fs-err`, and on `hd_fpv_osd_font_tool` from crates.io only.
- [ ] `cros-libva`: get the VP9 fix onto crates.io by the route chosen in triage, and depend on that
      release only.
- [ ] Remove `publish = false` from `Cargo.toml`, check the contents with `cargo package --list`
      (the `exclude` list drops media files) and `cargo publish --dry-run`.
- [ ] Publish, check `cargo binstall hd_fpv_video_tool` installs the release AppImage, and update
      the README install section and the release steps in the latest handoff note.

## Notes

- `cargo install` from crates.io still compiles from source and needs the FFmpeg/libva headers
  and clang. The AppImage, through binstall or a direct download, stays the main install route.
- Publishing cannot be undone: versions can only be yanked and the crate name stays taken.
- The `[package.metadata.binstall]` section added in `7cc8b12` works unchanged once published.
