# VDXP — Visual Data eXchange Protocol

**A protocol for sending files one way as an HDMI video signal, without a network connection.**

VDXP encodes arbitrary binary data as visual cell patterns displayed on screen. The signal is captured via HDMI output and a USB capture device, then decoded to reconstruct the original data. No network connection or USB drive is needed.

![VDXP Overview](vdxp.png)

## Overview

```
[Sender] → Cell pattern on screen → HDMI → [USB Capture] → Decode → [Receiver]
```

### How It Works

1. **Sender** splits a file into chunks, applies Reed-Solomon error correction, and renders each chunk as a grid of colored (or grayscale) cells on the HDMI output.
2. **Capture device** digitizes the HDMI signal via USB.
3. **Receiver** decodes cell values, corrects errors via RS, reassembles the original file, and checks its SHA-256 before saving.

### Key Design Elements

- **Cell grid encoding** — The display is divided into a uniform grid of cells. Each cell carries multiple bits of data encoded as a color or grayscale level.
- **Color palettes** — BGR 8-color (cube vertices) for lossy-compressed capture; Y-only grayscale (Y16/Y32/Y64) for uncompressed capture.
- **Reed-Solomon error correction** — Per-block FEC over GF(2^8) corrects a limited number of errors caused by capture artifacts.
- **3-stage decode filter** — Fingerprint check → Header-only decode → Full decode. Minimizes CPU load by rejecting duplicates early.
- **Loop playback** — Sender displays frames in a continuous loop; receiver collects until all unique frames are received.

## Key Properties

- **One-way data flow** — File data travels from display to capture only, and the protocol has no acknowledgement or return message. See [Limitations](#limitations).
- **No network connection** — Uses only an HDMI output and a USB capture device.
- **General-purpose hardware** — Uses off-the-shelf HDMI capture devices. Results depend on the device, and each device needs a suitable profile.
- **Integrity** — Reed-Solomon corrects errors block by block. Each frame also carries a CRC-32 and the SHA-256 of all data, and the receiver saves the file only if the values match.

## Limitations

- **Only the video data flows one way.** VDXP itself sends nothing from the receiver back to the sender. HDMI, however, also carries control signals such as DDC and CEC that allow communication in the other direction, and USB is bidirectional. VDXP does not block them, so this setup does not provide hardware-enforced one-way isolation.
- **Not a certified security product.** VDXP is not a certified data diode and is not a drop-in replacement for one. If you connect separated networks or systems, follow your organization's security policy.
- **The check does not identify the sender.** Comparing SHA-256 finds data lost or damaged during the transfer. It does not show who sent the file or whether it was altered before sending.
- **The check works only if both sides use a recent version.** Combined with a vdxpy version from before 2026-12-29, the file is saved without this check. Use the current version on both PCs.

## Performance Range

Reference values measured with a single PC acting as both sender and receiver. They are not guaranteed.

| Configuration | Throughput | Hardware |
|---------------|-----------|----------|
| Basic (MJPEG, 8-color) | ~100 KB/s | USB2.0 MJPEG capture (~¥15,000) |
| Standard (YUY2, Y16) | ~1,000 KB/s | USB3.0 YUY2 device |
| Accelerated (YUY2, Y32) | ~15,000 KB/s | USB3.0 YUY2 + accelerated decoder |

## Status

VDXP is currently implemented in [vdxpy](https://github.com/blackocean-tech/vdxpy). The encoding format is defined by the reference implementation and may evolve based on real-world usage. A formal protocol specification will be published when interoperability with independent implementations becomes a priority.

## Implementations

| Name | Language | License | Description |
|------|----------|---------|-------------|
| [vdxpy](https://github.com/blackocean-tech/vdxpy) | Python | MIT | Reference implementation |

## License

This document is released under the [CC-BY-4.0](LICENSE) license.

## Contact

- **Black Ocean Technologies** — [blackocean.tech](https://blackocean.tech/)
- Business inquiries: **contact@blackocean.tech**
