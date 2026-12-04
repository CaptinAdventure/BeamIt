# BeamIt

BeamIt is a **low-latency Windows application-remoting host** for mirroring a selected application's windows on another computer as native client-side windows. Full-desktop capture remains available for testing and desktop scenarios.

The project is intentionally close to the problem space of RDP and Sunshine, but with a narrower scope:

- **Host OS:** Windows 11 and newer only
- **Client OS:** macOS first, Windows afterward
- **Language:** C++26
- **APIs:** prefer recent Windows APIs; avoid legacy approaches unless there is a strong reason
- **Input support:** keyboard and mouse only
- **Audio:** optional
- **Gamepad support:** not in scope
- **Local GUI:** not required
- **Remote client:** custom seamless-remoting client; no Moonlight compatibility requirement
- **Network:** strictly LAN-only; Internet connectivity will never be a requirement

## Release packages (quick start)

Build everything once on the development PC (Visual Studio Build Tools 2026 with the C++ desktop and WinUI
components; the NVIDIA SDK zip in `vendor\` for NVENC 4:4:4, or pass `-NoNvenc`):

```powershell
.\scripts\Build-Release.ps1               # host + Windows client, Release, with tests
.\scripts\Build-Release.ps1 -SkipClient   # host only
```

It builds into `cmake-build-release\` and `clients\windows\build\`, runs the `[protocol],[host-control]` host tests
and the client tests, and writes Git-ignored, self-contained packages to `dist\`:

| Package | Copy to | Contains / needs |
| --- | --- | --- |
| `dist\BeamIt-Host.zip` | Windows 11 host, any folder | `BeamIt.exe`, `BeamItInputHelper.exe`, `Start-BeamIt.cmd`, launcher scripts, licenses. Static C++ runtime: nothing to install. |
| `dist\BeamIt-Client-Windows.zip` | Windows 11 clients, any folder | `BeamIt.Client.exe` with a self-contained Windows App SDK and app-local Visual C++ runtime. Needs only the Store **HEVC Video Extensions**. |
| `dist/BeamIt-macOS.zip` | Macs | Built on a Mac with `sh scripts/build-macos-release.sh` (ad-hoc signed; pass a team ID to sign for distribution). |

On the host, unzip and double-click `Start-BeamIt.cmd` (not as administrator). It creates the per-instance password
and certificate in `%LOCALAPPDATA%\BeamIt\default\` on first start and prints the server URL(s) and certificate
fingerprint. Enter those in the client, with the password from that folder's `password.txt` (never printed). Allow
the firewall prompt on **Private** networks only. Further instances: `Start-BeamIt.cmd -Instance teams -Port 17390`.
`Start-BeamIt.cmd` runs PowerShell with `-ExecutionPolicy Bypass` for that script only, so unzipped (internet-marked)
copies start without changing the machine policy.

Rejected alternatives: an installer/MSIX (more signing and installation steps for a LAN test tool), a
framework-dependent client (requires installing the Windows App Runtime and VC++ redistributable on each client),
and printing or copying the password automatically (it would end up in console scrollback or clipboard history).

## Current status

This repository has full-monitor DXGI capture, monitor or single-window WGC capture, and automatic codec-preserving selection between D3D12 Video Encode and native NVENC DirectX 11 encoding, prioritizing 4:4:4 sampling.
The host serves the authenticated **WSS protocol** in [`PROTOCOL.md`](PROTOCOL.md) : one JSON signaling WebSocket plus one binary WebSocket per video stream, over TLS with a shared password. This is the executable's only mode; the earlier recorder, plaintext TCP test streamer, window listing and capability probes were removed. Remote keyboard and mouse input is routed per stream over the signaling socket. The `HTML/` browser test client is served at `/`. The host reports every top-level window (`window_opened`/`window_changed`/`window_closed`) so clients can choose secondary windows to stream. The macOS client lives in `clients/osx`; the [Windows client](clients/windows/README.md) (WinUI 3, Media Foundation, HEVC) connects, authenticates with certificate pinning, picks sources and streams windows/desktops with keyboard and mouse input. Both native clients now have clipboard transfer code; see [Clipboard](#clipboard) for limits and verification status. Windows text-sending, anti-idle, popup and audio parity features remain pending.

### Current near-term goal

The immediate goal is to mirror **Microsoft Teams** to a custom macOS client, with its main and external/secondary windows presented as native local windows, and validate the implemented two-way audio path with the BeamIt Microphone device. The Windows client is also implemented; its Teams, driver and cross-machine behavior still need interactive validation. Taskbar attention on Windows and Dock attention on macOS are in scope; native notification forwarding is not required.

Both capture backends expose frames to a generic encoder interface. Single-window and desktop streams can be viewed with the `HTML/` test client. Next, continue the macOS client and window/control integration, then validate WGC application-window behavior with Teams. Broader GPU/driver coverage and audio-device runtime behavior still need testing. Gamepad support remains out of scope.

## Project goal

Build a host application that can:

1. Capture the desktop or a chosen app/window with minimal latency
2. Encode video efficiently on Windows 11+
3. Send video, input, and optionally audio to a remote client
4. Keep end-to-end delay as low as possible while remaining stable

## Client and session direction

BeamIt is a seamless application-remoting system, not a Moonlight-compatible streaming host. A conventional Moonlight or browser video surface does not provide the required native window lifecycle and attention integration, so those are no longer the client target.

Start with the macOS client, retaining Windows client support as a design requirement. The client must associate stable remote window identifiers with local windows and synchronize creation/closure, visibility, ownership, geometry, titles/icons, focus and attention, alongside video and keyboard/mouse input. Application selection must include secondary windows and related processes, not just one HWND. Exact window grouping, popup behavior and rendering/stream layout remain design decisions.

AppKit windows with VideoToolbox decoding and Metal presentation are a candidate macOS-native approach, not yet a selected implementation. Compare that with a cross-platform client framework before committing; macOS-first does not by itself choose a language or UI toolkit.

### LAN access and multiple hosts

The system is strictly LAN-only. Do not add cloud services, Internet endpoints, NAT traversal or port forwarding requirements. Multiple independent BeamIt server instances may run on the same Windows machine; each needs independently configurable listen endpoints, application selection and credentials. Never assume a single fixed machine-wide port or session.

Each instance accepts a shared password from a configuration file or command-line parameter. Possession of that instance's password is the combined authentication/authorization policy: no separate user accounts or roles are required. Clients without it must neither decode the stream nor issue accepted input/control commands. Password sharing grants all holders the same instance-level access; there is no individual identity or revocation.

AES-256 is the requested encryption primitive, but an arbitrary password is not a 256-bit key. Before networking implementation, select a standard password-based key derivation and authenticated session protocol. Use authenticated encryption (for example AES-256-GCM), fresh session/directional keys, unique nonces, replay protection, and verified key possession before granting control. Protect window metadata and input/control traffic as well as video. Encryption without integrity or merely failing video decode is not sufficient authentication. Do not invent a cryptographic protocol.

Prefer configuration files with restrictive permissions; command-line secrets can appear in process inspection and shell history. Never log passwords or derived keys. LAN-only deployment does not remove the need for authentication and integrity. The exact KDF, handshake, transport and configuration/CLI syntax are not implemented or selected yet.

## Recommended high-level architecture

The implementation is being organized around the following pieces:

- **Capture pipeline**: desktop/window/app capture on Windows 11+ that emits a common GPU-backed frame type
- **Encoder**: a generic interface accepting frames from either capture backend; automatic sampling-first selection between D3D12 H.264/H.265 and NVENC DirectX 11 H.264/H.265 4:4:4
- **Transport**: authenticated, encrypted LAN video and window/control channel(s)
- **Client integration**: native windows, remote-window mapping and taskbar/Dock attention
- **Input injection**: keyboard and mouse handling
- **Audio**: optional capture and streaming path
- **Session management**: connect, disconnect, resync, bitrate/frame pacing
- **Configuration**: resolution, bitrate, FPS, capture target, audio toggle

## Capture API direction

BeamIt should be able to support both of the relevant Windows capture APIs:

- **Windows.Graphics.Capture** as the primary backend for window-oriented capture
- **DXGI Desktop Duplication** as the alternate backend for desktop/monitor capture and fallback scenarios

For the current Teams milestone, **Windows.Graphics.Capture is the better first choice** because the immediate requirement is correct handling of external and secondary windows.
DXGI Desktop Duplication is implemented as a full-monitor capture backend and remains valuable for full-desktop streaming and fallback scenarios.

The application exposes a common pure-virtual `Capturer` abstraction. The backend is chosen per stream: window and application sources always use WGC; desktop sources use DXGI by default, or WGC when the client sets `"capture": "wgc"` in `start_stream`. A stream never switches APIs while running. Minimized window/application targets are restored (`ShowWindowAsync(SW_RESTORE)` on the pipeline thread, waiting up to 2 seconds) before WGC capture starts, because WGC delivers no frames for minimized windows.

Suggested shape of the capture layer:

- `Capturer` as the shared interface for lifecycle and frame acquisition
- `WgcCapturer` for `Windows.Graphics.Capture`
- `DxgiCapturer` for `DXGI Desktop Duplication`

That keeps the rest of the streaming pipeline agnostic to the backend while preserving the ability to choose the most appropriate API for the scenario.

The DXGI implementation uses Desktop Duplication to capture one monitor at a time. A null monitor target selects the primary display; an explicit `HMONITOR` selects another display. It passes the acquired D3D11 surface directly to the encoder without a capture texture allocation or GPU copy. A shared lifetime lease keeps the duplication frame acquired while consumers use it; callers must retain the complete `CapturedFrame`, not just its texture. The encoder retains the frame through GPU completion. `last_error()` distinguishes a no-frame timeout (`S_OK`) from failures. Cursor composition and multi-monitor composition are not implemented yet.

The duplication frame stays acquired until consumers release their leases, then is released immediately before the next nonblocking acquisition (or shutdown). Acquisition returns no new frame while a consumer still holds the previous lease. Keeping `ReleaseFrame` adjacent to `AcquireNextFrame` avoids unnecessary desktop-update copies during encoding/pacing. The test harness releases borrowed frames after encoded output is drained; when DXGI has no update, `Encoder::try_repeat_frame()` encodes the retained GPU image (converted YUV with D3D12, owned BGRA with NVENC) as a new picture with advancing reference/order state. It never replays compressed packets or accesses a released duplication surface. WGC still uses owned texture copies. Capture-to-display latency still needs comparison on the receiving computer.

The WGC implementation captures one monitor or one HWND per capturer instance, with the same null-monitor primary-display default. It uses `CreateForMonitor` or `CreateForWindow`, a free-threaded frame pool, and an owned D3D11 texture for each acquired frame. Cursor capture follows `CaptureOptions::capture_cursor`. Resizing recreates the frame pool and reconfigures the test encoder. Dimensions are rounded down to even pixels for NV12 encoding, dropping at most one pixel at the right/bottom edge. Multi-monitor composition is not implemented; window events (§5.12) let clients stream several windows.

## Frame-to-encoder boundary

Both `WgcCapturer` and `DxgiCapturer` expose frames through the same `CapturedFrame` type. It carries a reference-counted D3D11 texture and capture timestamp.

The pure-virtual `Encoder` interface accepts those frames and exposes encoded packets separately, allowing asynchronous hardware encoders to apply backpressure and return output when ready. `D3D12VideoEncoder` selects H.264 or H.265 explicitly, validates the requested codec/profile/input format/resolution/rate-control mode with the adapter's D3D12 Video Encode capability queries, and does not silently switch codecs.

The D3D12 encoder chooses the same adapter as the incoming capture texture. It uses a shared D3D12 input texture in the selected YUV format, opened on the capture D3D11 device, and a D3D11 video-processor GPU conversion from the captured BGRA frame. Shared fences coordinate D3D11 conversion and D3D12 encode/copy work. Submission is bounded to one in-flight frame; callers receive `WouldBlock` until the previous packet is drained. Encoded bytes are copied back to CPU memory only at the packet handoff.

### Automatic encoder selection (default)

The host always uses `AutoVideoEncoder`, which includes NVENC in its best-codec search: for the default H.264 codec, it tries NVENC High444 before falling back to D3D12 4:2:0; for HEVC, it tries NVENC Main 4:4:4 when D3D12 has no 4:4:4 path. It prioritizes 4:4:4 while preserving the codec the client requested in `start_stream`:

| Requested codec | Initialization priority |
| --- | --- |
| H.264 (default) | NVENC High444 / 8-bit 4:4:4, then D3D12 Main / 8-bit 4:2:0 |
| HEVC (`"codec": "h265"`) | D3D12 8-bit 4:4:4, 10-bit 4:4:4, then NVENC Main 4:4:4 (RExt) / 8-bit 4:4:4, then D3D12 10-bit 4:2:2, then 8-bit 4:2:0 |

D3D12's H.264 API exposes no 4:4:4 profile, so that impossible candidate is skipped with a log. For HEVC, D3D12 is first restricted to its 4:4:4 candidates; only when none is supported (`ERROR_NOT_SUPPORTED`) is NVENC tried, and only when NVENC is also unavailable does D3D12 continue with its 4:2:2/4:2:0 candidates. No codec change is permitted: the selected codec's available 4:4:4 backends are considered before lowering sampling on D3D12.

Selection happens when the first frame supplies the capture device and is repeated on reconfiguration/resize. NVENC availability/profile/configuration rejection (including missing SDK integration or an incompatible/missing driver API) is logged before trying D3D12. Allocation, device, GPU submission and encoding failures abort; they do not trigger backend switching. Once a backend accepts a picture, it stays selected until reconfiguration. Both encoders remain on the capture adapter. There is no option to force a backend.

On the development T1000, default H.264 selects NVENC and produces `yuv444p`; HEVC rejects D3D12's 4:4:4 candidates and selects NVENC Main 4:4:4 (`hvc1.4.…`, `yuv444p`). The selected sampling is logged. Clients must support the selected profile; automatic host selection does not negotiate client hardware-decoding support. The hidden `[.auto-hardware]` Catch2 test checks the NVENC-to-D3D12 fallback on a non-NVIDIA adapter; on the development Intel adapter, NVENC is correctly rejected and D3D12 is attempted, but D3D12 also rejects encoding with the current driver.

### Native NVENC DirectX 11 encoder

`NvencVideoEncoder` implements the same `Encoder` interface; the automatic H.264 search tries it first, and the automatic HEVC search tries it after D3D12 4:4:4, when available. NVENC requires **8-bit SDR 4:4:4**: H.264 High 4:4:4 Predictive or HEVC Main 4:4:4 (Format Range Extensions profile, `chroma_format_idc` 3, 8-bit input/output). It rejects initialization if that profile, 4:4:4 encoding, RGB input, asynchronous encoding or the frame size is unavailable (NVENC HEVC rejects very small frames such as 64×64), after which the automatic search continues with D3D12's lower-sampling candidates.

The NVENC session uses `NV_ENC_DEVICE_TYPE_DIRECTX` on the capture texture's D3D11 device. Each fresh frame is copied on the GPU to one reusable encoder-owned BGRA texture, registered as NVENC's word-ordered ARGB format (BGRA bytes). NVENC performs RGB-to-YUV conversion for 4:4:4 encoding; no CPU pixel readback, CUDA toolkit, manual planar packing, or packed AYUV intermediate is required. The copy is deliberately encoder-side: it preserves the last image for DXGI idle-frame repeats without accessing a released duplication surface. Capture remains copy-free for DXGI. Capture must already be on an NVENC-capable NVIDIA device; cross-GPU transfer is not implemented.

The P1 ultra-low-latency preset favors throughput over compression efficiency. Encoding uses VBR (average target, peak 2× by default or the client's `max_bitrate_kbps`) with a one-frame VBV at the average target, a ten-second I/P GOP, one reference frame, no B-frames, no lookahead, no temporal AQ, and no multipass. Async Windows completion events bound submission to one outstanding picture; output is Annex B with AUD and repeated SPS/PPS (plus VPS for HEVC) on IDRs. The complete captured-frame lease is retained through completion, with a D3D11 copy fence also protecting shutdown/error cleanup. Reconfiguration rebuilds the session for resized windows; the next picture is an IDR.

Both WGC and DXGI 1080p60 recordings made with the former recorder on the T1000 decoded as `High 4:4:4 Predictive`, `yuv444p`, with 5 I-frames and 295 P-frames per five-second recording and no B-frames. This does not prove one-frame end-to-end latency or hardware decoding on macOS: High444 support must be checked on the intended client, and software decoding can increase latency. HDR encoding is not implemented. The hidden 1080p NVENC diagnostic below also produces HEVC streams that FFmpeg decodes as `Rext`, `yuv444p`, with no B-frames and every picture decoded; HEVC 4:4:4 was not recorded from live capture.

The SDK integration described below must be enabled. Driver-independent lifecycle/configuration tests run with the normal test suite; run the hidden `[.nvenc-hardware]` Catch2 tag through CLion's `BeamItTests` configuration for D3D11 submission/repeat, backpressure, lease release, in-flight shutdown and session-recreation checks on an NVIDIA GPU.

**GOP quality-pulsing diagnostic.** The hidden `[.nvenc-quality]` test uses synthetic desktop-like pixels
(not screen capture) and production NVENC settings: 1920x1080 H.264 and HEVC 4:4:4, P1 ultra-low-latency,
48,000/96,000 kbps average/peak, one-frame VBV and a ten-second GOP. Set `BEAMIT_NVENC_DIAGNOSTIC_DIR` to an
existing empty directory, then run that test in CLion. It writes a reference PPM, Annex B streams and per-picture
CSV sizes/timings through two full GOPs and the following IDR at both 60 and 30 FPS. Nothing is sent over the network.

With the former 60-picture GOP on the development T1000, FFmpeg-decoded RGB PSNR against the static reference dropped from **35.29 to 21.20 dB**
at picture 60 and **35.41 to 21.20 dB** at picture 120 at 60 FPS; reconstruction mean-square error increased
about **26x** at those periodic IDRs. Their sizes were about 90 KB. At 30 FPS the corresponding drops were
**35.46 to 26.53 dB** and **35.47 to 26.45 dB**, with roughly 176 KB IDRs and about **8x** error increases.
P-pictures progressively repaired the static image within each GOP. This reproduces a one-second/two-second
quality pulse entirely inside the encoder, without capture, transport or a native client. The one-frame VBV
policy is the leading constraint (100 KB at 60 FPS, 200 KB at 30 FPS), but this measurement does not isolate
VBV from the preset's other rate-control choices. No encoder/GOP/buffer policy was changed by this diagnostic.
These are synthetic-content measurements, not a universal desktop quality score or an end-to-end latency result.
With the new ten-second GOP, the same diagnostic passed on the T1000 and both streams decoded with FFmpeg:
IDRs were at pictures 0/600/1200 at 60 FPS and 0/300/600 at 30 FPS.

### Automatic chroma sampling

Capability data below was collected with a former `--probe-encoders` diagnostic (since removed), which queried D3D12 H.264 Main/NV12, the HEVC sampling candidates and Main10/P010 on every hardware adapter for a 1920x1080 CBR I/P configuration (GOP 60, one reference, no B-frames). Such queries are not proof of working conversion, resource interoperability, live encode or cross-adapter transfer.

On the development system, the 1080p60/24,000 kbps query reported:

| Adapter | D3D12 query results |
| --- | --- |
| NVIDIA Quadro T1000 (`10DE:1FB9`) | H.264 Main/NV12, HEVC Main/NV12 and HEVC Main10/P010 I/P supported; queried HEVC 4:4:4/4:2:2 profiles unsupported |
| Intel UHD Graphics (`8086:9BC4`) | H.264 and HEVC encoder codec support reported false through D3D12 |
| Microsoft Basic Render Driver | Software adapter, skipped |

These results describe this driver/API combination, not every API capability of the silicon. Prefer D3D12 when it exposes the desired sampling; use NVENC for the demonstrated NVIDIA H.264 and HEVC 4:4:4 gaps before lowering sampling. A driver update may change results. Do not assume that swapping D3D12 adapter pointers enables cross-GPU capture: the existing D3D11/D3D12 bridge is same-adapter.

HEVC tries these formats in order, retaining the first supported capture-to-encoder path:

| Priority | Sampling | Input format | HEVC profile |
| --- | --- | --- | --- |
| 1 | 4:4:4, 8-bit | AYUV | Main 4:4:4 |
| 2 | 4:4:4, 10-bit | Y410 | Main10 4:4:4 |
| 3 | 4:2:2, 10-bit | Y210 | Main10 4:2:2 |
| 4 | 4:2:0, 8-bit | NV12 | Main |

Each candidate must pass codec/profile/input-format checks, level and I/P configuration checks, resource creation and D3D11 conversion/shared-resource interoperability. Capability failures are logged before trying the next candidate; device removal, out-of-memory and other operational failures abort rather than silently reducing quality. If none works, encoding fails explicitly. Selection occurs at initialization and is repeated after reconfiguration/resizing, not per frame. D3D12 H.264 exposes no 4:4:4/4:2:2 profiles, so D3D12 H.264 uses 4:2:0. Automatic H.264 selection tries NVENC 4:4:4 first, without changing codecs.

The log reports the actual selection, for example `Encoder sampling: 4:4:4 8-bit AYUV (HEVC)`, and includes the initialization stage/HRESULT for rejected candidates. The development GPU/driver currently rejects AYUV/Y410/Y210 encoder input support and falls back to `4:2:0 8-bit NV12`; installing newer SDK headers alone does not add hardware/driver support. The headers must expose the HEVC range-extension profiles used here (the updated Windows SDK does).

Generated HEVC VPS/SPS profile constraints, chroma format, bit depth and cropping match the selected format. Reconstruction transitions use the queried plane count rather than assuming NV12's two planes. Higher sampling preserves more chroma detail but is not lossless, and 10-bit candidates are still **SDR**, not HDR. Capture remains BGRA8; no PQ/scRGB/HDR metadata or tone mapping is implemented. Selection is based on host capability only: the receiver must support the selected HEVC range-extension profile, potentially using software decoding if its hardware cannot. `stream_offer` reports the selected profile; clients should check decoder support and request another codec if needed.

Packets contain an Annex B access unit delimiter and encoded slice, with codec parameter sets (H.264 SPS/PPS or HEVC VPS/SPS/PPS) on IDRs. Parameter sets match the negotiated level and HEVC coding-unit/transform settings, including resolution cropping, nominal frame-rate timing and zero picture reordering. HEVC configuration queries select supported 64x64 or 32x32 coding units and transform depths, honoring required asymmetric motion partition without switching codecs. The output packet also carries codec, capture timestamp and an accurate IDR key-frame flag. Hardware availability is adapter/driver-specific; unsupported configurations fail with an HRESULT. Production network framing and remote-window association are not implemented.

Both codecs use **low-delay I/P encoding without B-frames**: an IDR starts each ten-second GOP, followed by P-frames referencing only the immediately preceding reconstructed picture. GOP length is `frame_rate * 10`: 600 pictures at 60 FPS or 300 at 30 FPS. This reduces periodic quality-pulsing frequency without changing bitrate, VBV or preset; it does not eliminate coarse IDRs. Initial configuration, resize, explicit keyframe requests and network recovery still produce immediate IDRs. If frame-rate ticks are missed, the periodic interval can exceed ten wall-clock seconds. Two GPU reconstruction slots alternate between previous-reference read and current-output write, using a texture array when required by the driver. Capability checks request one DPB reference. Frame numbers/POCs reset at each IDR; D3D12 SPS and sequence configuration use 13-bit ordering fields to cover ten seconds at up to 240 FPS without wraparound. There is still only one submitted picture in flight, with decode order equal to presentation order and no encoder lookahead enabled.

This replaces the bandwidth-heavy all-IDR test path so static areas and terminal glyphs can be predicted rather than recompressed independently every frame. Unlike B-frame GOPs, it does not require future pictures or presentation reordering.  CBR bitrate selection is unchanged. On a 4:2:0 fallback, colored/subpixel text still loses chroma detail regardless of bitrate; higher sampling is not a lossless desktop codec or a one-frame end-to-end latency guarantee.

The shared input texture permits simultaneous-access interop for D3D11, and conversion commands are flushed before signaling work to D3D12. Video resource transitions stay on the encode queue; buffers cross to the graphics readback queue in `COMMON` state. This avoids using video-only resource states on a graphics command list.

## Audio capture, codec and transport

The host supports one authenticated, bidirectional Opus audio WebSocket per
session, separate from all video streams. That connection multiplexes up to
eight independent outgoing application capture tracks, or one exclusive
desktop capture track, alongside a single incoming microphone route.
Capture tracks never create additional virtual microphones. See
`PROTOCOL.md` §5.16 for the JSON exchange and version-2 audio envelope
(`track_id` occupies the formerly reserved header field; video stays unchanged).
Defaults are named constants in
`include/beamit/media/OpusAudio.hpp`: 48 kHz, stereo, 10 ms, VOIP, FEC off.
Frame size (480 samples/channel), PCM storage size, timestamps and the
advertised JSON duration are derived from sample rate and packet duration.
Clients must parse the offer rather than assume those defaults.

Outgoing tracks automatically capture Windows playback using event-driven
WASAPI process loopback. Incoming microphone audio is decoded to PCM and sent
to the host's microphone output for applications such as Teams: the BeamIt
Microphone recording device, or VB-Audio Virtual Cable when the driver is not
available (see [Client microphone output](#client-microphone-output)). It is
never rendered to a real speaker or redirected to a physical microphone. The
macOS client plays host tracks locally and sends its microphone through this
host route. The production host has no synthetic audio source.

### Client microphone output

`BeamIt.exe --microphone-output <value>` (launcher: `-MicrophoneOutput <value>`)
chooses where client microphone audio goes:

| Value | Output |
| --- | --- |
| `auto` (default) | BeamIt Microphone driver; if it is unavailable or busy when audio starts, VB-Audio Virtual Cable |
| `beamit` | BeamIt Microphone driver only |
| `vb-cable` | VB-Audio Virtual Cable only |
| any other text | the active playback device with that friendly name (case-insensitive), else the single one containing it |

VB-Audio Virtual Cable is a free (donationware) third-party driver that is
already signed, so it works with Secure Boot/HVCI where the unsigned BeamIt
driver cannot be loaded. BeamIt does not bundle it; install it yourself from
<https://vb-audio.com/Cable/>. The host plays microphone PCM into the cable's
playback side ("CABLE Input (VB-Audio Virtual Cable)"; the 16-channel
"CABLE In 16ch" endpoint is ignored) through shared-mode, event-free WASAPI
with automatic format conversion; select **CABLE Output** as the microphone in
Teams. Keep your real speakers or headphones as the default Windows playback
device: if CABLE Input is the default, host sounds also enter the cable and the
host logs an echo warning. Setting the cable to 48 kHz in the Sound control
panel avoids resampling. Compared with the BeamIt driver, the cable adds about
10–30 ms (a 20 ms cushion plus the audio engine period); writes never block and
packets are dropped once more than 60 ms is queued, bounding latency. The
selected device is opened when the client starts audio, so a missing device is
reported as `clientToHost.available: false` like a missing driver.

The cable was chosen over capturing a real microphone or adding a host-side
mixer because it needs no driver development, is signed and widely used with
Teams. The BeamIt driver remains the default when installed because it avoids
the shared audio engine's extra buffering and an extra visible device pair.
`[.microphone-render]` (hidden) plays silence into a real device; set
`BEAMIT_TEST_MIC_OUTPUT=vb-cable` or a device name to choose it.

The source-built **BeamIt Microphone** driver subproject is documented in
[`drivers/BeamItMicrophone`](drivers/BeamItMicrophone/README.md). It now includes
a capture-only PortCls/WaveRT endpoint, exclusive producer leases, bounded PCM
buffering, an INF/catalog package and a local injection/deployment/test utility.
The driver itself has no external virtual-cable dependency (VB-Audio Virtual Cable is an optional alternative output). The host bridge is implemented,
but the driver package remains unsigned and loaded-driver/Teams validation is
still pending. A recording application must have an active stream on
**BeamIt Microphone** to receive injected audio.

Clients first use `start_audio` and open the offered socket. Then
`start_audio_track` explicitly selects `source.kind = application` with a PID
(include its process tree), or `source.kind = desktop` (exclude BeamIt's process
tree across playback devices). The response gives that track's ID and Opus
configuration after capture actually starts. `stop_audio_track` removes only that outgoing track; video
and the incoming microphone are unaffected. Desktop/application overlap and
duplicate application PIDs are rejected to avoid double playback; clients
must also avoid overlapping parent/child application trees. Application PIDs
must identify a live, accessible process. Activation has a ten-second timeout;
startup/runtime capture errors report `audio_track_stopped` with
`reason: "capture_failed"` and a message, without ending other tracks or the
microphone route.

Each capture runs on its own MTA/MMCSS worker, separate from the network and
codec workers. WASAPI supplies float PCM at the advertised sample rate and
channel count; Windows performs format conversion/resampling. Arbitrary
capture chunks and silence are assembled into packets derived from the
configuration. Capture discontinuities discard partial packets; capture
queue overflow drops a packet and marks the next accepted one discontinuous.
Process loopback was chosen over a selected output-device mix to follow
application trees across playback devices and exclude BeamIt's own playback
from desktop capture. No packet-local resampler or wider desktop fallback is
used when an application cannot be captured.

For host integration, retain `HostServerOptions::audio` before passing the
options to `run_host_server`. Its thread-safe `AudioEndpoint::tracks()` reports
active track IDs, sources and configuration. `submit_pcm(track_id, samples, discontinuity)`
accepts exactly one packet of normalized, interleaved float PCM for a host
capture track, returning
`Accepted`, `NotConnected` or `QueueFull`; `receive_pcm` returns decoded
`AudioPcmPacket`s from the single microphone route, with sequence/sample
timestamp/discontinuity metadata. The host sends that route to the
microphone output selected by `HostServerOptions::make_microphone_device`
(`microphone_device_factory()` maps `--microphone-output`) on a dedicated
output worker. The BeamIt driver backend writes to
`\\.\BeamItMicCtl` when the installed BeamIt
Microphone driver is available and its exclusive producer lease idle.
Packets must be 48 kHz stereo, 10 ms PCM; float samples are clipped and
converted to signed PCM16, preserving sequence, sample timestamp and
discontinuity. The three-packet user-mode queue drops stale packets and marks
the next retained packet discontinuous. The output is optional: a missing or
busy device is reported as `clientToHost.available: false` in the offer (and a
later output failure is logged), the host discards microphone PCM, and
host-to-client playback and video continue. No physical
microphone or speaker fallback is used. The lease is explicitly released when
the audio socket ends, with handle cleanup as a final safeguard. Submitting
host PCM to that incoming microphone ID throws instead of mixing directions.
Format errors throw explicitly. The WASAPI capture worker feeds this endpoint;
do not also inject synthetic PCM into a live capture track. Real-time device
callbacks should not call these locking/allocating APIs directly.
Session teardown stops capture before clearing pending PCM and detaching
the endpoint. Each track has its own codec state and dedicated MMCSS worker;
bounded per-track queues and round-robin socket writes prevent a busy source
from monopolizing the pending output. Queues drop stale output with
discontinuity reporting, rather than growing. Track IDs are scoped to their
audio connection; discard stale device routes when it ends.

The reference project's codec ownership and duration-validation ideas
informed this implementation. Its multi-party room/mixer,
RTP/RTCP, adaptive jitter buffer, packet-local resampler and cloud dependencies
are intentionally not imported: BeamIt needs a small LAN-only pipeline.
The existing Schannel/authenticated WSS transport is retained.

libopus 1.5.2 is built as a dependency through CPM; its upstream license is
copied alongside `BeamIt.exe` as `Opus-LICENSE.txt` and must accompany binary
redistribution. Run `BeamItTests "[audio]"` for codec/framing/PCM tests.
The hidden `BeamItTests "[.audio-wss]"` test uses the locally installed
BeamIt certificate (`Install-BeamItCert.ps1`), an ephemeral loopback port,
and synthetic test-only PCM to exercise authentication, token handling,
multi-track routing, capture selection/lifecycle and the single incoming
microphone without WASAPI. Configure/build with CLion's managed
Windows CMake toolchain as for the other host tests.
Run `BeamItTests "[.wasapi-hardware]"` separately on a Windows machine with an
active playback device. It launches the test-only `BeamItAudioTestSource`
helper with a brief quiet tone, verifies application capture through
Opus encode/decode and verifies desktop capture excludes that child process.

## Secure WebSocket host

For double-click startup, run `.\scripts\Install-BeamItCert.ps1` once as the Windows user who will run BeamIt
(no administrator rights required), then double-click `BeamIt.exe`. The default endpoint is `0.0.0.0:17389`.
If no usable certificate is installed, a message box explains how to install it and the host exits without listening.
Without `--password-file`, a cryptographically random **36-character** password is shown in the native
**Change connection password** dialog before the listener opens. Copy it to the client, edit it or generate another;
Cancel exits without starting the host. This password is memory-only and a new one is generated on each launch.

Double-click launches run in the notification area instead of leaving a console open. The BeamIt tray menu offers
**Exit**, **Change connection password...**, and a disconnect action for each connected stream, labeled with its
window title (or Desktop) and a short stream ID. Stopping a stream releases held input and notifies its client via
the existing `stream_stopped` message. Password changes ask whether to disconnect the current client and all its
streams **only when a client is connected**; choosing No keeps that session authorized. Changes are never written
back to a password file. Exit stops capture/encoding and releases held input through the normal host shutdown path.
The tray icon is always present while serving, including when launched from a terminal.
Terminal launches also retain console output and Ctrl+C operation.
The build copies `Install-BeamItCert.ps1` beside `BeamIt.exe` for deployment.

**Statistics...** opens a nonmodal, copyable statistics window without requiring a console. It shows the listen
endpoint, TLS fingerprint, connected client, and per-stream codec/encoder, sampling, resolution, configured rate,
captured/encoded/sent/key-frame counts, dropped frames, queue/recovery counts, measured throughput, encoder load,
and average/maximum capture/encode/send/write/host latency. It reuses the existing 10-second `stream_stats` samples
without resetting counters again or changing the wire cadence. The view refreshes every second and shows sample
age, waiting-for-first-sample, and no-stream states; closing it leaves the host running.

If input is not elevated, BeamIt logs a warning, requests a Windows tray warning balloon, and keeps a warning in
the tray menu and statistics window: administrator windows may reject remote input. Choose **Elevate input...**
to try the separate UAC-elevated helper, or start with `--elevate-input`; neither elevates the networking/capture host. Status reflects the
helper when enabled, or the host's actual process integrity when input runs locally. An elevation-query failure is
reported as unknown rather than claiming input is elevated. Windows notification settings may suppress balloons;
the persistent tray-menu/statistics warning remains available.

```powershell
.\scripts\Install-BeamItCert.ps1
# Store a long random password in a file only you can read (never on the command line):
Set-Content -NoNewline -Path $env:USERPROFILE\beamit.pw -Value '<long random password>'
.\BeamIt.exe --port 17389 --password-file $env:USERPROFILE\beamit.pw
# Optional: --bind 192.168.1.10, --tls-cert host.pem --tls-key host-key.pem
# Optional: --elevate-input (UAC for the separate input helper, never the host)
```

`--port` defaults to 17389; `--password-file` is optional. There are no other transport modes. Everything about a stream is chosen by the client in `start_stream`: the source, the capture API for desktop sources (`"capture": "dxgi"` default or `"wgc"`; windows always use WGC), and codec, frame rate and bitrate (defaults H.264, 60 FPS, 48,000 kbps). The encoder backend is always automatic. Different instances must use distinct endpoints. If Windows Firewall blocks access, allow the executable/port only on the intended private LAN; BeamIt does not alter firewall rules.

Or use the launcher script, which prepares everything per instance and starts the host:

```powershell
.\scripts\Start-BeamItServer.ps1                       # instance "default", port 17389, all interfaces
.\scripts\Start-BeamItServer.ps1 -Instance teams -Port 17390 -Bind 192.168.1.10
.\scripts\Start-BeamItServer.ps1 -Instance admin-apps -Port 17391 --elevate-input
.\scripts\Start-BeamItServer.ps1 -MicrophoneDriver C:\Package\BeamItMicrophone.inf -RequireMicrophone
.\scripts\Start-BeamItServer.ps1 -MicrophoneOutput vb-cable -RequireMicrophone
```

Before starting the host, the script checks that client microphone audio has an output, matching `-MicrophoneOutput` (default `auto`, passed to the host as `--microphone-output`; see [Client microphone output](#client-microphone-output)). For `auto`/`beamit` it checks that the BeamIt Microphone driver's `\\.\BeamItMicCtl` control device can be opened, with the same access the host uses (opening does not take the producer lease); `auto` then accepts VB-Audio Virtual Cable. For `vb-cable` or a device name it looks up the active playback devices in the Windows MMDevices registry, which uses the same friendly names as WASAPI. By default it only warns if no output is found, because host audio still plays and only client microphone audio is discarded. `-MicrophoneDriver <signed BeamItMicrophone.inf>` (only for `auto`/`beamit`) installs a missing driver first: it shows a UAC prompt and runs `BeamItMicProducer.exe --install`, which it looks for next to the package, next to the script or in the driver build output, then checks again. `-RequireMicrophone` refuses to start the host while no output is available. The package must already be signed and acceptable to the machine's signing policy; the script never enables test signing or installs certificates (see [`drivers/BeamItMicrophone/README.md`](drivers/BeamItMicrophone/README.md)).

It keeps files in `%LOCALAPPDATA%\BeamIt\<Instance>` (or `-DataDirectory`). If missing, it creates `password.txt` (32 random bytes, base64url) and a self-signed RSA-2048 `cert.pem`/`key.pem` (PKCS#8) with the host name, `localhost` and local IPs as subject alternative names, valid for two years and regenerated within 30 days of expiry. The directory, password and key are restricted to the current user. The password is not printed; copy it from the file. The script prints the server URL for each local IPv4 address and the certificate SHA-256 fingerprint for client pinning, then runs `BeamIt.exe` next to the script (release package) or else the newest `cmake-build-*\[<config>\]BeamIt.exe` (or `-Executable`). Remaining arguments are passed to BeamIt. Using per-instance PEM files instead of the built-in `CurrentUser\My` certificate gives each instance its own pinnable identity. Works with Windows PowerShell 5.1 and PowerShell 7; ACLs are set by SID through .NET, avoiding `Set-Acl` name lookups that fail on machines with a broken domain trust.

The wire protocol is specified in [`PROTOCOL.md`](PROTOCOL.md); clients are written against that document. Summary:

- `https://host:port/` serves the `HTML/` test client (embedded into the executable at build time as byte arrays, because MSVC limits string literals to about 16 KB; the Content-Security-Policy allows only the page's own inline script/styles by SHA-256 hash); `wss://host:port/control` is the JSON signaling socket; each stream gets its own `wss://host:port/streams/{id}?token=…` binary socket, announced with the codec parameters in `stream_offer`.
- The client chooses the source (`window` HWND, `application` PID or `desktop`) and optionally codec/FPS/bitrate. Window/application streams use WGC; desktop streams use DXGI unless `source.capture` is `"wgc"`. The host captures the first frame and configures the encoder before replying, so `stream_offer` contains the exact WebCodecs codec string (for example `avc1.F40028` for H.264 High 4:4:4), size, chroma format and bit depth. A resize sends `stream_config` with a new generation before the next key frame.
- `set_stream_rate` (PROTOCOL.md §5.14) changes the bitrate and/or frame rate of a running stream. A bitrate-only change is applied in place when the encoder supports it — NVENC `nvEncReconfigureEncoder` without reset/IDR, or D3D12 `RATE_CONTROL_CHANGE` when the driver reports rate-control reconfiguration — keeping the generation and avoiding a key frame; otherwise, and always for frame-rate changes (the frame rate is in the SPS timing), the encoder is reconfigured like a resize: `stream_config`, new generation, IDR. The `stream_rate` reply reports `unchanged`, `in_place` or `reconfigured`. Pending requests are merged and applied once per frame on the pipeline thread. If an idle DXGI stream has already returned its borrowed surface, reconfiguration restarts duplication to obtain a complete frame. On the development Quadro T1000 both NVENC H.264 and D3D12 HEVC applied bitrate changes in place (≈5–8 ms to reply); reconfiguration took ≈50–300 ms for NVENC and ≈0.6–0.9 s for HEVC, mostly re-probing the rejected 4:4:4/4:2:2 candidates. A rejected alternative was always reconfiguring (simpler, but every congestion-control step would cost an IDR burst).
- Every 10 seconds the host sends `stream_stats` (PROTOCOL.md §5.15): its monotonic `host_time_us` and, per stream, frames captured/encoded/sent, key frames, frames dropped by the encoder (missed frame-rate ticks) and by the network (send-queue overflow), actual encoded/sent kbps, encoder load, and average/maximum capture age, encode, send/write and total host latency. Together with `ping`/`pong` clock-offset estimation and the per-frame `capture_time_us`, clients can measure end-to-end latency and decide whether the encoder (lower the frame rate) or the network (lower the bitrate) is the bottleneck. Frame timestamps are now the OS presentation time (DXGI `LastPresentTime`, WGC `SystemRelativeTime`, mapped from QPC to `steady_clock`) instead of the acquisition time; re-encodes of an unchanged source carry their submission time so latency estimates stay valid on idle screens. Measured on the development Quadro T1000 at 1080p60 with a changing desktop: NVENC H.264 ≈8 ms encode (load ≈0.5), D3D12 HEVC ≈13 ms average with 25 ms spikes (load ≈0.8, about 15 skipped ticks per 10 s); host latency ≈14 ms for HEVC. Rejected alternatives: a client-requested `get_stream_stats` (the user asked for periodic push) and cumulative counters (interval values are directly actionable).
- Rate control is VBR on both encoders: `bitrate_kbps` is the average target and the peak is `max_bitrate_kbps` (0/omitted = 2× target, never below the target), settable in `start_stream` and `set_stream_rate` (PROTOCOL.md §5.3, §5.14). The VBV holds one frame at the average target, so bursts stay close to one frame time on the wire while static content spends less than the target; the peak lets scene changes and moving content borrow bandwidth. NVENC uses `NV_ENC_PARAMS_RC_VBR` (`maxBitRate`, `vbvBufferSize`); D3D12 tries VBR with configurable VBV sizes, VBR with the driver's VBV, then CBR with/without VBV sizes, logging rejected candidates. The offer reports the result as `rate_control` and the effective peak. Peak changes apply in place like bitrate changes. The development Quadro T1000 accepted D3D12 VBR with a one-frame VBV and NVENC VBR; both applied peak and target changes in place. Key frames can still exceed the one-frame VBV (an HEVC IDR reached ~117 KB at 10 Mbps). Rejected alternatives: CBR (spends the full rate on static desktops and has no headroom for scene changes), a driver-chosen VBV (better quality, but can delay frames by several frame times), constant QP (unbounded frame sizes).
- Scheduling (`src/ThreadPriority.hpp`): each stream's capture/encode pipeline thread and the WSS I/O thread (TLS writes, input injection) register with MMCSS as "Pro Audio" at critical priority, with dynamic priority boosting disabled; if MMCSS is unavailable the process falls back to `HIGH_PRIORITY_CLASS` and a time-critical thread priority, and a warning is logged. The host also requests a 1 ms timer resolution (`timeBeginPeriod`) while serving. MMCSS reserves CPU for other work (`SystemResponsiveness`, 20% by default), so a runaway thread cannot starve the system. Links `avrt` and `winmm`.
- Each binary message is a 32-byte big-endian header (version, type, flags, generation, sequence, capture time) followed by one Annex B access unit. At most two frames are queued per stream socket; on overflow the queue is flushed, frames are skipped until a requested IDR, and the next frame carries the discontinuity flag. The host never sends a P-picture whose references were dropped.
- Keyboard and mouse input are JSON messages on the signaling socket, each naming its `stream_id` (§5.9 of the protocol); see *Remote input* below.
- Taskbar attention requests (window flashing) are reported as `attention` `set`/`clear` events (§5.10); see *Taskbar attention* below.
- Every top-level window is reported with `window_opened`/`window_changed`/`window_closed` (pid, image name, title, role, owner, rect, state; §5.12); see *Window events* below. `get_window_icon` returns a window's icon as a base64 PNG of at most 256×256 (§5.13); see *Window icons* below.
- The host clipboard can be read (`get_clipboard`) and written (`set_clipboard`) as text, HTML and PNG, and changes are announced with `clipboard_changed` (§5.11); see *Clipboard* below.

**Security.** TLS comes from Windows Schannel via [boost-wintls](https://github.com/laudrup/boost-wintls) (header-only, pinned SHA-256). Without `--tls-cert`/`--tls-key`, BeamIt loads the self-signed RSA-2048 certificate `CN=BeamIt host` installed in `CurrentUser\My` by `Install-BeamItCert.ps1`. The installer reuses a usable certificate or creates a two-year certificate with a non-exportable private key; rerun it when the certificate is within seven days of expiry. The host no longer silently creates or renews certificates. The installer prints its SHA-256 fingerprint, and console launches log it at startup. Browsers must accept it once by opening `https://host:port/`; native clients should pin the fingerprint, because password authentication is not bound to the TLS channel and an unpinned, accepted certificate allows an active relay. `--tls-key` must be an unencrypted RSA PKCS#8 PEM (`BEGIN PRIVATE KEY`).

The password is read from `--password-file` (trailing CR/LF removed), turned into a key with PBKDF2-HMAC-SHA256 (600,000 iterations, random per-run salt, Windows CNG), then wiped; it is never logged or sent. Client and host prove knowledge of the key with HMAC-SHA256 over both random nonces (mutual authentication). A failed proof closes the socket after one second. Only one authenticated control session exists; a newer one supersedes it (close code 4001). Stream tokens are random, single-use and expire after 10 seconds. WebSocket upgrades with a foreign `Origin` are rejected.

The optional native UI runs on a separate thread from WSS/capture/encoding; a locked local command queue and status
snapshot are serviced every 100 ms on the network thread. Password derivation runs on the UI thread, not the
latency-critical network thread. Rotation replaces the salt and verifier and invalidates outstanding authentication
challenges; clients must reconnect to obtain a new `hello`. There is no new wire message or protocol version change.
Native Win32 dialogs/notification-area APIs avoid a GUI framework dependency; console launches retain terminal
logging alongside the tray controls. Automatic certificate generation and silently persisting
password changes were rejected in favor of explicit installation and memory-only credentials.

For regression checks, build `BeamIt`/`BeamItTests` with CLion's configured Windows CMake and run
`[host-control],[protocol],[input]` in the `BeamItTests` configuration. For interactive checks, launch without
arguments, cancel/accept the generated password dialog, connect a client and stream, disconnect it from the tray,
then change the password with both Yes and No on the connected-client prompt. Confirm old-password attempts
and pre-rotation challenges fail, preserved sessions still respond, and Exit releases streams and closes the port.
Open Statistics with no client, then with a stream running for at least 10 seconds; verify samples update and
closing/reopening the window does not interrupt streaming. Check the non-elevated warning, and use `--elevate-input`
with local UAC approval to check the elevated status.
Choose Elevate input while streaming and deny UAC: a failure message should appear without disconnecting the
client or stopping video. Retry and approve UAC: the status should become elevated and existing streams should
use the helper. A missing helper executable should also report failure without stopping the host.
Use nonexistent explicit `--tls-cert`/`--tls-key` paths to check the certificate guidance without deleting certificates.

Tested from a stdlib Python WSS client on the development machine: authentication (correct and wrong password), `list_windows`, Teams application and desktop streams (NVENC H.264 4:4:4; the payload decodes with ffprobe as High 4:4:4 Predictive), forced key frames, `stop_stream`, token reuse and expiry, foreign origin and session supersede. Protocol helpers (base64url, PBKDF2/HMAC vectors, authentication proofs, frame header, SPS/codec-string parsing) are covered by the `[protocol]` Catch2 tests.

### Remote input

Fullscreen exit restores the titled window and its pixel scale after AppKit completes the native transition; transition resize events do not update the saved windowed scale. Standalone restoration regression checks (no host or fullscreen Space switch):

```sh
xcrun swiftc -default-isolation MainActor -parse-as-library clients/osx/BeamIt/BeamIt/BeamItAntiIdle.swift clients/osx/BeamIt/BeamIt/BeamItHostWindow.swift clients/osx/BeamIt/BeamIt/BeamItConnectionModels.swift clients/osx/BeamIt/BeamIt/BeamItScalingMenu.swift clients/osx/BeamIt/BeamIt/BeamItScreenshot.swift clients/osx/BeamIt/BeamIt/BeamItStreamSurface.swift clients/osx/BeamIt/BeamIt/BeamItStreamWindowController.swift clients/osx/BeamIt/Tests/FullscreenTests.swift -o /tmp/beamit-fullscreen-checks
/tmp/beamit-fullscreen-checks
```

**macOS color and HDR.** The client tags every decoded frame with the host's `color` description (PROTOCOL.md §5.5; SDR BT.709/sRGB when absent). For HDR streams (`pq`/`hlg` transfer, bit depth above 8) it asks VideoToolbox for native 10-bit YCbCr matching `chroma_format` and enables extended dynamic range on the display layer; this is re-evaluated on each `stream_config`. In `start_stream` the client advertises each codec's `max_bit_depth` and `color_spaces` (PROTOCOL.md §5.3): BT.2020 PQ and HLG then SDR for H.265/AV1 when a connected screen supports extended dynamic range, SDR only otherwise and for H.264. The host does not parse or send HDR yet, so the HDR path is untested, and screenshots are still exported as 8-bit sRGB.

**macOS host cursor.** The checkable **Connection > Show Host Cursor in Video** item (default off) chooses `input.cursor` (PROTOCOL.md §5.9.11) for streams started afterwards: on requests `"video"` (host pointer drawn into the video), off requests `"client"` (the client draws its own pointer). It is read at `start_stream`, so open streams are unaffected. The menu bar shows the **Connection** menu (this item and Clipboard Sync) while the source-selection window is focused and the **Stream** menu while a stream window is focused; the two are never shown together.

**macOS AV1.** The client can decode `codec: "av1"` through VideoToolbox, which is hardware-only (Apple silicon with an AV1 decoder, M3/A17 Pro or later); offers are rejected otherwise. It decodes the OBU framing defined in PROTOCOL.md §7 and builds the `av1C` record from the host's `codec_string` (`av01.P.LLT.DD`) and `chroma_format`. Every `start_stream` sends the ordered `video.codecs` list (§5.3: AV1 only when hardware decoding is available, then H.265, then H.264; set the `BeamItPreferredCodec` default to `av1`, `h265` or `h264` to mark the user's choice). The host does not parse `video.codecs` or send AV1 yet, so this is untested end to end.

**macOS screenshots.** Focus a stream and choose **Stream > Save PNG Screenshot…**, then choose a file location. This saves the latest presented decoded frame at its original video resolution, regardless of window scaling or fullscreen, without borders, letterboxing or separately streamed popup windows. The frame is frozen when the command is selected. No screen-recording permission or host protocol change is needed; the client retains one presented GPU frame and converts it only on export. Export checks:

```sh
xcrun swiftc -default-isolation MainActor clients/osx/BeamIt/BeamIt/BeamItScreenshot.swift clients/osx/BeamIt/Tests/ScreenshotTests.swift -o /tmp/beamit-screenshot-checks
/tmp/beamit-screenshot-checks
```

**macOS application windows.** The source picker lists host applications live from the window events (PROTOCOL.md §5.12), grouped by process, showing the executable name, window count and PID; full-desktop DXGI and WGC streaming are unchanged. A persisted **Connect** choice above the list selects the mode:

- **All Windows** (default): the application's main window is streamed, then every `main`, `owned` (dialogs) and `tool` window of that process gets its own native window, positioned relative to the main window as on the host. Windows opened or restored later are connected automatically while any stream of that process remains open. Minimized windows wait until restored, since starting a stream would restore and activate them on the host. A window you close locally is not reopened until the host hides/closes and shows it again.
- **Main Window Only**: just the main window is streamed.

In either mode, **Stream > Connect Window** lists the focused stream's other not-yet-connected windows of the same process and opens the chosen one. Transient `popup` windows (menus, tooltips) continue to appear automatically as child panels. Standalone listing/selection checks:

```sh
xcrun swiftc -default-isolation MainActor -parse-as-library clients/osx/BeamIt/BeamIt/BeamItHostWindow.swift clients/osx/BeamIt/BeamIt/BeamItHostWindowList.swift clients/osx/BeamIt/BeamIt/BeamItConnectionModels.swift clients/osx/BeamIt/Tests/HostWindowListTests.swift -o /tmp/beamit-host-windows
/tmp/beamit-host-windows
```

**macOS audio testing.** The client uses the system microphone and local speakers, with libopus provided by Homebrew:

```sh
brew install opus
xcodebuild -project clients/osx/BeamIt/BeamIt.xcodeproj -scheme BeamIt -destination 'platform=macOS' build
```

In the connected source picker, enable **Enable audio and microphone**, then explicitly add **Desktop Audio** or an application. If the picker was hidden after opening a video stream, reopen it with **Stream > Add New Stream**. Desktop audio is exclusive with application tracks; video streams do not start or stop audio tracks. Choose distinct application process trees (not a parent and its child) to avoid double capture. The first enable requests macOS microphone permission and starts the host's incoming microphone route. The host forwards decoded microphone PCM to the BeamIt Microphone recording driver for applications such as Teams. Outgoing host audio tracks play locally. Audio is independent of video and remains active until stopped or the authenticated session ends.

Microphone sends are paced at the offered Opus packet duration, even when a
macOS capture callback supplies multiple packets or the sender resumes after
a stall. At most three packets wait to send; overflow drops the oldest and
marks the next retained packet discontinuous instead of sending a catch-up
burst that can overload the host decoder. The host's `Audio PCM queue full`
warnings indicate unconsumed PCM in the optional `AudioEndpoint::receive_pcm`
polling queue; the WSS microphone callback already forwards PCM to the selected
microphone output, so drops from that polling copy are not warned.
Incoming microphone bursts also keep a three-packet host decode queue:
overflow drops the oldest waiting packet and marks the next retained packet
discontinuous, resetting decoder history instead of stopping audio with
`overloaded`. This can cause a brief audio gap, but does not increase buffering.
Invalid packets and codec failures still terminate audio explicitly.

The test client links the Apple Silicon Homebrew libopus installation at `/opt/homebrew/opt/opus`; update the Xcode header/library search paths for a different Homebrew prefix or architecture. Standalone codec and framing checks:

```sh
xcrun swiftc -default-isolation MainActor -I clients/osx/BeamIt/BeamIt/Opus -I /opt/homebrew/opt/opus/include -L /opt/homebrew/opt/opus/lib -Xlinker -rpath -Xlinker /opt/homebrew/opt/opus/lib clients/osx/BeamIt/BeamIt/BeamItAudioModels.swift clients/osx/BeamIt/BeamIt/BeamItAudioCodec.swift clients/osx/BeamIt/Tests/AudioProtocolTests.swift -o /tmp/beamit-audio-checks
/tmp/beamit-audio-checks
```

**macOS fullscreen.** **Window > Fullscreen** toggles native fullscreen for the focused stream, independently of the windowed scaling setting. Video fills the screen without stretching, with black bars when the aspect ratios differ; pointer coordinates and popup placement use the actual video rectangle. In fullscreen, press **Escape twice within one second** to return to a **1×** window, whether or not mouse capture is active. Any active capture is released. Key auto-repeat does not count as a second press. The first Escape is forwarded normally; the second is consumed locally and held host input is released. A normal fullscreen exit restores the previous windowed scale. Control+Option+G still releases capture without leaving fullscreen.

**macOS window scaling.** **Stream > Allow Aspect Ratio Scaling** enables proportional resizing of the focused stream window and the **0.5×**, **1×**, and **2×** size presets. Scaling is per stream and initially disabled. At 1×, one video pixel maps to one display pixel (a 1920×1080 stream occupies 960×540 points on a 2× Retina display). Disabling scaling immediately resets the window to 1× and disables manual resizing. Video-size and display-scale changes preserve the selected scale; transient popup windows follow their parent's scale.

During macOS mouse capture, the stream title includes **Control+Option+G to release mouse**. The original title returns as soon as capture ends.

**macOS anti-idle.** **Stream > Auto Move Mouse When Not in Focus** (persisted) moves the host pointer while no BeamIt stream window has keyboard focus (another window or application is focused). Only the most recently focused top-level stream is affected: absolute `mouse_move` events at 30 Hz drift smoothly (eased start/stop) toward a new random point every 5 seconds, within a centred circle whose diameter is 20% of the shorter video side. Moves never change host focus (PROTOCOL.md §5.9); no buttons or keys are sent. Movement stops as soon as a stream window is focused again, the option is turned off, or the target stream closes. It pauses while that stream is in relative (captured) mode or a mode change is pending. Standalone geometry checks:

```sh
printf 'import AppKit\nfinal class BeamItStreamWindowController: NSWindowController { let isPopup = false; func antiIdleMove(offset: CGPoint) {}; func antiIdleStopped() {} }\n' > /tmp/beamit-antiidle-stub.swift
xcrun swiftc -default-isolation MainActor -parse-as-library clients/osx/BeamIt/BeamIt/BeamItAntiIdle.swift /tmp/beamit-antiidle-stub.swift clients/osx/BeamIt/Tests/AntiIdleTests.swift -o /tmp/beamit-antiidle
/tmp/beamit-antiidle
```

**macOS mouse capture.** Focus a stream and choose **Stream > Capture Mouse** for VM-style input. The client waits for the host's `set_mouse_mode` acknowledgement, hides and disconnects the local pointer from mouse movement, and sends relative deltas without display-edge limits. Desktop streams use raw deltas; window streams scale them to video pixels, with host-side window clamping (PROTOCOL.md §5.9). Input pauses during mode changes to avoid mixing absolute coordinates and relative deltas.

While captured, physical Control sends Ctrl, Command sends the Windows key, and Option sends Alt; Command-W/Q and Command-V are forwarded rather than closing/quitting or invoking clipboard paste. **Control+Option+G** releases capture, restores the local cursor and usual Command/Ctrl remapping, and releases held host input. Focus loss, stream closure, disconnection and input errors also release capture. macOS-reserved shortcuts may still be handled by the OS: this uses an app-local event monitor, not a privileged global keyboard tap. Automatic clipboard synchronization, if enabled, is unchanged.

To check with a host, capture a desktop stream, move beyond a local display edge, exercise Ctrl/Command and Command-W in a safe target, then release with Control+Option+G and verify normal pointer positioning and shortcut remapping. Repeat with a window stream and with focus loss/stream shutdown during capture. Cursor confinement and live host input require this interactive check.

Keyboard-policy regression checks (no host or cursor capture required):

```sh
xcrun swiftc -parse-as-library clients/osx/BeamIt/BeamIt/BeamItInput.swift clients/osx/BeamIt/Tests/InputTests.swift -o /tmp/beamit-input-checks
/tmp/beamit-input-checks
```

Input messages (`mouse_move`, `mouse_button`, `mouse_wheel`, `key`, `text`, `release_all`, `set_mouse_mode`, `get_input_state`) carry a `stream_id`; the host injects them with `SendInput` into the interactive desktop (`src/host/InputInjector.cpp`). Success is silent; errors use the normal `error` message.

- **Mouse modes, per stream.** *Absolute* (default): `x`/`y` in video pixels from the stream's top-left, mapped proportionally onto the window's visible frame (`DWMWA_EXTENDED_FRAME_BOUNDS`, which matches what WGC records) or the primary monitor, clamped, and sent as `MOUSEEVENTF_ABSOLUTE | MOUSEEVENTF_VIRTUALDESK`. *Relative*: `dx`/`dy` deltas. For desktop streams they are real relative motion (host pointer acceleration applies; raw-input apps see deltas). For window streams the host adds the scaled delta to the cursor and clamps it inside the window, so pointer-locked clients cannot wander onto other host windows.
- **Keyboard.** `KeyboardEvent.code` names are translated to Set-1 scan codes (`KEYEVENTF_SCANCODE`, Chromium's Windows mapping), so layout is applied by the host like a physical keyboard. `text` injects Unicode (`KEYEVENTF_UNICODE`) for IME/paste; newlines and tabs become Enter/Tab keys.
- **Focus.** Key presses, button presses and text bring a window stream's window to the foreground first unless a window of the same process already has it (so the app's dialogs keep working). `SetForegroundWindow` is tried first, then `AttachThreadInput`. Failures report `focus_failed` once until the next success.
- **No stuck input.** Held keys/buttons are tracked per stream and released on `release_all`, `stop_stream`, stream failure and session end/supersede.
- **State query.** `get_input_state` returns the host pointer position in the stream's video pixels (desktop: relative to the primary monitor, possibly outside the video on other monitors; window: relative to the window frame, or `-1,-1` when outside it or minimized) plus Shift/Ctrl/Alt/Win held state and Caps/Num/Scroll Lock toggles. The inverse mapping is exact for the even-cropped video of odd-sized windows. Verified live, including injected Shift and Caps Lock changes.
- **DPI.** The host makes the process per-monitor DPI aware (v2) so window rectangles, the cursor and the virtual desktop are all in physical pixels.
- **Pointer shape (opt-in).** With `start_stream.input.cursor: "client"` WGC capture omits the pointer and the host polls `GetCursorInfo` every 16 ms, sending a `cursor` message with a CSS shape name only on change (`src/host/wss/ControlInput.cpp`). Shared system cursor handles (`LoadCursorW(nullptr, IDC_*)`) are compared directly; custom cursors map to `default`, a hidden pointer to `none`. Rejected: sending cursor bitmaps (larger messages and per-application images; standard shapes cover text fields, links and resizing) and keeping the pointer in the video (it lags by a full capture/encode/decode round trip and cannot change the local pointer shape).

Rejected alternatives: binary input on the stream socket (stream sockets are host→client only, and one signaling socket gives one total order across streams); `PostMessage`/`SendMessage` to the target window (bypasses focus/keyboard state and breaks many UI frameworks); virtual-key codes from the client (layout-dependent); mapping relative motion for window streams as raw deltas (the pointer escapes the streamed window).

Limitations: normal input is subject to UIPI (see the opt-in helper below); the secure desktop (UAC, lock screen, Ctrl+Alt+Del) is unreachable (`input_failed`); the host must run in the interactive user session; popup menus outside the window rectangle need their own stream (they are reported as `popup` windows, §5.12). Focus APIs, including `AttachThreadInput`, can hang on an unresponsive foreground app; in helper mode a bounded IPC deadline stops the host rather than hanging its network thread indefinitely.

Failed `SendInput` calls, including held-input cleanup, produce a `Remote control blocked` warning at most once every five seconds per input thread. It records inserted/requested event counts, the Win32 error, injector/foreground PIDs and token integrity RIDs (or query errors), never keys, text or window titles. In helper mode the injector is the helper, not the host; numeric diagnostics are forwarded to the host log. A higher foreground integrity level is logged as **suspected UIPI**, not proof: Windows does not identify UIPI failures, and foreground changes can race the diagnostic query. Unknown causes still produce a warning; existing client `input_failed` errors remain unchanged. Logging alone does not elevate anything or change UAC policy.

#### Optional elevated input

`--elevate-input` launches the adjacent **`BeamItInputHelper.exe`** with `runas` once at startup, before opening the listener. Approve UAC locally. Only the helper is elevated: TLS, authentication, networking, clipboard, capture and encoding remain in the original host process. Without the switch no helper or UAC prompt is used unless the operator chooses **Elevate input...** from the tray. Deploy both executables together in a trusted directory; do not approve an untrusted/replaced helper. All instance password holders can then control administrator windows on the normal interactive desktop, not just the selected application's privilege level. There is no service, secure-desktop access or UAC bypass.

The tray action launches/verifies the helper on a worker thread so UAC does not block WSS or video delivery.
The helper uses the Windows GUI subsystem so it never allocates a console, including when launched through UAC.
Duplicate attempts are disabled while it is pending; approve or dismiss any outstanding UAC prompt before
exiting. After verification, the network thread prepares an input route for every current stream, releases held
keys/buttons, preserves each stream's mouse mode and switches all routes to the helper. Capture/encoding and
stream IDs are unchanged; new streams also use the helper. Cancellation, launch/verification failures or a
failure preparing the new routes leave the host running with the previous input handler and report the error
in a local message box and log. This graceful optional activation differs from explicit `--elevate-input`, which
still fails startup if it cannot establish the helper. Once installed, a helper failure downgrades the instance to
normal input instead of stopping it (see below).

The policy is **fail closed at startup, downgrade while serving**: with explicit `--elevate-input`, a denied/cancelled UAC prompt, missing/invalid helper or wrong peer/session is fatal at startup. Once serving, failed IPC, a hung input operation, or unexpected helper exit closes the helper channel (its watchdog releases held input and exits), replaces every stream's input with normal non-elevated input, logs an error and shows a local "Input elevation failed" notice. Clients stay connected; the request that failed gets `internal_error`, and administrator windows reject input again until elevation is re-enabled from the tray. There is no automatic reconnect or second UAC prompt. Successful RPCs use one local round trip; each has a total 200 ms I/O deadline (not a latency guarantee), and round trips of 20 ms or more are logged as warnings (at most once every five seconds) to diagnose slow foreground windows. Helper-process health is checked every 50 ms while serving. Startup connection establishment allows 15 seconds after UAC returns. Normal Ctrl+C shutdown closes the helper channel without reporting a helper crash.

Each host pre-creates a cryptographically random, single-instance, first-instance-only **local message-mode named pipe**. Its explicit protected ACL grants access only to the current logon SID, administrators and SYSTEM; remote clients are rejected. Before any command is accepted, the host verifies the kernel-reported client PID against the process handle returned by `runas`, plus its executable, session and elevated token. The helper independently verifies the pipe server PID, retained host process handle/creation time, sibling `BeamIt.exe` identity and same nonzero interactive session; its pipe handle permits identification only, not host impersonation of its elevated token. An unrelated process racing startup causes a fatal identity failure, never accepted input. The helper has no network-address, authentication-credential, process-launch, file-access or arbitrary `INPUT`-array IPC operations.

The private versioned binary IPC has exact fixed message sizes, validated operation-specific fields, whitelisted scan-code mappings, finite/bounded coordinates, at most 1024 UTF-16 text units and 64 stream states. It does not change the WSS protocol. Per-stream focus, coordinates, held keys/buttons, cursor and modifier queries all execute in the helper. Its dispatch thread uses the host's MMCSS policy and holds its own 1 ms timer-resolution request. Stream/session teardown releases input there. An independent helper watchdog revokes all streams and releases held input on pipe disconnect or host exit, even if the dispatch thread is stuck in a foreground API; it then exits. Separate random pipes and expected PIDs isolate simultaneous instances.

Rejected alternatives: elevating the network host (unnecessarily enlarges the privileged attack surface), a service (wrong desktop/session and unnecessary persistence), and silent fallback after a startup UAC/helper failure. Stopping the host on a runtime helper failure was replaced by the downgrade because an occasional slow foreground window (Win32 error 1460 at the 200 ms deadline) disconnected every client.

Validation: build `BeamIt`/`BeamItTests` with CLion's configured Windows CMake, then run `[input]` in its `BeamItTests` configuration for IPC validation, stream isolation/limits/revocation and the local non-elevated path. Interactive checks still require a Windows user: launch with the switch and deny UAC (nonzero exit/no listener), approve and control an elevated test window (cursor/modifier/key/button/text/release behavior), stop the helper (host keeps running, logs the downgrade, shows the notice, held input released, input to normal windows still works), use Ctrl+C (clean exit), close/kill the host with a held modifier (released), and run two distinct instances. Also check an unresponsive foreground window: a 200 ms helper RPC timeout must downgrade to normal input and release held input. UAC approval and secure-desktop behavior cannot be validated by noninteractive unit tests.

### Taskbar attention

When a host window flashes its taskbar button (`FlashWindowEx`, e.g. a Teams chat or call), the host sends `{"type":"attention","stream_id":…,"state":"set","window":{hwnd,pid,title}}` on the signaling socket, and `"clear"` when the window is activated or destroyed, so the client can bounce the Dock icon or flash its own taskbar button. Window streams receive events for every window of the streamed process (Teams flashes secondary windows); desktop streams receive all. Windows currently requesting attention are reported right after `stream_offer`.

`src/host/AttentionMonitor.cpp` runs one thread with a hidden top-level tool window registered with `RegisterShellHookWindow`. The shell hook reports `HSHELL_FLASH` on the first flash and `HSHELL_WINDOWACTIVATED`/`HSHELL_RUDEAPPACTIVATED`/`HSHELL_WINDOWDESTROYED`; events are posted to the server's I/O context.

Why "set until activated": probing on Windows 11 showed `HSHELL_REDRAW` does not track the flash cycle (with `FLASHW_TIMERNOFG` one redraw arrives after ~2.6 s, then nothing while the button keeps flashing), and `FLASHW_STOP` produces just one `HSHELL_REDRAW`, identical to a title or icon change. A redraw-plus-timeout heuristic therefore cleared live flashes early and was rejected. Consequently `FLASHW_STOP` and the end of a counted flash are not reported; the window stays `set` until activated or closed, like the highlighted taskbar button. Other rejected alternatives: polling taskbar UI Automation (shell-internal, version-specific, polling latency); `SetWinEventHook` (no flash event); hooking `FlashWindowEx` in target processes (injection). Badge overlays and toast notifications are not covered.

Verified live with a WinForms window flashed with `FLASHW_TRAY|FLASHW_TIMERNOFG`, observed through window and desktop streams: `set` on the flash, unchanged by `FLASHW_STOP` and re-flash, `clear` on activation, `set` again on a new flash, and `clear` before `stream_stopped` when the window closed. Tracker logic is covered by the `[attention]` Catch2 tests.

Tested on the development machine with a stdlib Python WSS client against a WinForms text box window: absolute clicks landed on the exact computed client pixel, edge clamping and relative movement/clamping matched the window frame, Shift+keys, digits, Unicode text (`héllo 👋`, newline) and `release_all` arrived, the wheel scrolled down for positive `dy`, and focus was restored from another foreground application. `not_ready`, `invalid_request` and `not_found` errors were checked. The key table, coordinate mapping, normalization and text validation are covered by the `[input]` Catch2 tests.

### Window events

The host always reports every top-level window to the authenticated session: `window_opened` for each current window right after `authenticated`, then `window_opened`/`window_changed`/`window_closed` as windows appear, change or disappear (PROTOCOL.md §5.12). Each event carries the whole window object: `hwnd`, `pid`, `image_name` (e.g. `ms-teams.exe`), `title`, `role` (`main`/`owned`/`popup`/`tool`), `owner`, `rect` (virtual-screen physical pixels) and `state` (`normal`/`minimized`/`maximized`). The client decides which windows to present, e.g. by starting a `window` stream for each new `ms-teams.exe` `main`/`owned` window.

`WindowMonitor` (`src/host/WindowTracker.hpp/.cpp`) runs one thread with out-of-context `SetWinEventHook` hooks for top-level create/destroy/show/hide/location/name/cloak, move-size end and minimize events. A burst of notifications arms a high-resolution waitable timer (about 2 ms after the first event, at most once per 16 ms). The thread then takes an `EnumWindows` snapshot of visible, uncloaked, non-empty windows. Rectangles come from DWM extended frame bounds; image names are cached per live process. A 250 ms poll catches unannounced changes. On the network thread, `WindowList` diffs each snapshot against the previous one into closed → opened → changed events.

Decisions: events are session-level and unfiltered so that application grouping and presentation policy stay in the client (an earlier per-stream, per-application-family design with z-order and an opt-out flag was judged too complex). `role` follows the taskbar rule (unowned activatable or `WS_EX_APPWINDOW` → `main`) and is advisory. Geometry uses DWM extended frame bounds, expected to match what WGC captures, rather than `GetWindowRect` (includes invisible resize borders). Rejected alternatives: polling only (latency and CPU), hooks only (Windows does not announce every change), and delta updates (clients would need merge logic).

Limitations: z-order and focus are not reported (icons are requested separately, see below); `role` is a heuristic for applications that draw custom frames; cloaked windows (other virtual desktops) are reported as closed; the host must run in the interactive session.

Verified live with a PowerShell/WinForms application: about 15 existing windows reported after authentication; `window_opened` for the new main window and its owned dialog (`role` `owned`, `owner` set); `window_changed` for the moved and renamed dialog and for minimizing the main window (Windows hides the owned dialog, which is then reported closed); `window_closed` on close. `[windows]` Catch2 tests cover role classification, the snapshot diff and handle reuse.

### Window icons

`get_window_icon` (`hwnd`, optional `size` 16–256, default 256) replies with `window_icon`: a standard-base64 32-bit PNG with straight alpha, at most `size`×`size`, plus `width`, `height` and `source` (PROTOCOL.md §5.13). `src/host/WindowIcon.cpp` uses the window's own icon (`WM_GETICON` via `SendMessageTimeout` with a 200 ms hung-window limit, then the class icon) when it is at least `size` pixels wide. Otherwise it extracts the process executable's first icon at `size` with `SHDefExtractIconW`, and falls back to the smaller window icon. WIC converts the `HICON` (`CreateBitmapFromHICON`, which applies masks for icons without alpha), scales it down with high-quality cubic interpolation if needed and encodes the PNG. Extraction runs on a dedicated one-thread pool so hung windows and disk reads never stall the network thread.

Decisions: on request rather than in every window event, because icons are large and rarely change; the executable icon is preferred when the window's icon is small, because `WM_GETICON` usually yields only 32 px images while executables typically carry 256 px images. Rejected alternatives: `IShellItemImageFactory` (returns an `HBITMAP` whose alpha handling varies), sending icons inside `window_opened` (bulk at login), and upscaling small icons on the host (clients can scale).

Limitations: per-window icons smaller than `size` are replaced by the application icon; windows hosted by another process (e.g. `ApplicationFrameHost.exe`) may show the host process icon; taskbar overlay badges are not included; icon changes are not announced.

Verified live: 256×256 icons with transparency for Teams, CLion, Slack, Outlook, Edge, VS Code, Explorer, Task Manager and Windows Terminal (`source` `executable`); `size` 32 returned the 32×32 window icon (`source` `window`); an unknown handle gave `not_found`, a malformed handle and out-of-range sizes gave `invalid_request`. `[icons]` Catch2 tests cover conversion, downscaling and window-icon preference.

### Clipboard

`ClipboardMonitor` (`src/host/Clipboard.hpp/.cpp`) runs one thread with a message-only window registered with `AddClipboardFormatListener`. Each `WM_CLIPBOARDUPDATE` with a new `GetClipboardSequenceNumber` sends `clipboard_changed` (sequence and available formats, no content) to the authenticated session. `get_clipboard` requests are queued to the same thread, which opens the clipboard (retrying for ~100 ms), copies `CF_UNICODETEXT`, `"HTML Format"` and `"PNG"`/`CF_DIB` out, closes it, then converts: text to UTF-8, the HTML fragment by its header offsets, DIBs to PNG via WIC (the DIB gets a `BITMAPFILEHEADER` and is decoded with the WIC BMP decoder). The JSON reply is serialized on that thread, so large images do not stall video sends; the network thread only queues the finished string.

The legacy `set_clipboard` path retains its combined 10 MiB text/HTML/base64-PNG budget. The owning thread prepares UTF-16, HTML, PNG and white-composited `CF_DIB` representations before replacing the clipboard. It also prepares a supported-format backup. If a later OS write fails, it attempts rollback and reports failure, never success with a partial list. Arbitrary third-party delayed-render formats cannot be restored atomically. The monitor recognizes its own writes and suppresses notification loops.

Native clients negotiate optional bulk version 1 without changing authentication protocol 1. Only an old host's `unknown_type` response enables legacy text/HTML/base64-PNG fallback; files are unavailable in that mode. With negotiation, files/folders and PNG bytes use a separate pinned, same-authority WSS socket opened by the client. Metadata and lifecycle remain on control. Excluded host content is announced as excluded without content and is never enumerated or fetched. Small text/HTML-only transfers retain the short control route. See [`PROTOCOL.md` §5.11](PROTOCOL.md#511-clipboard) for the normative contract.

Enable **Clipboard Sync** on macOS, or **Synchronize clipboard while BeamIt is active** on Windows. Manual Send/Get commands remain available with automatic sync disabled. Both clients show confirmation with selected-root count and bytes, and progress/Cancel for automatic and confirmed bulk work. Paste waits for host publication, then rechecks the same focused stream and local clipboard; decline, cancel, failure or stale state suppresses the paste. macOS explicit paste/manual upload preserves the concealed-content `sensitive` marker; concealed content is not automatically pushed. Host sensitive writes exclude Windows history, cloud clipboard and clipboard monitors.

Default automatic transfer requires **less than 500,000,000 regular-file bytes AND at most 5 selected roots**, in either direction. A folder counts as one root but all descendant file bytes count. Exactly 500,000,000 bytes or six roots requires confirmation before payload. macOS UserDefaults keys are `clipboardBulkByteThreshold` and `clipboardBulkEntryThreshold`; Windows nonsecret `%LOCALAPPDATA%\BeamIt\windows-client.json` uses `clipboard_bulk_byte_threshold` and `clipboard_bulk_entry_threshold`. Valid ranges are 0–2,000,000,000 bytes and 0–64 roots. Invalid values produce diagnostics and use 500,000,000/5. No threshold settings UI or CLI was added.

Hard limits are 2,000,000,000 regular-file bytes, 64 roots, 4,096 manifest nodes, 4 MiB manifest, 255-byte UTF-8 components and 4,096-byte relative paths. PNG has a separate 64 MiB encoded limit, 16,384 pixels per side and 64 Mpixel. Multiple regular files, nested/empty folders and hidden regular entries are supported. Unsafe/colliding names, symlinks/reparse points, special/unreadable files and file promises are rejected as a whole; no partial file list is published. RTF, move/cut, resume and filesystem metadata/ACL replication are unsupported. Any authenticated password holder can request nonexcluded host clipboard content.

Files are copied, not moved. Private immutable sender spools and receiver staging are hashed off the UI/control/capture/encode paths. Frames are at most 256 KiB; payload is paced at 8 MiB/s with a 1 MiB burst/queue bound. Transfers have 30-second no-progress and 30-minute absolute deadlines. Success requires receiver native publication, not queued bytes or END. Cancellation/disconnect cleans outgoing and unpublished data; restart requires a new transfer.

Staging defaults to `%LOCALAPPDATA%\BeamIt\ClipboardStaging` on Windows and `~/Library/Application Support/BeamIt/ClipboardStaging` on macOS (within the app home/container), with role-specific `host`/`client` subdirectories. The shared per-machine-user application root has an 8,000,000,000-byte quota, including live reservations and 128 MiB scratch per operation. Startup recovery preserves live owners. **Windows host/client published receiver files are never automatically deleted.** Stop transfers, clear the OS clipboard and close consuming applications before manually removing unneeded Windows committed selections; do not remove live ledgers, partials or outgoing directories.

**macOS received `client/committed` files instead use replacement-and-restart cleanup.** The app observes clipboard change count independently of connections and sync enablement, and attempts cleanup after replacement, at startup (including previously retained selections) and within a two-second best-effort shutdown window. Live committed leases and conservative legacy ownership checks protect other instances; failures retain quota-accounted material and surface a non-secret diagnostic. Forced exit or stalled work can leave files for later recovery. This can interrupt consumers and leave stale clipboard URLs; it does not detect paste completion or provide secure erasure. Source files and independent pasted destination copies are never deletion targets. See [macOS storage/recovery instructions](clients/osx/README.md#storage-safety-and-compatibility), including the limitation of concurrently starting older binaries and safe manual cleanup of residual private staging.

Verification status: focused Windows host authenticated-route/storage tests and Windows client mock-WSS manager/settings tests pass; the v145 WinUI application builds. These use private fixtures/injected native clipboard facades, not the user's clipboard. macOS code, standalone commands and native test procedure are provided in [the macOS guide](clients/osx/README.md), but native Mac compilation/runtime is **UNAVAILABLE on the Windows development machine**. Native UI/application paste, cross-machine LAN, rollback and concurrent streaming stress remain **NOT RUN** for the bulk feature. Existing historical live checks covered only legacy text/HTML/base64-PNG, not these new native bulk flows. `[clipboard]` covers conversion helpers; hidden `[.clipboard-live]` overwrites the real clipboard and must be run only deliberately.

### Transport decisions and rejected alternatives

- **WebSockets over TLS** (requested): easy to configure, browser-compatible and passes proxies/firewalls as HTTPS. TCP head-of-line blocking remains, so latency is bounded by the two-frame send queue and IDR recovery rather than by datagram loss handling. WebRTC/QUIC transports were not chosen for this pass.
- **Schannel (boost-wintls) instead of OpenSSL:** OpenSSL from source needs Perl (unavailable on the build machine), and a prebuilt binary would add an unpinned toolchain dependency. Schannel is the OS TLS stack and gets OS security updates. Limitations: wintls attaches private keys through legacy CryptoAPI (not CNG/NCrypt), so the self-signed key uses the Microsoft Enhanced RSA and AES provider, and only RSA PKCS#8 PEM keys import.
- **Password authentication inside TLS** rather than a PAKE (for example SRP/OPAQUE) or TLS-PSK: browsers cannot use TLS-PSK, and the shared-password policy is satisfied by a PBKDF2 key plus mutual HMAC proofs. Channel binding is not available in browsers, hence the fingerprint pinning recommendation.
- **Previous plaintext TCP stream** (`nc | ffplay` test): removed together with the file recorder; the WSS host is the only mode.

`StreamPipeline::stop()` joins its capture/encode thread on the network thread, which can briefly block other sockets while an encoder initializes; acceptable for this version. The server holds a process-wide COM MTA reference (`CoIncrementMTAUsage`): otherwise the MTA is torn down after the last stream thread exits and C++/WinRT's cached WGC activation factory points into an unloaded DLL (observed as an access violation on the next window stream).

## Removed test modes

The CLI previously also offered a five-second raw Annex B file recorder (`--output`), an unauthenticated one-client plaintext TCP streamer for `nc | ffplay` (`--insecure-test-stream`), window listing and target selectors (`--list-apps`, `--app`, `--hwnd`, `--desktop`), stream defaults and backend overrides (`--codec`, `--fps`, `--bitrate`, `--encoder`, `--capture`), the `--serve` flag and D3D12/NVENC capability probes (`--probe-encoders`, `--probe-nvenc`). They were development aids and have been removed; sources, capture API, codec and rate are now selected by clients over the authenticated protocol (`list_windows`, `start_stream`). Results recorded with them remain in this document as historical measurements.

To inspect stream output, save the binary payloads (after the 32-byte header) from a WSS client and analyze the Annex B access units with FFmpeg, for example `ffprobe -v error -show_entries frame=pict_type,key_frame -of csv=p=0 stream.h264`. Expect one IDR every 60 pictures, only P-pictures in between and no B-pictures.

## Non-goals

Unless requirements change, BeamIt should **not** focus on:

- Windows 10 or older
- Gamepad / controller support
- Legacy capture APIs when modern alternatives exist
- A local end-user GUI on the host machine
- General-purpose remote desktop compatibility with every existing client
- Moonlight/Sunshine protocol compatibility
- Internet connectivity, cloud services and NAT traversal
- Native notification bridging in the initial application-remoting milestone

## Open questions

These remain open before client/network implementation:

- Which macOS UI/language and rendering integration should the first client use?
- How should application windows, popups, geometry, DPI and focus map to local client windows?
- Should video use one stream per window or a shared surface with window metadata?
- Which standard password-based session protocol, KDF and authenticated transport meet the latency requirements?
- How should each server instance configure its listen endpoints and target application?
- Which codec and stream settings best fit macOS hardware decoding?
- Is explicit failure acceptable on GPUs without D3D12 Video Encode, or is a fallback backend required?
- When should optional audio be introduced after Teams window behavior is validated?

## Development notes

- Keep the host Windows 11+ only; build the client for macOS first and Windows afterward.
- Prefer modern C++26 idioms.
- Prefer the lowest-latency path that is still maintainable.
- Avoid assuming protocol choices, codec choices, or capture APIs without documenting the tradeoff.
- If there is uncertainty, ask before locking in a design.

## Build

This project uses CMake and C++26.
Use the IDE's configured CMake version for configure/build steps; do not assume the command-line `cmake` installation matches the project requirements. `scripts\Build-Release.ps1` uses the CMake bundled with Visual Studio (Build Tools) 2026 by default.
All host targets and dependencies use the static MSVC runtime (`/MT`, `/MTd`; Opus via `OPUS_STATIC_RUNTIME`), so `BeamIt.exe` and `BeamItInputHelper.exe` run without the Visual C++ redistributable.
For implementation details, inspect `CMakeLists.txt`.

Boost **1.90.0**, including Beast and its transitive dependencies, is downloaded by CPM/CMake from the official CMake release archive with a pinned SHA-256. Only the Beast dependency graph is enabled; upstream tests, examples and fuzzers are disabled. `BeamIt` and `BeamItTests` link `Boost::beast`. The first configuration requires network access; subsequent configurations reuse the populated source. Run the `[beast]` test filter through CLion's `BeamItTests` configuration for an in-memory HTTP/WebSocket upgrade parsing check. Boost.JSON is also enabled for signaling messages, and boost-wintls **1.0.0** is downloaded by CPM (`DOWNLOAD_ONLY`, pinned SHA-256) and wrapped in the local `beamit_wintls` interface target, which links `crypt32`, `secur32` and `bcrypt` and adds MSVC `/bigobj` (the coroutine server exceeds the default object section limit). `_WIN32_WINNT` is set to Windows 10+ (`0x0A00`).

### NVIDIA interface headers for backend exploration

CMake extracts NVIDIA's **Video Codec SDK 13.0.37** from the locally supplied `vendor/Video_Codec_SDK_13.0.37.zip` into `vendor/nvidia_nvend` during configuration, using `cmake/NvidiaNvenc.cmake`. The archive's SHA-256 is pinned (`828c5382a9999191eebd26fc5e3c62dc545aeccd95b6e307d9f7de5103889954`); extraction retains the upstream `Interface/` directory and license files. Both the ZIP and generated directory are ignored by Git. Obtain the SDK archive from NVIDIA and place it at that path before configuring. Use CLion's CMake profile to configure/build; set `-DBEAMIT_FETCH_NVENC_INTERFACE=OFF` to skip this optional SDK integration. No network download is performed for this SDK.

Unlike the previous headers-only 13.1.15 package, this is the full SDK archive. BeamIt uses only its `Interface/` headers, not the C++ `NvEncoder` wrapper, samples or bundled libraries. Preserve the SDK's license files and header copyright/permission notices. No CUDA toolkit or native encoder runtime is installed.

`NVIDIA::NVENCHeaders` is an interface-only CMake target used by the optional native encoder, which loads `nvEncodeAPI64.dll` from System32 at runtime. Disabling the SDK integration makes the automatic search log the omission and use D3D12.

The previous 13.1 headers exceeded the development driver's maximum API 13.0. With the genuine SDK 13.0.37 headers, the former `--probe-nvenc` diagnostic reported **headers 13.0, driver maximum 13.0** on the Quadro T1000: **H.264 High444 profile YES, YUV444 encode capability YES, planar YUV444 input YES**. This demonstrated native NVENC exposes a 4:4:4 path that the current D3D12 queries do not expose on this driver. The SDK's real versioned structures are used, not rewritten version constants.

## Repository files

The macOS client sources live in `clients/osx/BeamIt/BeamIt/`. `BeamItApp.swift` owns the app scene and menus, while `ContentView.swift` owns connection/source selection. `BeamItConnection.swift` handles signaling; its wire/source models and TLS certificate delegate live in `BeamItConnectionModels.swift` and `CertificatePinDelegate.swift`. Audio signaling, v2 framing, Opus encoding/decoding, microphone capture and local playback live in `BeamItAudioSession.swift`, `BeamItAudioModels.swift` and `BeamItAudioCodec.swift`, using the `Opus/` Clang module shim. Host window events are kept in `BeamItHostWindowList.swift` (model in `BeamItHostWindow.swift`), and `BeamItStreamManager.swift` owns stream windows and application connection modes. Stream reception (`BeamItVideoStream.swift`), VideoToolbox decoding (`BeamItVideoDecoder.swift`), native window lifecycle (`BeamItStreamWindowController.swift`), aspect-fit layout (`BeamItStreamSurface.swift`), frame presentation (`BeamItFrameView.swift`), scaling-menu state (`BeamItScalingMenu.swift`) and anti-idle movement (`BeamItAntiIdle.swift`) are separate files. Small related models and private helpers stay with their owning component.

- `include/beamit/capture/Capturer.hpp` — common capture interface and target types
- `include/beamit/capture/DxgiCapturer.hpp` and `src/capture/DxgiCapturer.cpp` — DXGI monitor capture backend
- `include/beamit/capture/WgcCapturer.hpp` and `src/capture/WgcCapturer.cpp` — WGC monitor/window capture backend
- `include/beamit/media/Encoder.hpp` — common asynchronous encoder interface
- `include/beamit/media/D3D12VideoEncoder.hpp` and `src/media/D3D12VideoEncoder.cpp` — H.264/H.265 D3D12 hardware encoder
- `include/beamit/media/NvencVideoEncoder.hpp` and `src/media/NvencVideoEncoder.cpp` — DirectX 11 NVENC H.264/HEVC 4:4:4 encoder
- `include/beamit/media/AutoVideoEncoder.hpp` and `src/media/AutoVideoEncoder.cpp` — default codec-preserving encoder selection
- `include/beamit/media/VideoFrame.hpp` — shared captured-frame and encoded-packet types
- `PROTOCOL.md` — WSS signaling/stream protocol v1 specification
- `src/main.cpp` — CLI entry point for the WSS host
- `src/host/HostServer.hpp/.cpp` — host entry point: TLS listener, desktop monitors (attention, clipboard, windows) and the network thread
- `src/host/wss/` — the `PROTOCOL.md` implementation (Beast + wintls, Asio coroutines), namespace `beamit::host::wss`:
  - `HttpFrontend` — TLS/HTTP connections, the test page, CSP and WebSocket upgrades of `/control` and `/streams/…`
  - `ControlSession.hpp/.cpp` — signaling session: authentication, table-driven message dispatch, stream lifecycle
  - `ControlInput.cpp` — keyboard/mouse messages (§5.9); `ControlDesktop.cpp` — windows, icons, clipboard and attention (§5.2, §5.10–5.13); `ControlStats.cpp` — periodic `stream_stats` (§5.15)
  - `StreamSocket` — per-stream binary socket with bounded video queue; `Fields` — shared JSON field validation and HWND text helpers
- `src/host/StreamPipeline.hpp/.cpp` — per-stream capture/encode thread
- `src/host/InputInjector.hpp/.cpp` — remote keyboard/mouse injection, key table, coordinate mapping and focus
- `src/host/AttentionMonitor.hpp/.cpp` — shell-hook taskbar attention (flash) tracking
- `src/host/Clipboard.hpp/.cpp` — clipboard change listener and text/HTML/PNG reader/writer
- `src/host/WindowTracker.hpp/.cpp` — top-level window tracking (WinEvent hooks, snapshots, diffs)
- `src/host/WindowIcon.hpp/.cpp` — window/executable icon extraction and PNG conversion
- `src/host/TlsIdentity.hpp/.cpp` — PEM certificate loading and persistent self-signed certificate
- `src/net/Crypto.hpp/.cpp` — CNG random, base64url, PBKDF2, HMAC and authentication proofs
- `src/net/Protocol.hpp` — protocol constants and binary frame header
- `src/media/BitstreamInfo.hpp/.cpp` — SPS parsing for codec strings, chroma format and bit depth
- `tests/ProtocolTests.cpp` — protocol and bitstream unit tests
- `tests/InputTests.cpp` — input mapping and validation unit tests
- `tests/AttentionTests.cpp` — taskbar attention tracker unit tests
- `tests/WindowTrackerTests.cpp` — window role and window-list unit tests
- `tests/WindowIconTests.cpp` — icon PNG conversion and source-selection tests
- `tests/WssFieldsTests.cpp` — signaling field validation and HWND text round-trip tests
- `scripts/Start-BeamItServer.ps1` — creates per-instance password/certificate files and starts the WSS host
- `scripts/Build-Release.ps1` — Release build of host and Windows client, packaged into `dist\` (see *Release packages*)
- `scripts/build-macos-release.sh` — Release build of the macOS client into `dist/BeamIt-macOS.zip` (run on a Mac)
- `src/ApplicationWindows.hpp` and `src/ApplicationWindows.cpp` — window listing and PID selection heuristic (`list_windows`, `application` sources)
- `src/media/CodecHeaders.hpp` and `src/media/CodecHeaders.cpp` — encoder-specific Annex B parameter-set generation
- `CMakeLists.txt` — CMake build configuration
- `cmake/CPM.cmake` — dependency bootstrap for CPM
