# Changelog

All notable changes to gif-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.1 — 2026-11-30

### Changed

- The sixteen-bit little-endian fields of the header, the image descriptor and the Graphic Control Extension are read with `bytes.read_u16_le` instead of a private helper; no public signature or result changes.

This release requires novo 0.26.7 or later: `bytes.read_u16_le` takes a `Bytes` argument from that release on.

## 0.1.0 — 2026-11-03

### Fixed

- A stream of many small sub-blocks is read in one pass over the buffer instead of copying the rest of the buffer once per sub-block.

- An image block that declares more pixels than the reader's ceiling is refused, and the LZW decoder sizes its output buffer from the bytes fed rather than from the declared pixel count.

### Changed

- Encoder and decoder error paths propagate with `!` instead of re-wrapping each `Err`, and the median-cut box choice, the nearest-colour search and the index check hold "none yet" as optionals instead of `-1`; no public signature or result changes.

This release requires novo 0.23.0 or later.

## [0.1.0] — 2026-10-13

**The bodies.** Every `todo()` under `src/` is replaced by a real one.
The published signatures, the effect rows and the doc comments are
what they were; the four suites the interface release shipped pass
unaltered, and the package no longer says it is unimplemented
anywhere.

`gifread` is a reader you hand bytes to: `feed` answers the events
those bytes completed, `finish` is the statement that there are none
to come, and `GifTruncated` still comes from `finish` alone.
`gifwrite`'s `begin`, `add_frame` and `finish` answer bytes the caller
puts wherever bytes go. Both are values, and neither reads nor writes.
`giflzw`'s decoder and encoder are state machines, so a caller can
stop between two sub-blocks and hand the state on. `gifpalette` builds
tables by median cut (Heckbert, 1982) and quantises with Floyd–
Steinberg, ordered (Bayer 4x4) or no dither at all.

The suites are five files under `tests/` and 64 `@test` functions
between them, all green: `novo test tests` answers `5 module(s) under
tests — 5 passed, 0 failed`, `novo test --isolate` answers `10`, `8`,
`9`, `7` and `30` passed with 0 failed for the files on their own, and
no run leaks.  The fifth, `tests/gif_edge_tests.nv`, is this release's
own — the shapes the four shipped suites leave untested, from a
truncated sub-block run to a code past the widest entry the table
could hold; the four the interface release shipped are unaltered but
for their now-false "RED ON PURPOSE" header paragraph.  Every line
under `src/` is covered by one of them or excused by a `cov: skip`
marker: the publish's own dry run measures 97% of 1051 instrumented
line(s) under `src/`, over the five suites, with 20 region(s) excused.
The lines no test can reach are the guards and fall-throughs a caller
has already established — a `byte_at` `None` arm whose callers
bound-check first, the decoder `None` arms no `read_descriptor` can
leave, an LZW underrun arm `pump` never raises beside the `_` that
only keeps the match total, and the `finish` arms with no refusing
path because both of `finish`'s branches answer `Ok` — and each
carries the marker and its reason in place.

### Added

- `GifFault.GifCanvasTooLarge(offset, width, height, limit)` — a
  logical screen descriptor that declares a canvas below one pixel in
  either direction, or one past the `max_pixels` ceiling. The two
  two-byte fields multiply to four thousand million, so this is the
  refusal that stops a thirteen-byte header asking for a buffer no
  machine has; it is read before any allocation. The interface
  release's `default_options` doc comment promised the ceiling but
  named no fault for it.
- `GifFault.GifTooManyFrames(offset, given, limit)` — the same for
  `max_frames`. A GIF has no frame count in its header and a small
  file holds a great many one-pixel frames, so the ceiling is checked
  as each frame is decoded.

Both are public enum arms, so an exhaustive `match` on `GifFault` in a
consumer needs a new arm; nothing else in the interface moved.
`giffault` now carries eighteen refusals rather than sixteen, and
`offset_of` and `code` answer for both.

### Known

- **An LZW refusal's offset counts compressed bytes, not file bytes.**
  A sub-block run stores a length byte before every 255 bytes of
  payload, and those framing bytes are not counted, so the offset is
  the image's data start plus the compressed bytes fed. It is exact
  for a single-sub-block image and drifts by one byte per 255 in a
  larger one. `gifread.shift_offset` is where that is decided and
  says so; the alternative — threading a sub-block cursor through the
  LZW decoder — would put the framing in a module that is otherwise
  about codes.
- **`max_colors` rounds up to the next legal table size.** Section 18
  stores a table's size as a three-bit exponent, so only eight sizes
  exist; `median_cut` builds `next_table_size(wanted)`, which is how a
  request for 3 colours answers a four-entry palette that may use all
  four. It is the format's rule and not a defect, but the option is a
  ceiling that moves up rather than an exact count.
- **A delay list shorter than the frame list is read as zero.** A
  frame's delay comes from `delays_cs[i]`, and an index past the end
  is 0 hundredths of a second rather than a refusal. Both a missing
  delay and a delay of 0 are written as a Graphic Control Extension
  saying 0, which is the same file a caller would get by asking for
  it.
- **The encoder's misuse is a no-op, not a refusal.** `begin` on a
  writer that has already begun answers the empty `Bytes` and the
  writer unchanged, and `add_frame`, `add_frame_rgb` and `finish` on
  one that has already been finished do the same; the caller sees
  zero bytes rather than a fault. `finish` answers only `Bytes` by
  its published signature, so a caller that ignores the answer and
  finishes twice writes two trailer bytes — the guard is on the
  writer, and a caller that threads the writer cannot reach it.
- **`gifread` reports what a frame's bytes say, and nothing more.**
  Compositing the disposal methods, honouring the transparent index
  and converting the palette are the caller's, as the README says.

## 0.0.3 — 2026-10-25

A file that names a sibling module's type, function or constant now has the `use` line for that module (E2033, E2003).  No signature and no behaviour changed.

## 0.0.2 — 2026-09-28

The dependency ranges move to the dependencies' current releases.  A
pre-1.0 caret range admits only the release it names, so the old
ranges held this package on interface releases, and a program could
not take this package beside those packages' current releases.  No
signature in this package changed.

- color-nv: `^0.0.1` to `^0.1.1`.

## [0.0.1] — 2026-09-17

**The interface, published before anyone implements it.** Every public
type and function carries its full signature, its effect row and its
doc comment; every body is `todo()`; the release is recorded
`implemented = false`.

### Added

- `gifread` — the load-bearing interface. The decoder NEVER READS:
  `feed` takes a slice of bytes the caller already holds and answers
  the events those bytes completed, and `finish` is the caller's
  statement that there are no more. "Not yet" is an empty event list
  and not an error; `GifTruncated` is the different statement, and it
  can only come from `finish`, because only the caller knows the
  stream ended. `GifFrameStarted` arrives before `GifFrameDecoded`
  carrying everything but the pixels, so a caller that only wants to
  know what is in a file never pays for them. `probe_size` reads the
  canvas out of thirteen bytes, which is what a size limit is checked
  against before a buffer is ever considered.
- `gifframe` — the canvas and the frames, with the four facts a
  renderer gets wrong made typed. A frame is a PATCH with its own
  position and size. The local colour table wins and a frame with
  neither table has none, which is `palette_for` and not a rule every
  caller rewrites. `GifDisposal` has four arms including
  `GifDisposeUnspecified`, kept distinct from `GifDisposeKeep` because
  a file that says nothing and a file that says keep are different
  files. `GifLoop` has THREE states, because "no NETSCAPE extension"
  and "a NETSCAPE extension saying 0" are different files and an `Int`
  cannot hold the difference. The delay is reported as the file states
  it and `browser_delay_cs` is a separate function, so that reading a
  file never silently changes what it said.
- `gifpalette` — the tables and the quantiser. A table's size is
  checked at construction, because the format stores it as a three-bit
  exponent and only eight sizes exist. `resolve` answers `Srgba8` with
  an alpha of 0 or 255 and nothing between, which is what GIF
  transparency is. `median_cut_shared` takes every frame at once,
  because a palette computed per frame makes an animation shimmer.
  `nearest_index` measures squared distance in sRGB and says so: that
  is what every GIF encoder does and it is not perceptual.
- `giflzw` — the three ways GIF's LZW differs from the textbook
  algorithm, each one named: least-significant-bit-first packing, a
  width that starts one above the minimum code size, and explicit
  clear and end codes. Exposed as a state machine, because the bytes
  arrive in sub-blocks of at most 255 and a caller streaming from a
  socket must be able to stop between any two of them.
- `gifwrite` — the mirror. `add_frame` takes indices and quantises
  nothing, so an author with a palette keeps it exactly;
  `add_frame_rgb` is the lossy path and is a different function so it
  is asked for by name. `encode_animation` takes the whole sequence,
  because the shared palette cannot be computed until every frame's
  colours are known.
- `giffault` — sixteen refusals, each with the byte offset it happened
  at. `is_incomplete` is true for `GifTruncated` alone, which is what a
  caller streaming from a network asks to decide between waiting and
  giving up. `is_strict_only` separates the deviations the
  specification lets a decoder ignore from the ones it does not.

### Known

- `novo test` is red, and that is the release's expected state: every
  assertion in the API suite reaches `not implemented:
  gif-nv.<module>.<fn>`.
- **Compositing is not declared at all.** Applying the disposal
  methods needs a canvas buffer held across frames, which is an
  allocation policy. image-nv is the package that will do it, over
  this one, and this package does not depend on it.
- **Disposal method 2 diverges between the specification and every
  browser.** The specification says fill with the background colour;
  browsers fill with transparent. This package reports the method and
  the README states the divergence rather than choosing for a caller
  that has to interoperate with one or the other.
