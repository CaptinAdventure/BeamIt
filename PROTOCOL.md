# BeamIt streaming protocol, version 1

This document is the authoritative contract between the BeamIt host and
clients. The test web client will be written against this document in a later
pass. All values below are normative unless marked *informative*.

## 1. Overview

A BeamIt host serves one TLS port. Everything on that port is HTTPS / WSS:

| Path                                | Kind                    | Purpose                                         |
|-------------------------------------|-------------------------|-------------------------------------------------|
| `GET /`                             | HTTPS                   | Test web client page                            |
| `GET /control`                      | WebSocket (text, JSON)  | The single **signaling** ("master") socket      |
| `GET /streams/{stream_id}?token=…`  | WebSocket (binary)      | One **stream** socket per video stream          |
| `GET /audio/{audio_id}?token=…`     | WebSocket (binary)      | One full-duplex **audio** socket per host instance |

Plaintext HTTP and `ws://` are not served. Any other path returns `404`.

Typical session:

```text
client                                   host
  |--- WSS /control ------------------------>|
  |<-------------------------- hello --------|  (auth challenge)
  |--- authenticate ------------------------>|
  |<------------------- authenticated -------|  (mutual proof)
  |<------------------- window_opened -------|  (every host window, §5.12)
  |--- list_windows ------------------------>|
  |<------------------------- windows -------|
  |--- start_stream ------------------------>|  (host starts capture + encoder)
  |<-------------------- stream_offer -------|  (codec parameters + dedicated URL)
  |=== WSS /streams/{id}?token=… ===========>|
  |<========== binary video frames ==========|
  |<-------------------- stream_config ------|  (only when the encoder is reconfigured)
  |<--------------------- stream_stats ------|  (every 10 s: host time + per-stream metrics, §5.15)
  |--- mouse_move / mouse_button / key ----->|  (input, tagged with stream_id)
  |<------------------------ attention ------|  (taskbar flash set/clear, §5.10)
  |<-------- window_changed / window_closed -|  (§5.12)
  |<----------------- clipboard_changed -----|  (host clipboard changed, §5.11)
  |--- get_clipboard ----------------------->|
  |<------------------------- clipboard -----|  (text / HTML / PNG)
  |--- set_clipboard ----------------------->|
  |<--------------------- clipboard_set -----|
  |--- stop_stream ------------------------->|
  |<------------------ stream_stopped -------|
```

## 2. Transport and security

* TLS is provided by Windows Schannel (TLS 1.2 or 1.3, AEAD suites). The host
  presents either an operator-provided certificate or a persistent
  self-signed certificate. The host logs the certificate SHA-256 fingerprint
  at startup; clients that cannot validate the chain **should** pin it.
  Browsers must accept a self-signed certificate once by opening
  `https://host:port/`.
* The host is protected by one shared password. The password itself never
  crosses the wire (see §4). Authentication is required before any other
  signaling command is accepted.
  Local password rotation changes the salt/verifier and invalidates pending
  authentication challenges (reconnect for a new `hello`). The operator may
  keep an already-authenticated session authorized or disconnect it with
  close code `1008`. A local per-stream disconnect uses `stream_stopped`
  with reason `requested`; no new client-side command is required.
* Only one authenticated signaling session exists at a time. A newer
  successful authentication **supersedes** the older one: all of the older
  session's streams are stopped and its socket is closed with code `4001`.
  (This keeps page reloads working.)
* Stream sockets are authorized by a single-use, unguessable token that is
  bound to the signaling session that requested the stream (§6).
  The audio socket uses the same authorization model (§5.16).
* If a browser `Origin` header is present on any WebSocket upgrade, its
  `host:port` must equal the request `Host` header, otherwise the upgrade is
  rejected with `403`. Non-browser clients may omit `Origin`.
* Limits: signaling messages are at most 64 KiB before authentication and
  16 MiB afterwards (for `set_clipboard`, §5.11.3); an unauthenticated control
  socket is closed after 10 s; at most 8 concurrent streams per session.
  The WebSocket layer uses ping/pong keep-alives; idle peers are dropped
  after about 30 s without a response.

## 3. Signaling messages

Signaling frames are UTF-8 **text** WebSocket messages, each containing one
JSON object. Binary messages on `/control` are a protocol violation (close
code `1003`).

Every message has a string `type`. Client requests may carry an `id` (a
string, or an integer in ±2^53); the host copies it into the direct reply or
error. Receivers **must** ignore unknown fields. Unknown `type` values
produce an `error` with code `unknown_type` but do not close the socket.

### 3.1 Errors

```json
{ "type": "error", "id": 7, "code": "invalid_request", "message": "…", "stream_id": "…" }
```

`id` and `stream_id` are present only when applicable. Codes:

| Code                 | Meaning                                                         | Closes socket |
|----------------------|-----------------------------------------------------------------|---------------|
| `protocol_version`   | Client's `protocol` is not supported                            | yes (`1002`)  |
| `auth_failed`        | Wrong proof or malformed `authenticate`                         | yes (`1008`)  |
| `not_authenticated`  | Command sent before authentication                              | yes (`1008`)  |
| `invalid_request`    | Malformed JSON, missing/invalid field                           | no            |
| `unknown_type`       | Unknown `type`                                                  | no            |
| `not_found`          | Unknown window / PID / stream                                   | no            |
| `limit_reached`      | Too many concurrent streams                                     | no            |
| `capture_failed`     | Capture could not start for the requested source                | no            |
| `encoder_failed`     | No encoder could be configured                                  | no            |
| `unsupported_codec`  | No `video.codecs` entry can be served within its limits (§5.3)  | no            |
| `audio_failed`       | Host PCM audio endpoint is unavailable                          | no            |
| `not_ready`          | Input sent before the stream socket opened                      | no            |
| `focus_failed`       | Target window could not be brought to the foreground (§5.9)     | no            |
| `input_failed`       | The OS rejected injected input (§5.9)                           | no            |
| `clipboard_unavailable` | The host clipboard could not be opened, read or written (§5.11) | no         |
| `icon_unavailable`   | Neither the window nor its executable has a usable icon (§5.13) | no            |
| `internal_error`     | Unexpected host failure                                         | no            |

## 4. Handshake and authentication

### 4.1 `hello` (host → client, first message)

Sent immediately after the `/control` upgrade.

```json
{
  "type": "hello",
  "protocol": 1,
  "server": "BeamIt",
  "auth": {
    "mechanism": "pbkdf2-sha256-hmac",
    "salt": "base64url",
    "iterations": 600000,
    "server_nonce": "base64url (32 bytes)"
  }
}
```

`salt` is random per host start. `server_nonce` is random per connection.
All binary values in JSON are **base64url without padding** (RFC 4648 §5).

### 4.2 `authenticate` (client → host)

```text
key          = PBKDF2-HMAC-SHA256(password_utf8, salt, iterations, 32 bytes)
client_proof = HMAC-SHA256(key, "BeamIt v1 client" || 0x00 || server_nonce || client_nonce)
server_proof = HMAC-SHA256(key, "BeamIt v1 server" || 0x00 || server_nonce || client_nonce)
```

`||` is byte concatenation of the raw (decoded) nonces. `client_nonce` is
32 random bytes chosen by the client. Browsers can compute all of this with
`crypto.subtle` (`PBKDF2`, `HMAC`, `SHA-256`) and `crypto.getRandomValues`.

```json
{ "type": "authenticate", "protocol": 1, "client_nonce": "base64url", "proof": "base64url" }
```

### 4.3 `authenticated` (host → client)

```json
{ "type": "authenticated", "server_proof": "base64url", "host_time_us": 123456789 }
```

The client **must** compare `server_proof` with its own computation and
disconnect if it differs; this proves the host also knows the password.
On failure the host sends `error` `auth_failed`, waits about one second,
and closes with `1008`. There is one attempt per connection.

*Informative:* an active attacker who impersonates the host (e.g. a user
blindly accepting a different self-signed certificate) can capture one
`proof` and attempt an offline dictionary attack. Use a long random password
and verify the certificate fingerprint.

## 5. Commands (after authentication)

### 5.1 `ping` / `pong`

```json
{ "type": "ping", "id": 1 }
{ "type": "pong", "id": 1, "host_time_us": 123456789 }
```

`host_time_us` uses the same monotonic host clock as `capture_time_us` in
video frames (§7), so clients can estimate host-to-display latency (see
§5.15 for the procedure).

### 5.2 `list_windows`

```json
{ "type": "list_windows", "id": 2 }
{ "type": "windows", "id": 2, "windows": [
    { "hwnd": "0x1A2B3C", "pid": 4242, "title": "Microsoft Teams", "primary": true }
] }
```

Lists visible, capturable top-level windows. `primary` marks windows that
are candidates to be an application's main window (unowned, not tool
windows). For `{"kind":"application"}` the host picks the largest primary
candidate of that process, so several windows of one process may be
`primary: true`. A window is listed even when it has no title; in that case
`title` is an empty string.
`hwnd` is an opaque string; clients must echo it back unchanged.

### 5.3 `start_stream`

```json
{
  "type": "start_stream",
  "id": 3,
  "source": { "kind": "window", "hwnd": "0x1A2B3C" },
  "video": {
    "codecs": [
      { "codec": "av1",  "max_width": 7680, "max_height": 4320, "max_frame_rate": 120, "max_bitrate_kbps": 200000, "max_bit_depth": 10, "color_spaces": [ { "primaries": "bt2020", "transfer": "pq", "matrix": "bt2020" }, { "primaries": "bt709", "transfer": "srgb", "matrix": "bt709" } ], "user_preferred": false },
      { "codec": "h265", "max_width": 7680, "max_height": 4320, "max_frame_rate": 120, "max_bitrate_kbps": 200000, "max_bit_depth": 10, "color_spaces": [ { "primaries": "bt709", "transfer": "srgb", "matrix": "bt709" } ], "user_preferred": true },
      { "codec": "h264", "max_width": 4096, "max_height": 2304, "max_frame_rate": 60,  "max_bitrate_kbps": 100000, "max_bit_depth": 8, "user_preferred": false }
    ],
    "frame_rate": 60, "bitrate_kbps": 20000, "max_bitrate_kbps": 40000
  }
}
```

`source.kind` is one of:

* `"window"` with `hwnd` — one top-level window (Windows.Graphics.Capture);
* `"application"` with integer `pid` — that process's primary window;
* `"desktop"` — the primary monitor.

`source.capture` optionally selects the capture API: `"dxgi"` (DXGI Desktop
Duplication, the default for `"desktop"`) or `"wgc"` (Windows.Graphics.Capture).
Window and application sources always use `"wgc"`; `"dxgi"` for them is an
`invalid_request`. `stream_offer.source.capture` reports the API used.

A minimized window or application target is restored first (as if its
taskbar button were clicked; this normally activates it). If it is still
minimized after about 2 seconds — for example an elevated window the host
cannot control — or closes meanwhile, the reply is `capture_failed`. The
restore is reported like any other change through `window_changed` (§5.12).
Hidden (not visible) windows are rejected with `capture_failed`. When
choosing an `application` window, minimized windows are compared by their
restored size.

`video` and each of its fields are optional; omitted fields default to
`"h264"`, 60 FPS and 48000 kbps. `codec` is `"h264"`, `"h265"` or `"av1"`;
`frame_rate` is 1–240; `bitrate_kbps` is 1–1000000. The host keeps the
codec and picks the best available chroma sampling (§8).

**Codec list.** `video.codecs` is an ordered list describing what the
client can decode, most preferred first. It is additive: when present it
takes precedence over `video.codec`, which older clients keep sending alone.
Each entry has:

| Field              | Meaning                                                            |
|--------------------|--------------------------------------------------------------------|
| `codec`            | `"h264"`, `"h265"` or `"av1"`; unknown values are skipped by the host |
| `max_width`, `max_height` | Largest picture (video pixels) the client can decode with this codec |
| `max_frame_rate`   | Highest frame rate (FPS) it can decode                             |
| `max_bitrate_kbps` | Highest peak bit rate it can decode                                |
| `max_bit_depth`    | Highest luma bit depth it can decode (default 8)                   |
| `color_spaces`     | Ordered list of `{primaries, transfer, matrix}` it can decode and display, most preferred first, using the §5.5 `color` values; default is SDR `bt709`/`srgb`/`bt709` only |
| `user_preferred`   | `true` when the user explicitly chose this codec; at most one entry |

The limits are optional (omitted = unlimited) and are decoder capabilities,
not targets: the host never exceeds them. Selection:

1. If an entry has `user_preferred: true`, the host tries it first, then the
   remaining entries in list order.
2. An entry is usable when the host can encode that codec (§8) and the
   source's video size is within `max_width`×`max_height`. The host does not
   scale, so a larger source makes the entry unusable.
3. The host picks the first `color_spaces` item it can produce for the
   source (HDR items, i.e. `pq`/`hlg`, require `max_bit_depth` of at least
   10) and reports it as `color` (§5.5). If the source is SDR, or no
   listed item is producible, it uses SDR when the list contains it and
   otherwise the entry is unusable. Color is chosen at stream start and
   may change on reconfiguration (a new `stream_config`) within the list.
4. For the chosen entry the host clamps `frame_rate` to `max_frame_rate`
   and the effective peak bit rate to the entry's `max_bitrate_kbps`; the
   average target is lowered to the peak if it would exceed it.
5. If no entry is usable the reply is `unsupported_codec`.

The selected codec is reported in `stream_offer.video.codec` (§5.4) and
never changes during the stream. If a later reconfiguration (for example a
resize) exceeds the chosen entry's limits, the stream ends with `stopped`
reason `encoder_failed` rather than switching codecs.

Encoding uses variable bit rate (VBR): `bitrate_kbps` is the average target
and `max_bitrate_kbps` (0–4000000, default 0) the peak. 0 selects twice the
target; a peak below the target is raised to it. The decoder buffer (VBV)
holds one frame at the average target, so a burst cannot queue much more
than one frame time of data. Drivers may enforce it loosely for key frames.
A D3D12 driver without VBR support falls back to CBR, reported as
`rate_control` (§5.5).

The host captures the first frame and configures the encoder before
replying, so the reply already carries exact decoder parameters. A failure
produces an `error` (`not_found`, `capture_failed`, `encoder_failed`,
`limit_reached`).

### 5.4 `stream_offer` (reply to `start_stream`)

```json
{
  "type": "stream_offer",
  "id": 3,
  "stream_id": "Q2hOc3kV2bTqjG6dAVu0Sg",
  "url": "wss://host:port/streams/Q2hOc3kV2bTqjG6dAVu0Sg?token=…",
  "token_expires_in_ms": 10000,
  "source": { "kind": "window", "hwnd": "0x1A2B3C", "pid": 4242, "title": "Microsoft Teams", "capture": "wgc", "dpi": { "x": 144, "y": 144 } },
  "video": { …video parameters, §5.5… },
  "input": { "mouse_mode": "absolute", "cursor": "video" }
}
```

The `url` authority is copied from the `Host` header of the `/control`
upgrade so it matches the certificate exception the browser already holds.
The client should open it within `token_expires_in_ms`; otherwise the host
stops the stream with reason `token_expired`.

`source.dpi` reports the target monitor's effective Windows display DPI at
stream startup, with positive integer `x` and `y` values. Window/application
streams use the monitor containing the target window; desktop streams use
the primary monitor. This is display scaling metadata, not physical panel
density or the source application's DPI-awareness setting. 96 DPI means
100% scaling; 144 DPI means 150%. Video dimensions and input coordinates
remain video pixels. To obtain a Windows logical size, multiply video width
by `96 / dpi.x` and height by `96 / dpi.y`; clients must then account for
their own display scale. This startup snapshot is not updated by
`stream_config` when the window moves to another monitor. Older hosts may
omit this additive field; clients must not assume a measured DPI in that case.

### 5.5 Video parameters object

```json
{
  "generation": 1,
  "codec": "h264",
  "codec_string": "avc1.F4001F",
  "format": "annexb",
  "width": 1920,
  "height": 1080,
  "chroma_format": "4:4:4",
  "bit_depth": 8,
  "color": {"primaries": "bt709", "transfer": "srgb", "matrix": "bt709", "range": "limited"},
  "frame_rate": 60,
  "bitrate_kbps": 20000,
  "max_bitrate_kbps": 40000,
  "rate_control": "vbr",
  "key_frame_interval": 600,
  "b_frames": 0,
  "encoder": "NVENC D3D11 H.264 4:4:4"
}
```

* `codec_string` is the RFC 6381 string derived from the actual SPS, usable
  directly as WebCodecs `VideoDecoderConfig.codec`. Configure the decoder
  **without** `description` so it accepts Annex B input.
* `color` describes the decoded image: `primaries` (`bt709`, `bt2020`),
  `transfer` (`srgb`, `bt709`, `pq`, `hlg`), `matrix` (`bt709`, `bt2020`) and
  `range` (`"limited"`/`"full"`), also signalled in the SPS VUI. Currently the
  host always streams SDR and reports `bt709`/`srgb`/`bt709`/`limited`,
  regardless of the host display's HDR state. Once the host honours the
  client's `video.codecs[].color_spaces` (§5.3) the value is the negotiated
  one. The same object describes HDR streams: `transfer` `pq` or `hlg` with `bit_depth` above 8 means HDR.
  Clients should tag decoded frames with it instead of letting an HDR/EDR
  display guess, and must re-read it on every `stream_config` (the transfer
  may change between generations). Older hosts omit it; assume the SDR values.
* `format` is `"annexb"` for `h264`/`h265` and `"obu"` for `av1` (§7).
* `width`/`height` are the displayed (captured) size; `codedWidth`/
  `codedHeight` may be passed as the same values.
* `generation` starts at 1 and increments on every encoder reconfiguration
  (size change, frame-rate change, or a bitrate change that could not be
  applied in place, §5.14). An in-place bitrate change keeps the generation.
* `bitrate_kbps` is the average target; `max_bitrate_kbps` is the effective
  peak (after defaulting and clamping, §5.3). `rate_control` is `"vbr"`, or
  `"cbr"` when the encoder had to fall back; with CBR the peak is not used.
* `encoder` is informative only.
* `key_frame_interval` is the periodic IDR interval in pictures: ten seconds
  at the configured frame rate (600 at 60 FPS, 300 at 30 FPS). Startup,
  reconfiguration, explicit requests and network recovery can produce
  earlier keyframes. This is not a guaranteed wall-clock deadline when
  capture/encoding misses frame-rate ticks.
* Pictures are output in decode order equal to display order (I/P only, no
  B-frames), each packet decodes to exactly one picture.

### 5.6 `stream_config` (host → client)

Sent when the encoder is reconfigured: the source size changed, or a
`set_stream_rate` (§5.14) changed the frame rate or a bitrate the encoder
could not change in place. The new generation starts with a key frame.

```json
{ "type": "stream_config", "stream_id": "…", "video": { "generation": 2, … } }
```

Each binary frame carries its generation (§7). A client that receives a
frame with a generation for which it has not yet seen parameters must hold
or drop it until the matching `stream_config` arrives. The host sends
`stream_config` before the first frame of the new generation, but the two
sockets are independent so ordering across them is not guaranteed.

### 5.7 `request_key_frame`

```json
{ "type": "request_key_frame", "stream_id": "…" }
```

Asks for an IDR, e.g. after a decoder error. No reply on success.

### 5.8 `stop_stream` / `stream_stopped`

```json
{ "type": "stop_stream", "id": 4, "stream_id": "…" }
{ "type": "stream_stopped", "id": 4, "stream_id": "…", "reason": "requested" }
```

The host also sends `stream_stopped` unsolicited (without `id`). Reasons:

| Reason           | Meaning                                                    |
|------------------|------------------------------------------------------------|
| `requested`      | Client sent `stop_stream`                                  |
| `source_closed`  | The captured window closed                                 |
| `token_expired`  | The stream socket was not opened in time                   |
| `disconnected`   | The stream socket closed                                   |
| `error`          | Capture/encode failure; `message` gives details            |

The stream socket is closed with code `1000` after `stream_stopped`.

### 5.9 Input (keyboard and mouse)

Input is sent as JSON on the signaling socket. Every input message carries
the `stream_id` of the stream it targets, so a session with several streams
routes each event to the right window. Using the single signaling socket
gives one total order for all input across streams.

Rules common to all input messages:

* The stream must belong to the session and its stream socket must be open;
  otherwise the host replies `not_found` or `not_ready`.
* Successful input produces **no reply** (lowest latency). `id` is optional
  and is only echoed in `error` replies.
* Malformed messages produce `invalid_request` and are not injected.
* Input goes to the host's interactive desktop with `SendInput`. Password
  holders have full input access by policy; confining the pointer to a
  window stream is a usability boundary, not a security boundary.

#### 5.9.1 Mouse mode

Each stream has a mouse mode, initially `"absolute"`:

| Mode         | `mouse_move` fields | Meaning                                                         |
|--------------|---------------------|-----------------------------------------------------------------|
| `"absolute"` | `x`, `y`            | Position in video pixels from the stream's top-left (0,0)       |
| `"relative"` | `dx`, `dy`          | Movement delta (e.g. `movementX/Y` under pointer lock)          |

```json
{ "type": "set_mouse_mode", "id": 9, "stream_id": "…", "mode": "relative" }
{ "type": "mouse_mode", "id": 9, "stream_id": "…", "mode": "relative" }
```

`mouse_mode` is the reply. `start_stream` may also include
`"input": { "mouse_mode": "relative" }`; `stream_offer` always reports the
current mode as `"input": { "mouse_mode": "…" }`. `start_stream` may also
set `input.cursor` (§5.9.11); the offer echoes it as `input.cursor`.

#### 5.9.2 `mouse_move`

```json
{ "type": "mouse_move", "stream_id": "…", "x": 640.5, "y": 360 }
{ "type": "mouse_move", "stream_id": "…", "dx": -3, "dy": 7 }
```

Sending the fields of the other mode is `invalid_request`. Values are
numbers (fractions allowed).

* **Absolute:** `x`/`y` are in the coordinate space of the video
  `width`×`height` of the latest `stream_offer`/`stream_config` (§5.5). The
  host maps them proportionally onto the source's *current* screen
  rectangle — the window's visible frame for window/application streams, the
  primary monitor for desktop streams — and clamps to its edges. While a
  window is being resized, positions may be briefly off until the client
  receives the new `stream_config`.
* **Relative, desktop stream:** deltas are injected as raw relative motion
  (host pointer speed/acceleration apply; games and raw-input applications
  see the deltas).
* **Relative, window stream:** the host adds the delta to the current
  cursor position, clamps it to the window rectangle and moves the cursor
  there, keeping the pointer inside the streamed window (no acceleration;
  raw-input applications see an absolute move). Deltas are in video pixels.

#### 5.9.3 `mouse_button`

```json
{ "type": "mouse_button", "stream_id": "…", "button": "left", "down": true }
```

`button` is `left`, `right`, `middle`, `back` or `forward` (DOM
`MouseEvent.button` 0,2,1,3,4). `left` is the *primary* button even when the
host user swapped buttons. Clients should send a `mouse_move` first so the
click lands at the intended position.

#### 5.9.4 `mouse_wheel`

```json
{ "type": "mouse_wheel", "stream_id": "…", "dx": 0, "dy": 120 }
```

Integers in Windows wheel units: `120` = one notch; each field is optional
(default `0`) and at most ±12000. Positive `dy` scrolls
**down** (DOM `deltaY` sign); positive `dx` scrolls right. Fine-grained
values (high-resolution wheels / touchpads) are allowed. Clients converting
DOM `WheelEvent`s in pixel mode should accumulate and scale (e.g. 1 px ≈
1.2 units).

#### 5.9.5 `key`

```json
{ "type": "key", "stream_id": "…", "code": "KeyA", "down": true }
```

`code` is a physical key name from the UI Events `KeyboardEvent.code`
specification (`KeyA`, `Digit1`, `Enter`, `ShiftLeft`, `ArrowUp`, `F5`,
`Numpad0`, `MetaLeft`, `IntlBackslash`, …). The host translates it to a PC
scan code, so the character produced depends on the **host** keyboard
layout — like a physical keyboard plugged into the host. Unknown codes give
`invalid_request`. Clients should forward auto-repeat `keydown`s as
additional `down: true` messages.

Keys that the client OS or browser reserves (e.g. Ctrl+Alt+Del,
Cmd+Tab) cannot be captured by the client; Ctrl+Alt+Del cannot be injected
on the host at all.

#### 5.9.6 `text`

```json
{ "type": "text", "stream_id": "…", "text": "héllo 👋" }
```

Types Unicode text independent of the host layout (e.g. IME output,
paste-as-typing). At most 1024 UTF-16 code units per message; control
characters other than tab and newline are rejected. A client should send
either `key` or `text` for a given keystroke, never both.

#### 5.9.7 `release_all`

```json
{ "type": "release_all", "stream_id": "…" }
```

Releases every key and button the host holds down for this stream. Clients
should send it when they lose focus (e.g. `blur`, pointer-lock exit). The
host also does this automatically when the stream stops or the signaling
session ends.

#### 5.9.8 `get_input_state` / `input_state`

```json
{ "type": "get_input_state", "id": 11, "stream_id": "…" }
{
  "type": "input_state", "id": 11, "stream_id": "…",
  "x": 412, "y": 87,
  "modifiers": { "shift": false, "control": true, "alt": false, "meta": false,
                 "caps_lock": false, "num_lock": true, "scroll_lock": false },
  "mouse_mode": "absolute"
}
```

Reports the host's current pointer position and keyboard modifiers. It
may be sent once `stream_offer` was received (before that: `not_ready`) and
does not require the stream socket. `x`/`y` are integers in the same video
pixel space as absolute `mouse_move` (§5.9.2), so they can be sent back
unchanged:

* **Desktop stream:** the absolute pointer position relative to the
  primary monitor's top-left. When the pointer is on another monitor the
  values lie outside `0…width-1` / `0…height-1` and may be negative.
* **Window/application stream:** the position relative to the window's
  visible frame, or `-1, -1` when the pointer is outside that rectangle or
  the window is minimized. Containment is geometric: a pointer over another
  window that overlaps the streamed window still reports coordinates.

`modifiers` reflects the whole host keyboard (physical keys and injected
input from any source): `shift`, `control`, `alt`, `meta` (Windows key) are
"held down"; `caps_lock`, `num_lock`, `scroll_lock` are the toggle states.
Clients can use this to synchronize lock keys and to resume relative mode
from the host cursor.

#### 5.9.9 Focus

For window and application streams, a `mouse_button` press, a `key` press
or `text` first makes sure the target window has keyboard focus. The window
counts as focused when the foreground window belongs to the same process
(so the application's own dialogs and pop-ups keep working). Otherwise the
host restores it if minimized and brings it to the foreground. Moves, wheel
and releases never change focus. If focus cannot be obtained, the input is
dropped and an `error` with `focus_failed` is sent (once, until focus
succeeds again). Desktop streams never change focus.

#### 5.9.10 Limitations (informative)

* Windows blocks input into windows of elevated (administrator) processes
  unless the input injector is elevated. The optional host-side
  `--elevate-input` switch uses a separate, same-session UAC-elevated input
  helper; it does not elevate the network host or change any WSS messages.
  All input, focus and pointer/modifier queries for that instance use the
  helper. Password holders thereby gain input access to administrator
  windows on the interactive desktop. UAC denial at startup stops the host.
  Once serving, unexpected helper exit or failed/timed-out local IPC
  **downgrades** the instance to normal (non-elevated) input: sessions and
  streams stay connected, the failed request gets `internal_error`, the host
  logs the failure and shows a local notice. Administrator windows then
  reject input again (`input_failed`). Graceful host shutdown also
  shuts down the helper. Held input is released on stream teardown and
  helper channel disconnect/host exit. Failed injection is reported as
  `input_failed` (rate-limited). The host also logs failed `SendInput` calls,
  at most once every five seconds per input thread, with foreground PID,
  injector/foreground token integrity levels and Win32/query errors
  (the injector is the helper when enabled). UIPI is only a suspected
  cause: Windows does not identify it in `SendInput`'s failure result.
* The secure desktop (UAC prompt, lock screen, Ctrl+Alt+Del screen) cannot
  receive input; the host reports `input_failed` (rate-limited).
* The host must run in the interactive user session (not as a service).
* Pop-up menus outside the window's rectangle cannot be reached through the
  stream of the window that opened them. Clients can open a stream for the
  pop-up itself after its `window_opened` (§5.12).

#### 5.9.11 Pointer shape

By default the host draws the pointer into window/application video
(`"input": { "cursor": "video" }`). A client that draws its own pointer
requests `"input": { "cursor": "client" }` in `start_stream`. The host then
excludes the pointer from WGC capture (DXGI desktop capture never draws it)
and sends the current host pointer shape:

```json
{ "type": "cursor", "stream_id": "…", "shape": "text" }
```

once after the offer and then whenever it changes (polled about every
16 ms). `shape` is one of `default`, `text`, `pointer`, `wait`, `progress`,
`crosshair`, `not-allowed`, `move`, `ns-resize`, `ew-resize`, `nwse-resize`,
`nesw-resize`, `help` (CSS cursor names) or `none` (the host pointer is
hidden). Application-defined custom cursors are reported as `default`. The
shape is global to the host desktop; clients apply it only while their
pointer is over the stream's video. Any other `input.cursor` value is
`invalid_request`. Hosts that do not support this omit `input.cursor` from
the offer; clients must then rely on the pointer drawn into the video.
A host with no physical mouse may report `none`.

### 5.10 `attention` (host → client)

Reports taskbar attention requests (`FlashWindowEx`/`FlashWindow`, e.g. a
Teams chat or incoming call) so the client can replicate them locally (macOS
Dock bounce via `NSApp.requestUserAttention`, Windows `FlashWindowEx`). It is
an unsolicited event with no `id` and no reply.

```json
{
  "type": "attention",
  "stream_id": "Q2hOc3kV2bTqjG6dAVu0Sg",
  "state": "set",
  "window": { "hwnd": "0x1A2B3C", "pid": 4242, "title": "Microsoft Teams" }
}
```

| Field      | Meaning                                                                  |
|------------|--------------------------------------------------------------------------|
| `state`    | `"set"`: the window started requesting attention; `"clear"`: it stopped  |
| `window`   | The requesting window; `title` is omitted if the window no longer exists |

Scope:

* **Window streams** receive events for every top-level window of the
  streamed window's process (`pid`), not only the streamed `hwnd`, because
  applications such as Teams flash secondary windows. `window.hwnd` tells the client which one; it
  may differ from the stream's `source.hwnd`.
* **Desktop streams** receive events for all windows.
* Each event is sent once per matching stream, so a client with several
  streams may receive the same transition several times (distinct
  `stream_id`).

Delivery:

* Right after `stream_offer`, the host sends one `"set"` for every window in
  the stream's scope that is currently requesting attention, then live
  transitions. Events are only sent for streams whose `stream_offer` has been
  sent; nothing is replayed after `stream_stopped`.
* `"set"` is sent once per request; repeated flash cycles do not resend it.
* `"clear"` is sent when the window is activated (on the host, including by
  remote input focus, §5.9.9) or destroyed. A destroyed streamed window's
  `"clear"` precedes its `stream_stopped`.
* Flash requests of the window that is already in the foreground are
  ignored, matching the Windows taskbar.

Limitations (informative): the host observes the Windows shell hook
(`HSHELL_FLASH`/`HSHELL_WINDOWACTIVATED`/`HSHELL_WINDOWDESTROYED`). Windows
does not report `FLASHW_STOP`, or the end of a counted flash, distinguishably
from ordinary title/icon redraws. Such windows remain `"set"` until activated
or destroyed, which matches the taskbar button that stays highlighted until
activation. Badge overlays (e.g. unread counts on the taskbar icon) and toast
notifications are not reported. The host must run in the interactive user
session.

### 5.11 Clipboard

Session-level (no `stream_id`): lets a client mirror the host clipboard
locally (§5.11.1–2) and copy its own clipboard to the host (§5.11.3).

#### 5.11.1 `clipboard_changed` (host → client)

Sent to the authenticated session whenever the host clipboard changes. It
carries no content; the client calls `get_clipboard` if it wants the data.

```json
{ "type": "clipboard_changed", "sequence": 917, "formats": ["text", "html"], "excluded": false }
```

* `sequence` is the Windows clipboard sequence number; it increases on every
  change. One copy operation may produce several notifications (applications
  often add formats one by one); clients should debounce or compare
  `sequence` with the latest `clipboard` reply.
* `formats` lists which of `"text"`, `"html"` and `"image"` are available.
  Negotiated bulk peers can also receive `"files"` (§5.11.4).
* `excluded` is `true` (and `formats` empty) when the owner marked the content
  with `ExcludeClipboardContentFromMonitorProcessing`, as password managers
  do. Clients should not fetch or mirror such content.

#### 5.11.2 `get_clipboard` / `clipboard`

```json
{ "type": "get_clipboard", "id": 8, "formats": ["text", "html", "image"] }
```

`formats` is optional (default: all three) and must be a non-empty array of
`"text"`, `"html"`, `"image"`. Reply:

```json
{
  "type": "clipboard",
  "id": 8,
  "sequence": 917,
  "text": "Bold & café",
  "html": "<b>Bold</b> &amp; café",
  "image": { "mime_type": "image/png", "width": 320, "height": 200, "data": "iVBORw0KGgo…" },
  "omitted": [ { "format": "image", "reason": "too_large" } ]
}
```

* Each content field is present only if requested and available.
  `sequence` identifies the clipboard state that was read.
* `text`: `CF_UNICODETEXT` as a JSON string (Windows `\r\n` line endings are
  preserved).
* `html`: the fragment of the Windows `"HTML Format"` data (between
  `StartFragment` and `EndFragment`, or the whole document if those are
  missing), suitable for the client's `text/html` clipboard flavour.
  Invalid UTF-8 is replaced with U+FFFD.
* `image`: PNG, **standard base64 with padding** (RFC 4648 §4, usable in a
  `data:image/png;base64,` URL), unlike the base64url used elsewhere. An
  application-provided `"PNG"` format is passed through (keeping
  transparency); otherwise the device-independent bitmap is converted
  (opaque).
* Size limit: text bytes + HTML bytes + base64 image characters must not
  exceed **10 MiB** (10,485,760) per reply, counted before JSON escaping and
  filled in the order text, HTML, image. A format that does not fit is listed
  in `omitted` with reason `"too_large"`; request fewer formats to fetch it
  alone.
* Other `omitted` reasons: `"excluded"` (see §5.11.1; nothing is returned)
  and `"unsupported"` (the data could not be decoded or converted).
* If another application holds the clipboard open for more than about
  100 ms, or it cannot be read, the reply is `error`
  `clipboard_unavailable`.
* Replies to `get_clipboard` may arrive after later replies (reading and PNG
  conversion happen off the network thread); match them by `id`.

#### 5.11.3 `set_clipboard` / `clipboard_set`

Replaces the whole host clipboard, as a local copy would:

```json
{
  "type": "set_clipboard",
  "id": 9,
  "text": "Hello ✓",
  "html": "<b>Hello</b> ✓",
  "image": { "mime_type": "image/png", "data": "iVBORw0KGgo…" },
  "sensitive": false
}
```

* At least one of `text`, `html`, `image` is required; omitted formats are
  not on the clipboard afterwards. Include `text` with `html`, because many
  applications only paste plain text; the host does not derive one from the
  other.
* `text` becomes `CF_UNICODETEXT`. `html` is a fragment that the host wraps
  in the Windows `"HTML Format"` header.
* `image.data` is a PNG in standard base64 (padding optional);
  `mime_type` is optional and must be `"image/png"`. The host places it as
  `"PNG"` (keeping transparency) and as a 32-bit `CF_DIB` (alpha composited
  onto white, since most applications ignore DIB alpha). Images are limited to
  16384 pixels per side and 64 Mpixel.
* `sensitive: true` (default `false`) marks the content as excluded from
  Windows clipboard history, cloud clipboard and clipboard monitors
  (`ExcludeClipboardContentFromMonitorProcessing`,
  `CanIncludeInClipboardHistory` = 0, `CanUploadToCloudClipboard` = 0). Use it
  for passwords (e.g. macOS `org.nspasteboard.ConcealedType`). The host will
  then report it as `excluded` to `get_clipboard` too.
* The same 10 MiB budget applies: text bytes + HTML bytes + base64 image
  characters. Larger requests get `invalid_request`; messages over 16 MiB
  close the socket with `1009`.
* Reply on success: `{ "type": "clipboard_set", "id": 9, "sequence": 962 }`.
  The host does **not** send `clipboard_changed` for its own write, so
  clients do not loop; `sequence` is the new clipboard sequence number.
* Errors: `invalid_request` (missing/ill-typed fields, invalid base64 or PNG,
  too large) and `clipboard_unavailable` (clipboard held by another
  application for more than about 100 ms, or the write failed).
  Supported-format preparation happens before replacement. If an OS write
  fails after clearing the clipboard, BeamIt attempts supported-format
  rollback; arbitrary third-party delayed formats cannot be restored
  atomically. Failure is never acknowledged as success. Replies may arrive
  after later replies; match them by `id`.

Unnegotiated peers cannot transfer files. RTF and unrelated formats remain
unsupported.

#### 5.11.4 Optional bulk version 1

The authentication protocol remains **1**. After authentication, a client
may send `clipboard_bulk_negotiate` with a request `id` and `version: 1`.
The reply is `clipboard_bulk_capabilities`, with the same `id`, `version: 1`
and these unsigned integer fields:

| Field | Value |
|---|---:|
| `max_file_bytes` | 2,000,000,000 |
| `max_roots` | 64 |
| `max_nodes` | 4,096 |
| `max_manifest_bytes` | 4,194,304 |
| `max_component_bytes` | 255 |
| `max_path_bytes` | 4,096 |
| `max_chunk_bytes` | 262,144 |
| `max_png_bytes` | 67,108,864 |
| `max_png_dimension` | 16,384 |
| `max_png_pixels` | 67,108,864 |
| `staging_quota_bytes` | 8,000,000,000 |
| `scratch_bytes` | 134,217,728 |

Only the old host's nonfatal `unknown_type` response permits legacy
fallback. Malformed or incompatible capabilities are an explicit failure,
not permission to downgrade. Until negotiation succeeds, §§5.11.1–3,
including the combined 10 MiB legacy budget, are unchanged.

For negotiated `get_clipboard`, `formats` also accepts `"files"` and
defaults to all four formats.
The `clipboard` reply contains `sequence`, `snapshot_id`, small `text` and
`html` when available, `excluded`, `omitted`, and a preliminary `manifest`.
PNG is a binary node, not `image.data`. An excluded snapshot exposes no file
selection and must not be enumerated or fetched. An omitted format must not
silently become a partial clipboard replacement.

The manifest has unsigned `selected_roots`, unsigned `total_file_bytes`,
and ordered `nodes`. A preliminary manifest also contains `roots`, an array
of `{path, identity}`: one top-level selected file or folder per root.
`identity` is an opaque 32-byte value encoded as canonical unpadded
base64url. `snapshot_id` is an opaque 16-byte value in the same encoding,
bound to the source clipboard generation and exact selection.

| Node field | Contract |
|---|---|
| `type` | `directory`, `file`, or `png` |
| `path` | UTF-8 relative path using `/`, including the selected root component |
| `length` | Unsigned byte length; required for file/PNG, forbidden for directory |
| `sha256` | Canonical unpadded base64url of 32 digest bytes; final file/PNG nodes only |
| `width`, `height` | Positive unsigned PNG dimensions; forbidden for other node types |

Preliminary nodes contain **no hashes**, token, or payload. Final manifests
add hashes without changing paths, types, lengths, dimensions, root count
or total regular-file bytes. Every ancestor must be a declared directory.
There is at most one PNG node, separate from the selected-file root count
and regular-file byte total. Its declared length is positive. Empty regular
files have the SHA-256 of empty input.

Reject absolute, traversal, empty/dot-component, alternate-stream,
platform-invalid, control-character, overlong, duplicate, case-colliding,
or Unicode-normalization-colliding paths. Reject symlinks, reparse points,
special files and unreadable entries. Ordinary hidden files and nested and
empty folders are included. No absolute source paths are sent.

#### 5.11.5 Preparing and offering a transfer

For **host to client**, the client confirms the preliminary selection when
required, then sends `clipboard_bulk_request` with a short request `id`
and `snapshot_id`. The immediate reply is `clipboard_bulk_progress` with
that `id`, a new `transfer_id`, `source_snapshot_id`, `phase: "preparing"`,
and completed/total bytes and nodes. This resolves the existing 10-second
request; it does not wait for arbitrary spool-copy time.

Later, an unsolicited `clipboard_bulk_offer` contains:

- `direction: "host_to_client"`, `transfer_id`, `source_snapshot_id`,
  `source_sequence`, `roots`, the final hashed `manifest`, `url`,
  and `expires_in_ms: 10000`.

The final selection and identities must equal the confirmed preliminary
selection. If preparation changes the selection, the host discards its
spool and sends `clipboard_bulk_reconfirm` with the old `transfer_id` and a
fresh preliminary snapshot (`snapshot_id`, `sequence`, `manifest`, small
formats and omission/exclusion state), **without a token**. The client must
make a fresh policy/confirmation decision and request the new snapshot.

For **client to host**, the client enumerates locally, obtains confirmation
when required, and prepares an immutable hashed spool. It sends
`clipboard_bulk_begin` with a short request `id`, `source_snapshot_id`,
final `manifest`, optional small `text`/`html`, and optional `sensitive`
(boolean, default false). On Windows, the client sets `sensitive: true` when
`CanIncludeInClipboardHistory` or `CanUploadToCloudClipboard` is present with
a zero value; the exclusion marker still prevents reading or uploading the
clipboard. A changed source invalidates the spool and any previous
confirmation. The reply is `clipboard_bulk_offer` with the same
`id`, `direction: "client_to_host"`, `transfer_id`, `source_snapshot_id`,
`destination_sequence`, the exact final `manifest`, `url`, and
`expires_in_ms: 10000`.

In **both directions the native client opens** the offered
`wss://` URL at `/bulk/{transfer_id}?token=…`. It must have exactly the
authenticated control authority, no user information/fragment/extra query,
and use the same certificate pin. IDs are cryptographically random 128-bit
values; tokens are random 256-bit values; both use canonical unpadded
base64url. Tokens are session/authorization-generation, direction, snapshot
and manifest bound, single-use, and expire after 10 seconds. Wrong, expired,
used, stale-session or superseded-session claims are rejected. Never log
tokens, clipboard payloads, or source paths/names.

#### 5.11.6 Binary bulk frames

Each binary WebSocket message contains one 40-byte header followed by one
chunk. All multi-byte integers are unsigned big-endian.

| Offset | Bytes | Field |
|---:|---:|---|
| 0 | 4 | ASCII `BMB1` |
| 4 | 1 | Version `1` |
| 5 | 1 | Kind: `1` file, `2` PNG, `3` END |
| 6 | 2 | Reserved, zero |
| 8 | 16 | Raw transfer ID |
| 24 | 4 | Manifest node index |
| 28 | 8 | Offset within this node |
| 36 | 4 | Payload length |

Data payloads are 1–262,144 bytes; length must equal the message length
minus 40. Process nonempty content nodes in manifest order, with exactly
contiguous offsets starting at zero. Directory and zero-byte file nodes
send no data frames. Validate every declared length and SHA-256.

The sender's final message is END: kind `3`, node index `0xffffffff`,
offset equal to **all file plus PNG lengths**, zero payload, exactly 40
bytes. Even an all-empty transfer sends END. Serial receiver staging must
drain each preceding write/digest update before accepting END. Reject text,
wrong IDs/kinds/indices, reserved bytes, gaps, overlaps, duplicates, overruns,
early/missing/duplicate END, and any message after END. A socket close
without valid END is interruption, never success.

#### 5.11.7 Publication and terminal events

For client-to-host, the sender rechecks the source and sends
`clipboard_bulk_commit` with short request `id`, `transfer_id`, and
`source_snapshot_id`. The reply `clipboard_bulk_committed` only accepts the
commit barrier; **it is not completion**. The receiver accepts valid END
and a matching control commit in either arrival order and publishes only
after both. Identical duplicate commits are idempotent; mismatches fail.
Host-to-client needs no control commit.

The receiver promotes the complete verified staging selection, rechecks
destination clipboard revision, exclusion/cancellation and focus guards,
then prepares and publishes all supported native formats together.
Windows uses `CF_HDROP`; macOS uses native file-URL pasteboard objects.
Only after native publication succeeds does the receiver send
`clipboard_bulk_complete` with `transfer_id` and its new `sequence`.
The sender must wait for this event, not the last socket write, END,
socket closure, or a commit reply. Across sockets, bulk closure after END
may precede the authoritative control outcome.

`clipboard_bulk_progress` events have `transfer_id`, `phase`,
`completed_bytes`, `total_bytes`, `completed_nodes`, `total_nodes`.
Preparation uses `preparing`, host sending uses `sending`, and receiver
reports use `receiving` (including the drained END boundary). Native UI can
show confirmation and publishing separately. Reports are monotonic,
bounded by the declared totals, no more than four per second and only on
changed values; replayed progress does not refresh the timeout.

The client can send `clipboard_bulk_cancel` with `transfer_id`. Receiver
failure/cancellation outcomes are `clipboard_bulk_failed` or
`clipboard_bulk_cancelled`, with `transfer_id` and a diagnostic `code`;
failure can include `message`. Examples of codes include `source_changed`,
`stale_clipboard`, `digest_mismatch`, `quota_exceeded`, `storage_failed`,
`disk_full`, `permission_denied`,
`clipboard_unavailable`, `cancelled` and `timeout`. Pre-offer failures use
the normal request `error` envelope. Session stop, supersession, expiry,
stale revision, filesystem/clipboard failure and cancellation close the
socket and clean only unpublished work. Never release a pending paste on
failure, decline, cancellation or stale target/source state.

Native APIs do not offer an atomic transaction over arbitrary delayed
third-party formats. BeamIt prepares supported formats before clearing and
attempts supported-format rollback on a later write failure. It reports
that limitation and never reports success or knowingly publishes a partial
file list. If OS references may survive rollback failure, retain their
staging files conservatively. On macOS, uncertain references are protected
for the rest of the process; the lifecycle policy below may invalidate them
at shutdown or later startup.

#### 5.11.8 Policy, storage and resource bounds

Clients own confirmation in both directions. Default automatic policy is
**regular-file bytes < 500,000,000 AND selected roots <= 5**. A folder is
one selected root; all descendant regular-file bytes count. Reaching the
byte threshold, or exceeding the root threshold, requires Transfer/Cancel
confirmation **before payload**. Hard limits in §5.11.4 still apply after
confirmation. PNG-only content follows its separate image limit. Existing
platform preferences configure the two validated thresholds; no new
settings UI or CLI is defined.

Use private immutable sender spools and no-follow receiver staging, with
source identity/metadata checks before/after copying and before END/commit.
Do disk enumeration, hashing and file I/O off clipboard, UI, control,
capture and encode paths. Limit each session to one transfer/socket, one
outstanding WSS write, at most 1 MiB queued payload, 256 KiB chunks and an
8 MiB/s token bucket with 1 MiB burst. Cancel after 30 seconds without
progress or 30 minutes total. Short control requests retain their 10-second
deadline.

The shared application staging root has an 8,000,000,000-byte quota plus
per-operation 128 MiB scratch reservation **within** that quota. A
cross-process lock/ledger accounts actual bytes plus unmaterialized
reservations without double counting. Preserve live owners; recover only
abandoned outgoing/partial work. Delete outgoing spools and failed partials
on terminal outcomes. Windows host/client published receiver paths are retained
indefinitely; manual cleanup requires clearing the clipboard and closing consumers.
macOS received `client/committed` paths use the approved replacement-and-restart
exception: an app-level coordinator observes only pasteboard change count,
independent of connection/enablement, protects publication/rollback counts,
and attempts exact no-follow cleanup after replacement, at startup (including
legacy retained entries) and during a two-second bounded best-effort shutdown.
Committed kernel leases and quota-locked cleanup claims protect live owners
and promoted-but-unpublished work. Recursive deletion runs outside the shared
lock; remaining bytes stay charged after failure. Legacy unleased entries
require positive no-other-instance and ownership checks; uncertainty retains
them. A concurrently starting pre-revision binary cannot be excluded atomically.
Crash/timeout can defer cleanup to a later launch. Failures surface non-secret
diagnostics and do not retroactively invalidate transfer acknowledgements.
This policy may interrupt consumers or leave stale pasteboard URLs; it is
neither paste-completion detection nor secure erasure. It never deletes source
files or independent pasted destination copies. No wire message or protocol
version changes for this macOS-only local lifetime policy.
No resume, move/cut, file promises, metadata/ACL replication, general file
browser, or cloud transport is defined.

### 5.12 Windows (host → client)

Session-level (no `stream_id`): the host always reports every top-level window
on its desktop, so a client can decide which ones to present, for example by
starting a `window` stream (§5.3) for each new Teams window. These are
unsolicited events with no `id` and no reply.

```json
{ "type": "window_opened",  "window": { …window object… } }
{ "type": "window_changed", "window": { …window object… } }
{ "type": "window_closed",  "window": { …window object… } }
```

Window object:

```json
{
  "hwnd": "0x2A0C14",
  "pid": 4242,
  "image_name": "ms-teams.exe",
  "title": "Meeting with Alex | Microsoft Teams",
  "role": "main",
  "owner": "0x4EA0C14",
  "rect": { "x": 807, "y": 150, "width": 1280, "height": 720 },
  "state": "normal"
}
```

| Field        | Meaning |
|--------------|---------|
| `hwnd`       | Opaque window handle string; usable as `start_stream` `source.hwnd` |
| `pid`        | Owning process |
| `image_name` | Executable file name of the process; empty if it cannot be queried (e.g. some elevated or protected processes) |
| `title`      | Window text (UTF-8); may be empty |
| `role`       | `"main"`: has a taskbar button (unowned and activatable, or `WS_EX_APPWINDOW`), e.g. a main window, pop-out chat or meeting window. `"owned"`: owned activatable window such as a dialog. `"popup"`: menu, tooltip, flyout or other non-activatable / frameless transient window. `"tool"`: captioned tool window (palette). Advisory only |
| `owner`      | Owner window handle; omitted for unowned windows |
| `rect`       | Visible frame bounds (DWM extended frame bounds, without invisible resize borders and shadows) in **virtual-screen physical pixels**; the primary monitor's top-left is `0,0`, coordinates may be negative. For minimized windows: the last rectangle seen while not minimized (or the restore position) |
| `state`      | `"normal"`, `"minimized"` or `"maximized"` |

Rules:

* A window is reported while it is top-level, visible, not cloaked by DWM
  (e.g. on another virtual desktop) and has a non-empty rectangle. Hiding or
  cloaking reports `window_closed`; showing it again reports `window_opened`
  with the same `hwnd`. The host's own windows are not reported.
* Right after `authenticated`, the host sends `window_opened` for every
  current window, then live changes.
* `window_changed` carries the complete new object and is sent when any
  field differs. `window_closed` carries the last known object.
* Each batch is ordered: `window_closed`, then `window_opened`, then
  `window_changed`. A handle reused by another process is reported as closed,
  then opened.
* Changes are coalesced: a snapshot is taken about 2 ms after the first
  notification and at most once per 16 ms (about 60 Hz during a drag), plus
  every 250 ms to catch changes Windows does not announce. Intermediate states
  can be skipped.
* Closing a streamed window reports `window_closed` and stops the stream
  (`source_closed`); the order between the two is not guaranteed.

`rect` is for placement, not the video size; use the stream's `video`
dimensions (§5.5) for the picture. Absolute mouse coordinates (§5.9) remain
relative to each stream's video.

Limitations (informative): the host uses out-of-context `SetWinEventHook`
notifications plus `EnumWindows` snapshots and must run in the interactive
user session. Z-order and focus are not reported; icons are fetched on
request (§5.13). Opening a stream for a short-lived `popup` costs capture and
encoder startup time.

### 5.13 `get_window_icon` / `window_icon`

Fetches a window's icon as a PNG, e.g. for a Dock tile or window switcher.

```json
{ "type": "get_window_icon", "id": 12, "hwnd": "0x2A0C14", "size": 256 }
```

| Field  | Meaning |
|--------|---------|
| `hwnd` | Required top-level window handle string (as in §5.12) |
| `size` | Optional maximum width and height in pixels, integer 16–256; default 256 |

Reply:

```json
{
  "type": "window_icon",
  "id": 12,
  "hwnd": "0x2A0C14",
  "source": "executable",
  "mime_type": "image/png",
  "width": 256,
  "height": 256,
  "data": "standard base64 PNG"
}
```

* `data` is a 32-bit PNG with straight (non-premultiplied) alpha, at most
  `size` × `size` (never larger than 256 × 256). `width`/`height` match the
  PNG and may be smaller than `size` when only a smaller icon exists; icons
  are scaled down, never up. Clients scale for display themselves.
* `source` is `"window"` when the window's own icon (`WM_GETICON`, then the
  class icon) is at least `size` pixels wide, otherwise `"executable"` (the
  first icon of the process image, extracted at `size`), falling back to a
  smaller window icon when the executable has none. Per-window icons smaller
  than `size` are therefore replaced by the sharper application icon.
* Errors: `invalid_request` (bad `hwnd` or `size`), `not_found` (not an
  existing top-level window, or it closed meanwhile), `icon_unavailable`.
* The icon is read on a worker thread; replies to other requests may arrive
  first. A hung window delays its reply by at most about 200 ms per query.
  Icon changes are not announced; request again when needed.

Limitations (informative): windows hosted by another process (e.g. some
packaged apps shown by `ApplicationFrameHost.exe`) may report the host
process's icon. Taskbar overlay badges are not included.

### 5.14 `set_stream_rate` / `stream_rate`

Changes the target bitrate, peak bitrate and/or frame rate of a running
stream, e.g. for congestion control or a client that wants fewer pictures.

```json
{ "type": "set_stream_rate", "id": 14, "stream_id": "…", "bitrate_kbps": 12000, "max_bitrate_kbps": 0,
  "frame_rate": 30 }
```

| Field          | Meaning |
|----------------|---------|
| `stream_id`    | Required; unknown streams give `not_found` |
| `bitrate_kbps` | Optional new average VBR target, integer 1–1000000 |
| `max_bitrate_kbps` | Optional new peak, integer 0–4000000; 0 = twice the target (§5.3). When omitted, the previous setting is kept: an explicit peak stays fixed, an automatic one follows a new `bitrate_kbps` |
| `frame_rate`   | Optional new frame rate, integer 1–240 |

At least one of `bitrate_kbps`/`max_bitrate_kbps`/`frame_rate` is required
(`invalid_request`).
The codec, size and sampling never change. The request may be sent any time
after `stream_offer`; it takes effect once the stream socket is open.

Reply, after the change took effect:

```json
{ "type": "stream_rate", "id": 14, "stream_id": "…", "applied": "reconfigured",
  "generation": 2, "frame_rate": 30, "bitrate_kbps": 12000, "max_bitrate_kbps": 24000 }
```

`applied` tells how:

| `applied`        | Meaning |
|------------------|---------|
| `"unchanged"`    | The requested values were already in effect |
| `"in_place"`     | Only the bitrate and/or peak changed and the encoder applied it within the current sequence: same `generation`, no key frame, no `stream_config`; the following pictures use the new rate |
| `"reconfigured"` | The encoder restarted: `stream_config` with the next `generation` was sent first, and that generation starts with a key frame (§5.6) |

* A frame-rate change is always `"reconfigured"`, because the frame rate is
  part of the SPS timing information.
* A bitrate/peak-only change is `"in_place"` when the encoder supports it (NVENC
  reconfiguration, D3D12 rate-control reconfiguration), otherwise
  `"reconfigured"`.
* Requests that arrive before the previous one was applied are merged: later
  values win, and every merged request receives the same reply describing
  the final values.
* `frame_rate`/`bitrate_kbps`/`max_bitrate_kbps`/`generation` are the values now in effect and
  match the stream's current video parameters (§5.5).
* If the stream ends first, no `stream_rate` is sent; `stream_stopped`
  (§5.8) ends the stream as usual. Encoder failures while applying the
  change also end the stream with `stream_stopped`.

### 5.15 `stream_stats` (host → client)

Sent every 10 seconds after authentication, whether or not streams exist,
so the client can estimate end-to-end latency and decide whether to lower
the frame rate (`set_stream_rate`, §5.14) or the bitrate. Counters and
averages cover the time since the previous report; a stream's first report
covers the time since its `start_stream`.

```json
{
  "type": "stream_stats",
  "host_time_us": 123456789,
  "interval_ms": 10000.4,
  "streams": [
    {
      "stream_id": "…",
      "connected": true,
      "generation": 1, "width": 1920, "height": 1080,
      "frame_rate": 60, "bitrate_kbps": 20000, "max_bitrate_kbps": 40000,
      "interval_ms": 10000.4,
      "frames_captured": 567, "frames_encoded": 599, "key_frames": 10, "frames_sent": 599,
      "frames_dropped_encoder": 15, "frames_dropped_network": 0, "network_recoveries": 0,
      "queued_frames": 0,
      "encoded_kbps": 12148, "sent_kbps": 12163,
      "encoder_load": 0.79,
      "capture_ms": { "avg": 0.57, "max": 9.86 },
      "encode_ms": { "avg": 12.71, "max": 25.01 },
      "send_ms": { "avg": 0.85, "max": 11.46 },
      "write_ms": { "avg": 0.75, "max": 11.36 },
      "host_latency_ms": { "avg": 14.1, "max": 30.9 }
    }
  ]
}
```

| Field | Meaning |
|-------|---------|
| `host_time_us` | Host monotonic clock when the report was produced (same clock as `pong` and `capture_time_us`) |
| `interval_ms` (top level) | Time since the previous report (or authentication) |
| `streams` | Every stream that has been offered (`stream_offer` sent); `[]` if none |
| `connected` | The stream socket is open; network counters stay 0 until then |
| `generation` … `max_bitrate_kbps` | Current video parameters (§5.5): the targets in effect |
| `interval_ms` (per stream) | Period covered by this stream's counters |
| `frames_captured` | Encoded pictures with new source content |
| `frames_encoded` | All encoded pictures, including re-encodes of an unchanged source (an idle source still produces `frame_rate` pictures) |
| `key_frames` | IDR pictures (periodic, requested, after reconfiguration or network recovery) |
| `frames_sent` | Pictures completely written to the stream socket |
| `frames_dropped_encoder` | Frame-rate ticks skipped because capture + encoding of the previous picture took longer than one frame interval |
| `frames_dropped_network` | Encoded pictures discarded because the socket/client did not keep up (§7.1) |
| `network_recoveries` | Send-queue overflows; each skipped to the next key frame |
| `queued_frames` | Pictures waiting in the send queue right now (at most 2) |
| `encoded_kbps` | Actual encoder output rate (compare with the `bitrate_kbps` target) |
| `sent_kbps` | Actual rate written to the socket, including frame headers |
| `encoder_load` | Fraction of the interval the pipeline spent capturing, encoding and reconfiguring; values near 1 mean the frame rate cannot be sustained |
| `capture_ms` | Source presentation → encoder submission, for pictures with new content (`null` if none) |
| `encode_ms` | Encoder submission → encoded picture available |
| `send_ms` | Encoded picture available → completely written to the socket (includes send-queue wait) |
| `write_ms` | Duration of the socket write alone; grows with TCP back-pressure |
| `host_latency_ms` | `capture_time_us` → completely written to the socket: the host's share of the latency |

Duration objects hold `avg` and `max` in milliseconds and are `null` when
there were no samples. Pipeline and socket counters are sampled a few
microseconds apart, so `frames_sent` may differ from `frames_encoded` by one.

*Informative — estimating latency and choosing an action:*

* **Clock offset.** Send `ping` and note the local send/receive times
  `t0`/`t1`; `offset ≈ host_time_us − (t0 + t1) / 2` (repeat and keep the
  sample with the smallest `t1 − t0`). `host_time_us` of `stream_stats`
  can be used to detect drift between pings, but it is one-way and includes
  transfer time.
* **End-to-end latency** of a picture = local display time − (
  `capture_time_us` − offset). `host_latency_ms` is the host's share;
  subtract it to obtain network + client receive/decode/present time.
* **Lower the frame rate** when `frames_dropped_encoder` > 0,
  `encoder_load` approaches 1, or `encode_ms.avg` approaches
  `1000 / frame_rate` — the encoder cannot keep up and a lower bitrate will
  not help much.
* **Lower the bitrate** when `frames_dropped_network` or
  `network_recoveries` > 0, `queued_frames` stays > 0, `write_ms`/`send_ms`
  grow, or the client-side latency (excluding `host_latency_ms`) grows —
  the network is the bottleneck.
* **Raise** cautiously when all of these are low for several reports.

### 5.16 Two-way audio

Audio is independent of video: at most one full-duplex audio socket exists
per authenticated signaling session. That socket multiplexes multiple
host-to-client capture tracks and exactly one client-to-host microphone
route. Capture tracks have independent codecs, queues, counters and
lifetimes; they do not create virtual microphones. The host automatically
captures Windows playback for each selected outgoing track using event-driven
WASAPI process loopback. Incoming microphone PCM is sent to the host's
configured microphone output: the installed BeamIt Microphone capture-only
recording endpoint, or a virtual audio cable such as VB-Audio Virtual Cable
(the host plays into its "CABLE Input" playback side and applications such as
Teams select its "CABLE Output" recording side as their microphone). This
route never uses a physical microphone. The output is optional: without one
(or when the BeamIt driver's exclusive producer lease is busy) audio still
starts, host-to-client
capture tracks play normally and incoming microphone packets are decoded and
discarded. No synthetic source runs in the production host.

#### 5.16.1 Start and stop

Client -> host, on `/control`:

```json
{ "type": "start_audio", "id": 20 }
```

Host -> client, on `/control`:

```json
{
  "type": "audio_offer",
  "id": 20,
  "audio_id": "fP8Yq4mA2sL9",
  "url": "wss://host:17389/audio/fP8Yq4mA2sL9?token=...",
  "token_expires_in_ms": 10000,
  "audio_version": 2,
  "hostToClient": {
    "tracks": []
  },
  "clientToHost": {
    "track_id": 1,
    "source": { "kind": "microphone" },
    "available": true,
    "codec": "opus",
    "opusAudioConfiguration": {
      "sampleRate": 48000,
      "channels": 2,
      "frameSize": 480,
      "packetDuration": "PT0.01S",
      "useFec": false,
      "application": "VOIP"
    }
  }
}
```

Clients **must parse and use the advertised JSON parameters** for each
track, not assume or hard-code the track ID, sample rate, channel count, frame
size, packet duration, FEC setting or Opus application mode. Unsupported
configurations must be rejected locally rather than played with incorrect
timing. The values above are defaults, not fixed protocol requirements.
`frameSize` is samples **per channel**; `frameSize * channels` is the number
of interleaved PCM values. `packetDuration` is an ISO 8601 duration and equals
`frameSize / sampleRate` seconds. All tracks currently use identical
host-selected defaults; clients must nevertheless configure separate
decoders from each track's metadata. `start_audio` does not negotiate
overrides. Clients must check `audio_version` before using the audio socket.

The offer starts with no outgoing capture tracks; it establishes only the
single incoming microphone route. This route lasts for the audio connection,
independent of which video streams or outgoing audio tracks are stopped. The
host decodes microphone PCM and forwards 48 kHz stereo, 10 ms packets to the
configured microphone output (host option `--microphone-output`: by default
the BeamIt Microphone device, else VB-Audio Virtual Cable; or an explicitly
named playback endpoint). It converts float samples to clipped signed PCM16,
preserving sequence, sample timestamp and discontinuity metadata. Its
three-packet user-mode queue drops stale packets and marks the next retained
packet discontinuous. If no output is available, busy or inaccessible when
audio starts, the offer still succeeds with `clientToHost.available: false`
and an explanatory `clientToHost.message`; the client may still send on the
microphone track, but the host discards that PCM. It never falls back to a
physical microphone or a speaker. With the BeamIt driver, a recording
application must have an active stream on the virtual device; if the output
later stops accepting
PCM, the host logs the failure and discards further microphone packets while
capture tracks, video and control continue. Clients should treat a missing
`available` field as `true`. Selecting the output is host configuration; it
does not change the wire protocol.

The URL token is 32 random bytes, base64url, single-use, and valid for ten
seconds while the issuing authenticated session remains open. Invalid,
expired, stopped or reused tokens return HTTP `403` before upgrade. A
foreign browser Origin is also rejected. The upgrade must complete before
token expiry. A second `start_audio` returns `limit_reached`, including
while an offer is pending. Audio does not consume one of the eight video
stream slots. No packets are sent before the socket opens.

Client -> host, on `/control`:

```json
{ "type": "stop_audio", "id": 21, "audio_id": "fP8Yq4mA2sL9" }
```

Host -> client, on `/control`:

```json
{ "type": "audio_stopped", "id": 21, "audio_id": "fP8Yq4mA2sL9", "reason": "requested" }
```

Missing/invalid `audio_id` produces `invalid_request`; an unknown ID
produces `not_found`. `audio_stopped` is also sent unsolicited when audio
ends, with reason `token_expired`, `disconnected`, `invalid_packet`,
or `codec_failed`. An explanatory `message` may be included.
The audio socket closes; video/control remain usable. Ending, revoking or
superseding the signaling session also stops audio (`session_ended`);
delivery of that notification during signaling teardown is not guaranteed.
`start_audio` returns `audio_failed` only when the host audio endpoint is not
configured; an unavailable microphone output is reported through
`clientToHost.available` instead.

#### Capture track selection

After opening the audio socket, explicitly select a capture source on
`/control` (not on the audio socket):

```json
{
  "type": "start_audio_track",
  "id": 22,
  "audio_id": "fP8Yq4mA2sL9",
  "source": { "kind": "application", "pid": 4242 }
}
```

Host reply after WASAPI activation and capture start succeed:

```json
{
  "type": "audio_track_started",
  "id": 22,
  "audio_id": "fP8Yq4mA2sL9",
  "track": {
    "track_id": 2,
    "source": { "kind": "application", "pid": 4242, "include_process_tree": true },
    "codec": "opus",
    "opusAudioConfiguration": {
      "sampleRate": 48000,
      "channels": 2,
      "frameSize": 480,
      "packetDuration": "PT0.01S",
      "useFec": false,
      "application": "VOIP"
    }
  }
}
```

An application source describes include-process-tree loopback. Desktop
selection instead uses `"source": { "kind": "desktop" }`; its reply contains
`"source": { "kind": "desktop", "exclude_host_process_tree": true }`. This
describes cross-output-device process-loopback capture excluding BeamIt's
own process tree, not a selected output-device mix. Application PIDs must be
positive 32-bit integers identifying a live process that the host can open
for limited query/synchronization access. BeamIt's own PID is rejected.
Windows performs conversion/resampling to the advertised float PCM format;
the host assembles capture chunks into the configured Opus packet duration.
Silent capture buffers produce silence; capture discontinuities discard any
partial packet and mark the next packet discontinuous. A full capture queue
drops the new packet and marks the next accepted packet discontinuous.

Capture activation runs off the signaling thread with a ten-second timeout.
If startup fails, the reply is `audio_track_stopped` with the original request
`id`, the allocated `track_id`, `reason: "capture_failed"` and an explanatory
`message`, instead of `audio_track_started`. Runtime capture errors send the
same notification without a request `id`. Only that track stops; other
capture tracks, the incoming microphone route and video remain active.
The host does not silently fall back to desktop capture on application failure.

At most eight outgoing capture tracks are allowed. Desktop capture is
exclusive: stop all application tracks before starting desktop, and stop
desktop before selecting applications. Combining desktop and application
tracks, starting a duplicate application PID or selecting desktop twice
returns `invalid_request` rather than double-playing the same audio.
Different application PIDs can still have overlapping process trees; the
client must avoid selecting an application and its child as separate
tracks. There is no implicit capture switching or association with video
`stream_id`; stopping a video stream changes neither audio tracks nor the
microphone.

Track IDs are positive 32-bit integers scoped to the audio connection.
The microphone ID is reported in `clientToHost`; capture IDs are allocated
by the host and are not reused during that connection. A capture track's
configuration is sent in `audio_track_started`. Because control and audio
use separate sockets, packets can arrive before that reply; clients must
discard packets for unknown/stopped tracks, never guess their configuration.
Each outgoing track requires its own Opus decoder.

Stop one outgoing track without closing the socket or microphone:

```json
{ "type": "stop_audio_track", "id": 23, "audio_id": "fP8Yq4mA2sL9", "track_id": 2 }
```

```json
{ "type": "audio_track_stopped", "id": 23, "audio_id": "fP8Yq4mA2sL9", "track_id": 2, "reason": "requested" }
```

Pending packets for that track are cleared. A socket write already in
progress may still complete; clients discard it after the track stops.
Unknown capture IDs return `not_found`; stopping the microphone via
`stop_audio_track` returns `invalid_request` (use `stop_audio` to end its
route). Starting tracks before the audio upgrade completes returns
`not_ready`. Track-limit exhaustion returns `limit_reached`.
`stop_audio`, disconnection, session supersession and password revocation
tear down all outgoing tracks and the microphone together.
Tracks count toward limits while capture activation is pending. A pending
track can be canceled using `stop_audio_track`; both the original start
request and the stop request receive `audio_track_stopped` replies with
`reason: "requested"` and their respective request IDs. Whole-audio teardown
instead sends `audio_stopped`, which also cancels any pending track starts;
clients must not wait for separate start replies after that notification.

```text
client                                     host
  |--- start_audio -------------------------->| /control (authenticated)
  |<-------------------------- audio_offer ---|
  |=== WSS /audio/{audio_id}?token=... =======>|
  |--- start_audio_track (application A) ----->| /control
  |<------------------- audio_track_started --| track 2 + config
  |--- start_audio_track (application B) ----->| /control
  |<------------------- audio_track_started --| track 3 + config
  |<====== Opus track 2 / Opus track 3 ========| WASAPI per process tree -> encode
  |========== Opus microphone track 1 =======>| decode -> one host microphone route
  |--- stop_audio_track (2) ----------------->| /control
  |<------------------- audio_track_stopped --| track 3 + microphone continue
  |--- stop_audio --------------------------->| /control
  |<------------------------ audio_stopped ---|
  |<============= socket closes =============|
```

#### 5.16.2 Binary audio packet

Each binary WebSocket message contains one raw Opus packet (no Ogg/RTP or
base64), preceded by this 32-byte header. Integers are **big-endian**.
The audio envelope version is `2`, independent of the video envelope.
Version 1 audio packets are rejected; offset 12 is no longer reserved.

| Offset | Size | Field | Description |
|--------|------|-------|-------------|
| 0 | 1 | `version` | `2` |
| 1 | 1 | `message_type` | `2` = Opus audio |
| 2 | 2 | `header_length` | `32` for this version |
| 4 | 4 | `flags` | bit 1 discontinuity; other bits ignored |
| 8 | 4 | `frame_size` | Samples per channel; must equal the track's offered `frameSize` |
| 12 | 4 | `track_id` | Nonzero track ID from signaling metadata |
| 16 | 8 | `sequence` | Produced packet counter starting at zero, independent per track |
| 24 | 8 | `sample_timestamp` | `sequence * frameSize`, in `sampleRate` ticks; not host clock microseconds |
| 32 | 1..1275 | payload | One Opus packet, declaring exactly the offered packet duration |

Counters start at zero for each newly created track. Sequence numbers must
increase strictly; duplicates/reversals are invalid. Mark the first packet
and the first packet after a gap with discontinuity (bit 1). A receiver
may see a first sequence greater than zero if initial packets were dropped;
it must still be marked discontinuous. On discontinuity, reset decoder
history. Mono-coded Opus packets may decode to negotiated stereo PCM;
`channels` specifies the PCM interface, not a requirement to force stereo
coding during silence/mono content.

The host accepts binary messages only, up to 1,307 bytes including header.
Invalid headers, mismatched Opus duration and malformed payloads
end audio explicitly rather than guessing a format.
No application JSON is sent on this socket.
The client may send only on its offered microphone track. Packets addressed
to host capture tracks or unknown IDs terminate audio with `invalid_packet`.

#### 5.16.3 Latency and scope

The default 10 ms packet duration and 48 kHz sample rate are named constants;
PCM counts, timestamps and JSON duration/frame size are derived from them.
Opus uses VOIP mode, FEC disabled, DTX disabled and complexity 5. These are
codec/transport settings, not a claim of 10 ms end-to-end latency.

Codec work runs on dedicated MMCSS audio workers (one per track), not the
WSS thread. Socket writes use round-robin scheduling between nonempty
outgoing track queues. Each track's PCM/encoded queue and socket output
queue is limited to three packets (30 ms at defaults);
these are per-queue bounds, not a total latency guarantee or a prebuffering
target. A full PCM submit queue returns `QueueFull`. Full encoded output,
socket output, decoded PCM and incoming decode queues discard their oldest
waiting packet and mark the next retained packet discontinuous. Incoming
decode drops reset decoder history on that next retained packet instead of
ending audio; codec failures still end audio with `codec_failed`. Drops are
logged, except when decoded PCM was already delivered to the microphone
callback and only its optional polling copy is discarded. An in-progress
socket write retains its packet until completion. These are host-local
recovery rules; the signaling and audio envelope versions are unchanged.
No jitter buffer, concealment scheduler,
clock-drift correction, device conversion or A/V synchronization is implemented
yet; those belong to the device/playback step. WSS retains TCP head-of-line
blocking even though audio is isolated from video on a separate connection.

This is an additive protocol-1 extension: existing control/video messages and
binary video framing are unchanged. Older hosts answer `unknown_type` to
`start_audio`; older clients need not request audio. The experimental
single-track audio envelope version 1 and its offer shape are superseded
by audio version 2; clients must not interpret version 2 packets as version 1.

## 6. Stream sockets

* URL: `wss://{host}/streams/{stream_id}?token={token}`; `token` is 32
  random bytes, base64url. It is valid once, for 10 s, only while the
  issuing signaling session is authenticated and open. Invalid, reused or
  expired tokens get HTTP `403` (no WebSocket upgrade).
* Only one socket per stream. The host sends binary messages only; any data
  message from the client closes the stream socket with `1003`.
* Encoding starts when the socket opens, and the first frame is a key frame.

## 7. Binary video frame format

Each binary WebSocket message holds exactly one encoded picture. All header
integers are **big-endian** (network order, `DataView` default).

| Offset | Size | Field             | Description                                            |
|--------|------|-------------------|--------------------------------------------------------|
| 0      | 1    | `version`         | `1`                                                    |
| 1      | 1    | `message_type`    | `1` = video access unit; ignore unknown types          |
| 2      | 2    | `header_length`   | Bytes before the payload (currently `32`)              |
| 4      | 4    | `flags`           | bit 0 key frame; bit 1 discontinuity; others reserved  |
| 8      | 4    | `generation`      | Video parameter generation (§5.5)                      |
| 12     | 4    | `reserved`        | `0`                                                    |
| 16     | 8    | `sequence`        | Per-stream counter of produced pictures, starting at 0 |
| 24     | 8    | `capture_time_us` | Host monotonic capture time (same clock as `pong`), see below |
| 32     | …    | payload           | One Annex B access unit (H.264/H.265) or AV1 temporal unit |

* Clients must locate the payload with `header_length`, not a constant, and
  must ignore unknown flag bits.
* H.264/H.265 payload (`format` `"annexb"`): start-code delimited NAL units
  including an access unit delimiter. Key frames repeat SPS/PPS (and VPS for
  H.265).
* AV1 payload (`format` `"obu"`): exactly one temporal unit as a
  low-overhead OBU stream (AV1 spec §5.2). Every OBU has
  `obu_has_size_field = 1`; the unit begins with a temporal delimiter OBU and
  contains one shown frame. Key frames (random access points, flag bit 0)
  repeat the sequence header OBU before the frame. There is no
  `reduced_still_picture_header`, scalability layer or tile-list OBU.
  Clients that need ISO-BMFF style samples (e.g. VideoToolbox) drop the
  temporal delimiters and build the `av1C` record from `codec_string`
  (`av01.P.LLT.DD…`), `chroma_format` and the sequence header.
* `capture_time_us` is suitable as the WebCodecs `EncodedVideoChunk`
  `timestamp`; key frames map to `type: "key"`.
* `capture_time_us` is the operating system's presentation time of the
  captured content (DXGI `LastPresentTime`, WGC `SystemRelativeTime`; the
  acquisition time when the OS supplies none, e.g. pointer-only updates).
  When the source has not changed, the host re-encodes the last image and
  stamps it with the time it was submitted to the encoder, since it still
  shows the source as of that moment. Values are therefore non-decreasing
  within a stream (except across a generation change).
* **Discontinuity** (bit 1) is set on the first frame after the host
  dropped frames. Gaps in `sequence` show how many pictures were dropped.

### 7.1 Latency and back-pressure policy

The host never buffers more than a few frames per stream. If the socket
cannot keep up, queued frames are discarded, a key frame is requested, and
frames are skipped until that key frame, which is then sent with the
discontinuity flag. Clients should decode and present immediately (no
jitter buffer) and may drop late frames only at key-frame boundaries.

## 8. Encoder selection (informative)

The host always selects the encoder backend automatically. H.264 prefers native NVENC
4:4:4 (High 4:4:4 Predictive) and falls back to D3D12 4:2:0; H.265 tries
D3D12 4:4:4, then native NVENC 4:4:4 (Main 4:4:4 range extensions), then
D3D12 4:2:2, then 4:2:0. The resulting sampling is reported in
`chroma_format` and `codec_string`. Browser hardware decoders often lack
4:4:4 support: a client should call `VideoDecoder.isConfigSupported()` and,
if unsupported, restart the stream with `"codec": "h265"`.

## 9. Close codes

| Code   | Use                                                       |
|--------|-----------------------------------------------------------|
| `1000` | Normal close / stream stopped                             |
| `1001` | Host shutting down                                        |
| `1002` | Unsupported protocol version                              |
| `1003` | Unexpected message type (binary on control, data on stream) |
| `1007` | Invalid audio header or unexpected text on an audio socket |
| `1008` | Authentication failure or policy violation                |
| `1009` | Signaling or audio message too large                      |
| `1011` | Internal host error                                       |
| `4001` | Signaling session superseded by a newer login             |

## 10. Reserved for future versions

These are not implemented in version 1; the names are reserved:

* Touch and pen input.
