# fpv.wtf/osd-overlay: how it renders and composites OSD

Date: 2026-11-15. Evidence is first-party only: the `fpv-wtf/wtfos-configurator` source
(AGPL-3.0, default branch `master`, inspected at `a4581a270e0cef4cf1215fb5f896bfb1d54b4ba8`) and the
deployed bundle served by `fpv.wtf`.

## Conclusion

fpv.wtf/osd-overlay does **not** produce an alpha video, and it does not use WebGL, pre-multiplied
alpha handling, or any keying algorithm of its own. Its "Chroma Key" option is an opaque
**solid-colour background** (default `#FF00FF`) with the OSD drawn over it using the Canvas 2D
`drawImage` default (source-over). The result is encoded as H.264 through WebCodecs. The site only
produces the keyable video. The user must key it out in an external editor, and the repo contains
no keying step, tolerance, or quality check.

It is therefore the same *basic* idea as this repo's chroma-key fallback. It is **not** evidence
that chroma-key quality is solved. No primary-source evidence shows halo/edge/chroma-subsampling
quality, so it does not demonstrate a viable quality solution. At best it is a precedent for the
user-facing workflow.

## Where the code is

- The route `/osd-overlay` is a client-side route of the WTFOS Configurator SPA. A direct request
  returns the GitHub Pages 404/redirect shim, so the first fetch of the URL returned 404. The app
  itself is served from `https://fpv.wtf/` (`<title>WTFOS Configurator</title>`).
- First-party repo: `fpv-wtf/wtfos-configurator`. `gh search code "osd-overlay" --owner fpv-wtf`
  finds `src/features/router/Adb.jsx` (route `path="/osd-overlay"`) and
  `src/features/osd-overlay/OsdOverlay.jsx`. `fpv-wtf/msp-osd` `README.md` also links to the tool.
- Rendering code is in `src/osd-overlay/{worker,processor,fonts,osd,manager,shared}.ts`. UI is in
  `src/features/osd-overlay/{OsdOverlay,Config}.jsx`.
- Deployed-code check: the live chunk `https://fpv.wtf/static/js/906.83c46c06.chunk.js` contains
  `modifyFrame` with `s.fillStyle=this.chromaKey?this.chromaKeyColor:"black",s.fillRect(...)`,
  matching `worker.ts:130-131`.
- History: chroma-key added in commit `60c6bdf1b` ("Add Chroma Key option to OSD Overlay (#319)",
  2023-03-30). The latest change to `worker.ts` is `d45f3224a` (2024-05-16, PNG fonts and `.osd`
  v2).

## How it renders (all cites are `fpv-wtf/wtfos-configurator:src/osd-overlay/...`)

1. **Font tiles** (`fonts.ts:33-74`). A font PNG is drawn to an `OffscreenCanvas` with
   `context.drawImage`. Each tile is cut with `getImageData` and turned into an `ImageBitmap` with
   `createImageBitmap(imageData)`. PNG alpha is whatever the font file carries, and no
   premultiply/unpremultiply code is written. Default fonts are fetched from
   `raw.githubusercontent.com/fpv-wtf/msp-osd/main/fonts/` (`fonts.ts:38-39`).
2. **Compose the OSD grid** (`worker.ts:95-101`, `186-205`). A transparent `osdCanvas` the size
   of `charWidth*fontWidth` by `charHeight*fontHeight` is cleared each frame (`worker.ts:132`). Each
   tile is `drawImage`d at its grid position. This is Canvas 2D source-over onto a transparent
   canvas.
3. **Background** (`worker.ts:130-131`):
   `frameCtx.fillStyle = this.chromaKey ? this.chromaKeyColor : "black"; fillRect(...)`.
4. **Video frame** (`worker.ts:134-142`). When chroma key is on, the decoded DVR frame is **not
   drawn**. The video is decoded only for timing. The UI help says: "Renders OSD above a colored
   background rather than the actual video. The DVR video is still used (currently) for timing
   purposes, though." (`public/locales/en` string `configChromaKeyHelp`, also present in the
   deployed `main.js`). When off, the frame is drawn on black and the OSD is drawn over it, so the
   result is a *burned-in* OSD.
5. **Scale and composite** (`worker.ts:207-226`). The OSD canvas is scaled to fit by a single
   uniform factor and drawn centred onto the frame canvas with `frameCtx.drawImage(osdCanvas, x, y,
   w, h)`. This uses the default image smoothing and the default `globalCompositeOperation`
   (source-over). The frame canvas is returned via `transferToImageBitmap()`. Because scaling
   happens *after* the tiles are merged, semi-transparent anti-aliased edges are blended against the
   key colour **at output resolution**.
6. **Encode** (`processor.ts:285-296`, `162-170`). `new VideoFrame(modifiedFrame, …)` is encoded with
   WebCodecs `VideoEncoder`. The configuration is `codec: "avc1.42003d"` (H.264 Baseline, level 6.1),
   `framerate: 60`, `latencyMode: "quality"`, `scalabilityMode: "L1T2"`. The bitrate is the source
   average rounded **up** to a multiple of 5 Mbit/s (`processor.ts:157-160`). The output is MP4 with
   H.264 only, with no alpha channel and no tagging of the key colour or filter.
7. **Config UI** (`Config.jsx:29-54`, `OsdOverlay.jsx:52-53`). The options are a checkbox and a free
   hex text field (validated `/^#[0-9A-F]{6}$/i`), with the default `chromaKey: false` and
   `chromaKeyColor: "#FF00FF"`.

### Technique checklist (grep of `worker.ts`, `processor.ts`, `fonts.ts`, `osd.ts` and chunk `906`)

| Technique | Present? |
| --- | --- |
| Alpha-channel output (VP8/VP9 `yuva420p`, ProRes 4444, etc.) | No. Output is H.264 Baseline, opaque. |
| Chroma key | Yes, as a flat background fill only. There is no in-tool keying. |
| Canvas compositing | Yes. Canvas 2D (`OffscreenCanvas`, `drawImage`) with default source-over. |
| WebGL / shader | No (`webgl` absent). |
| Explicit pre-multiplied alpha handling | No (`premultipl*`, `globalCompositeOperation`, `colorSpace` absent). Any premultiplication is internal browser canvas behaviour. |
| Key-colour collision detection / despill / tolerance guidance | None found. |
| Quality validation | None found. |

## Comparison with this repo's pipeline

- **Tiles stay straight-alpha RGBA.** `src/osd/overlay.rs:186-205` uses
  `image::GenericImage::copy_from` (a copy/replace, not a blend) of each RGBA tile into a
  `Frame` backed by `ImageBuffer<Rgba<u8>, _>` (`overlay.rs:112`). The frame starts fully
  transparent.
- **Primary output is true alpha.** `overlay.rs:378-383` sets `-pix_fmt yuva420p` for
  `OverlayVideoCodec::Vp8/Vp9` (params at `overlay.rs:296-301`). Compositing is left to the player
  or editor.
- **Chroma-key fallback** (`OverlayVideoCodec::ChromaKey`, `overlay.rs:343-367`):
  - `Frame::apply_chroma_key` (`overlay.rs:139-162`) replaces alpha 0 with the opaque key colour. It
    **explicitly blends** partially transparent pixels against the key (`blend_chroma_component`,
    `overlay.rs:164-170`). It **rejects** visible glyph pixels equal to the key
    (`ChromaKeyCollisionError`, `MIN_CHROMA_KEY_COLLISION_ALPHA = 2`, `overlay.rs:99-104`, `149-152`).
  - The sidecar is encoded as MP4 with the best available encoder (VAAPI AV1/H.265 or software
    H.265, `-an`, `CHROMA_KEY_BITRATE_CAP = 4M`, CRF 28/QP 90).
  - It is tagged with the key colour and filter (`hd_fpv_overlay_*` metadata,
    `overlay.rs:305-307`, `358-365`). The recorded filter is `chromakey=<color>:0.05:0.0`
    (`overlay.rs:313-322`, `CHROMA_KEY_SIMILARITY` and `CHROMA_KEY_BLEND` at `overlay.rs:309-311`),
    and playback re-applies it from the tag (`src/video.rs:1232-1279`).
  - Quality validation: the ignored `chroma_key_quality` test (`docs/chroma-key-quality.md`)
    decodes and keys the sidecar, then compares it against the source overlay (24-channel
    tolerance, at most 6.5% differing pixels).

| Aspect | fpv.wtf osd-overlay | this repo |
| --- | --- | --- |
| Alpha deliverable | None | VP8/VP9 `yuva420p` |
| Key background | Flat fill, default `#FF00FF`, free hex | Flat key colour with a collision check |
| Edge handling | Canvas source-over, bilinear scale **after** compositing | Explicit straight-alpha-over-key blend per pixel at output resolution |
| Codec | H.264 Baseline via WebCodecs, bitrate set by source rounded up to 5 Mbit/s | AV1/H.265, 4 Mbit/s cap, CRF 28/QP 90 |
| Key metadata and playback key | None. The user keys manually elsewhere. | Tagged filter, `mpv` `chromakey` overlay |
| Quality measurement | None | Fixture test and visual checklist |

Mechanically both are "blend the straight-alpha OSD onto a solid colour, encode lossy 4:2:0, key it
later". The repo's version is already strictly more rigorous: it detects collisions, tags the key
filter, and measures round-trip error.

## Assessment: does it demonstrate a viable chroma-key quality solution?

**No.**

- It shows no *technique* beyond a flat-colour background. Nothing prevents the usual defects of a
  lossy 4:2:0 encode of a keyed layer: chroma bleed, halos on anti-aliased glyph edges, and key
  colour not matching exactly after decode. Those are inferences from codec behaviour, **not**
  observations from this source.
- There is no keying implementation, similarity/blend guidance, despill, or measurement.
  Compositing is delegated to the user's NLE.
- The H.264 Baseline, bitrate-from-source setup is a weak quality reference; this repo already uses
  better codecs and a tighter bitrate/quality setup.
- Its colour conversion (RGB canvas to YUV in `VideoFrame`/`VideoEncoder`) is entirely
  browser-defined, and no colour-space or range handling is visible in the source. This is a
  **gap**, not a finding.

What is worth borrowing, if anything: the idea of letting the user pick the key colour (the repo
already does this and also checks collisions), and the observation that the first-party tool
generates a key video from the same tile geometry. For quality work, prefer this repo's own measured
route (`docs/chroma-key-quality.md`). Possible follow-ups are testing a more saturated or
less-glyph-adjacent key, a smaller or different similarity, or an output format that retains full
chroma (4:4:4), all evaluated with the existing fixture.

## Gaps and uncertainties

- The deployed chunk was confirmed only for the `modifyFrame` fill/clear logic. The full bundle was
  not diffed against the repo, and the source was inspected at `master` (`a4581a2`, which was last
  pushed 2026-01-13).
- The `public/locales/en/osdOverlay.json` path was not found in the repo with the guessed name. The
  English help text was verified from the deployed `main.js` instead.
- Browser canvas internals (premultiplied storage, bilinear filtering, RGB-to-YUV matrix) are
  implementation-defined and could not be verified from first-party code.
- No sample output from fpv.wtf was generated or measured, so no visual or numerical quality claim
  is made about it.
