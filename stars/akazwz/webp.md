---
project: webp
stars: 40
description: |-
    WebP encoder and decoder in pure Go, with SIMD: lossy, lossless and animations
url: https://github.com/akazwz/webp
---

# webp

A WebP encoder and decoder in pure Go: no cgo, no assembly, no dependencies.

- Lossy and lossless encoding, with or without transparency
- Animations: `EncodeAll` stores only what changes between images
- ICC profiles, EXIF and XMP metadata
- Decoding of all images; importing the package registers it with `image.Decode`
- SIMD on arm64 and amd64 (AVX2) when built with Go 1.28 or later. Go 1.27 and other architectures run scalar code with the same results.

## Usage

```sh
go get github.com/akazwz/webp
```

```go
err := webp.Encode(w, img, nil)                           // lossy, quality 75
err = webp.Encode(w, img, &webp.Options{Quality: 90})
err = webp.Encode(w, img, &webp.Options{Lossless: true})

img, err := webp.Decode(r)

meta, err := webp.DecodeMetadata(r)                       // ICC profile, EXIF, XMP
err = webp.Encode(w, img, &webp.Options{Metadata: meta})

anim, err := webp.DecodeAll(r)
err = webp.EncodeAll(w, &webp.Animation{Images: images, Delay: delays}, nil)
```

`Options.Compression` trades speed for size: `BestSpeed`, `DefaultCompression` or `BestCompression`. For the lossless images of the comparison below, `BestSpeed` takes a fifth of the time of the default and makes files 16% larger; `BestCompression` takes four times as long and makes them 4% smaller.

`Decode` returns `*image.YCbCr` for lossy images, `*image.NYCbCrA` if they have transparency, and `*image.NRGBA` for lossless ones. For animations it returns the first image. The example of `EncodeAll` shows how to convert a GIF.

## Performance

Time relative to libwebp (commit 37320dd, with SIMD), in total for 23 photos, screenshots and icons on a Xeon Platinum 8259CL. Less is faster:

| | Lossy encoding | Lossy decoding | Lossless encoding | Lossless decoding |
|---|---|---|---|---|
| 1 core | 0.56 | 1.11 | 0.25 | 1.05 |
| 8 cores, libwebp with `-mt` | 0.14 | 0.78 | 0.12 | 0.73 |
| 8 cores, libwebp with its default of one thread | 0.13 | 0.64 | 0.10 | 0.72 |

These are the default settings of both. Lossless files are equally large in total. Lossy ones are 1.7% smaller than those of libwebp, with a quality that is 0.27 dB (PSNR) lower.

The times of libwebp are those its tools report. Called from within one process, its decoder has a larger lead on one core: decoding here then takes about 1.2 times as long.

Large images use up to `GOMAXPROCS` goroutines. That shortens the time for an image, but does not save processor time, so a server that handles many images at once gains little. The output does not depend on the number of processors, but may change between versions of this library.

With Go 1.27, and thus without SIMD, lossy images take 2.6 times as long to encode and 2.4 times as long to decode as with Go 1.28. `mise run compare` measures your own images; add `-- -mt` to let libwebp use several threads.

## Limitations

- `DecodeAll` returns complete images, which takes four bytes per pixel and image.
- Animations have no key frames, so players have to decode from the start to jump to an image.
- Colors are not converted. If an image is not in sRGB, pass its ICC profile on in `Options.Metadata`.
- Images can be up to 16383 pixels wide and high.

## Development

[mise](https://mise.jdx.dev) installs Go and the libwebp tools, and runs the tasks in `mise.toml`:

```sh
mise install
mise run reference             # build libwebp's decoders and fetch its test files (needs a C compiler)
mise run check                 # lint and test on all targets
mise run stress                # compare many more random and damaged images with libwebp
mise run bench                 # speed of this library
mise run compare [images...]   # size, quality and speed next to libwebp; also takes GIF animations
mise run fuzz
```

Plain `go test ./...` works too. It skips the tests that need libwebp.

The decoder gives the same results as libwebp, sample by sample. The tests check this for the files libwebp is tested with, for random images and animations, and for damaged still images, which both also have to reject alike. For animations that break the rules of the format, the two can differ in what they accept.

## Acknowledgements

Parts of the encoder's algorithms and its cost tables are based on [libwebp](https://chromium.googlesource.com/webm/libwebp), Google's WebP library.

## License

BSD 3-Clause, see [LICENSE](LICENSE). The license of libwebp is in [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES).

