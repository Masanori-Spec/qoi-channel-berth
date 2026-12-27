# QoiChannelBerth

[配布ZIPをダウンロード](./QoiChannelBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


A small offline QOI 1.0 channel-hint normalizer. The QOI header's channel count is informative: encoded chunks still represent the same full RGBA pixel sequence. Some readers choose their output layout from this hint, so an RGB hint (3) can hide intended alpha that is actually present in the stream.

QoiChannelBerth scans the complete stream and, **only with explicit author authority that the encoded alpha is intended straight alpha**, changes the channel hint from 3 to 4 if the decoded sequence has any alpha below 255. Nothing else in the file changes. No re-encoding. A receipt permits exact original-byte restoration. Existing 4-channel images and entirely opaque 3-channel streams are preserved verbatim.

## Use

Python 3.10+ standard library, no network, accounts, fees or additional core dependencies.

~~~sh
python qoi_channel_berth.py inspect examples/case-00-source.qoi --straight-alpha-authority
python qoi_channel_berth.py convert examples/case-00-source.qoi compatible.qoi compatible.receipt.json --straight-alpha-authority
python qoi_channel_berth.py restore compatible.qoi compatible.receipt.json restored.qoi
~~~

The explicit flag is an assertion from the image owner/author about alpha intent. It is **not** inferred from the sample values. If uncertain, do not assert it. PASS means the 3→4 patch was admitted; NOOP means no change required in the supported profile; HOLD (exit 2) means uncertainty, unsupported structure, an inconsistent receipt, or an output path collision. No existing file is overwritten. Keep both unchanged outputs; if an interrupted write leaves only one, use fresh paths (the two file writes are not atomic). The receipt records old/new channel hint, the authority assertion and source/candidate digests only, not an image copy. Hashes are consistency checks, not proof of authority or provenance.

## Exact scope and method

- QOI magic, 14-byte header, width/height each 1..4096 and product at most 1,048,576, channels 3/4, colorspace 0/1, <=8 MiB file, exact 8-byte end marker. Whole input required: every complete opcode, exact specified pixel count, no extra bytes before/after the end marker. No general malformed-file reconstruction.
- Decode all six opcodes (RGB, RGBA, INDEX, DIFF, LUMA, RUN) as a full four-channel pixel state, independent of the header hint. Full-byte RGB/RGBA tags take priority. Previous pixel initially opaque black, 64-slot cache initially all zero including alpha, hash includes alpha. RGB/DIFF/LUMA preserve previous alpha; differences use modulo-256 channel arithmetic. RUN 1..62 repeats the same full pixel, including across rows.
- Require canonical INDEX at the hash slot of its returned pixel. An initial transparent black lookup at slot 0 is allowed. Consecutive identical INDEX chunks, unused zero slots other than slot 0 and references relying exclusively on an initial opaque-black RUN cache entry are HOLD. The last restriction is conservative for implementations which do not populate cache on RUN; valid spec data may be out of this profile. No native input of these held cases.
- Classify decoded alpha, including when it becomes transparent through INDEX rather than an RGBA tag. Just finding an RGBA opcode does not justify a change (it may encode opaque alpha). Report full RGBA digest, min/max and opacity counts, opcode counts, hidden RGB and compressed payload digest.
- For a 3 hint with any nonopaque decoded pixel, authority is required before changing byte offset 12 from 03 to 04. All other bytes, including width/height, colorspace, compressed payload and end marker are unchanged. A 4 hint is never downconverted even if fully opaque. Nothing changes in the straight-alpha payload values; no compositing, gamma adjustment, color-space conversion, reconstruction, or premultiplied-to-straight inference.
- Exact inverse replaces the original channel byte, matches candidate and source SHA-256, and checks the same forward relation. Edited candidates or inconsistent receipts HOLD.

Proof: the QOI opcode decoder is independent of the channel/colorspace hint under the specification. Holding the entire sequence of opcodes fixed holds the specified RGBA state transitions and pixels fixed. The only change is the declared output hint in applications which use it. This cannot guarantee that an arbitrary renderer agrees with the specification, or recover alpha already lost to a separate prior conversion.

## Existing tools and observed compatibility

Official qoi.h exposes a read API where callers can explicitly request 4-channel output instead of using the header's default hint. That is a useful option for developers controlling the decoder, but is different from preserving the compressed QOI file while fixing the hint for consumers that choose it automatically. Re-encoding into another image format also works when full RGBA is available, but changes the physical opcode stream. This tool checks actual alpha, requires author authority, edits exactly one byte when necessary, and records a reversible change. It is not a new QOI codec implementation for general use.

A single normal, fully synthetic 5×3 QOI with RGB hint and RGBA opcodes was loaded using Pillow 13.0.0: mode RGB, 3/15 full RGBA values matched after converting to RGBA, and the first intended clear pixel (17,25,0,0) appeared as (17,25,0,255). An independently generated normal RGBA PNG matched 15/15. No retry of that source path. The QOI spec says channels is informative, so we describe a compatibility difference of the observed route, not malformed input or a decoder-fault diagnosis.

## Verification

Independent fixture encoder begins with known RGBA arrays, independently selects QOI packets, and compares our whole-stream RGBA SHA-256, alpha counts, all opcode counts and exact source restore. 1,631 files, 1,562,383 pixels and 6,249,532 RGBA B. 875 one-byte changes and 756 NOOP; 117 repairs without any RGBA tag, one opaque RGB-hint RGBA-tag case kept unchanged. All six opcodes, all 64 INDEX slots and 256 alpha values; 14,701 maximum runs, 5,019 cross-row runs, 156,905 hash replacements. 686,160 alpha-zero pixels (394,709 nonblack hidden RGB), 481,898 partial, 394,325 opaque. 724,767 opcode bytes untouched; all 760,649 source bytes restored and 759,774 non-target bytes unchanged. 27 source + 14 receipt HOLD cases in Python only.

Native formal suite: only normal 4-channel candidates and separate RGBA PNG references made directly from known sample arrays. Pillow 13.0.0, ImageMagick 7.1.1-43 Q16, FFmpeg 7.1.6 each matched 64 pairs, 24,101 pixels / 96,404 RGBA B including 9,023 clear, 12,248 partial, and 7,323 alpha-zero nonblack RGB pixels. Both colorspace hint values tested (32 pairs each), raw sample values only. 192 total complete native pairs. No original discrepant RGB-hint image or HOLD data fed to formal native readers; no audio.

~~~sh
python tests/oracle.py
sh tests/verify_release.sh
sh tests/verify_release.sh --native
~~~

Optional test dependencies: Pillow, ImageMagick, FFmpeg. Test suite never installs software or downloads assets. The independent reference PNG encoder is version-dependent; byte replay in the tested environment is documented in docs/verification.md.

## Primary references

- [QOI 1.0 specification (2022-01-05)](https://qoiformat.org/qoi-specification.pdf), informative fields, opcode/state/hash/marker.
- [Official reference implementation/API](https://github.com/phoboslab/qoi/blob/master/qoi.h), forced/default channel layout; no implementation code copied.
- [QOI format website](https://qoiformat.org/).
- [Pillow format documentation](https://pillow.readthedocs.io/en/stable/handbook/image-file-formats.html), QOI support.

MIT. All example assets are original synthetic static color patterns, never photographs, external images, personal information or audio.
