# WFB-ng Project Analysis Report

## 1. Analysis baseline and scope

| Item | Inspected state |
| --- | --- |
| Repository remote | `https://github.com/ninano-rnd/wfb-ng` |
| Branch | `release-26.11` |
| Commit | `1f144d88a0b097b753919aac965871ecb2f26573` |
| Commit date | 2026-11-16 |
| Working tree before this report | Clean |
| Inspection environment | Windows / Git Bash |
| Method | Repository documentation, configuration, source, tests, and build definitions |
| Runtime verification | Not performed |

This is a source-level architecture and implementation assessment, not a
performance benchmark or security audit. No application code, operational
configuration, keys, or system settings were changed during the analysis.
Builds, tests, package installation, and radio operation were not executed.

The findings describe this checkout. Recommendations below are proposed next
steps, not features already implemented or verified deployment outcomes.

## 2. Executive summary

WFB-ng is a Linux-based packet transport over raw WiFi. It transports video,
MAVLink telemetry, and generic IP traffic without ordinary WiFi association
or the normal over-the-air ACK mechanism.

Its central architecture has two layers:

- C/C++ processes implement frame injection/capture, FEC, encryption,
  authentication, packet reordering, and deduplication.
- A Python/Twisted supervisor configures interfaces, starts those processes,
  connects application endpoints, collects statistics, and selects TX cards.

The separation is not absolute: Python also handles payload forwarding and
aggregation for MAVLink, the default tunnel, and UDP proxy services. Default
video traffic takes the direct C/C++ path instead.

This repository already contains a transport implementation, service model,
configuration system, monitoring interfaces, tests, and packaging definitions.
The recommended starting point is to establish a reproducible hardware and
software baseline, not to rewrite the transport engine.

## 3. Product purpose and boundaries

### 3.1 Responsibilities

| Capability | Purpose |
| --- | --- |
| Packet-oriented transport | Preserve application packet boundaries instead of serializing all input into a byte stream |
| Forward error correction (FEC) | Recover missing packets when enough fragments of a block arrive |
| Encryption and authentication | Protect payload contents and reject invalid encrypted packets |
| Multiple RX interfaces | Combine reception from several cards and remove duplicate output |
| Automatic TX diversity | Select a transmit card using reception quality |
| Multiple logical streams | Separate video, MAVLink, tunnel, and custom traffic |
| Distributed operation | Use radio interfaces attached to multiple hosts |
| Monitoring and logging | Expose link state for operators and external applications |
| Runtime controls | Change supported TX FEC and radio parameters without restarting the link |

A direct source UDP packet normally maps to one data radio frame. FEC adds
extra frames, and aggregation services may combine several small application
messages before they reach the radio transport.

FEC does not guarantee delivery after arbitrary packet loss. The design favors
low latency over retransmission-based delivery guarantees. Optional injection
retries address local driver queue rejection, not missing radio ACKs.

### 3.2 Components outside the transport engine

The repository does not independently supply the entire camera-to-display
system. External components are required for:

- Camera capture and H.264/H.265 encoding.
- RTP packetization where the camera does not provide it.
- Video decoding and display.
- Flight controller or other MAVLink endpoint.
- Ground control application.
- Supported WiFi drivers and physical radio hardware.

GStreamer examples and an RTSP relay are included. The enhanced OSD referenced
by the README is a separate project. A browser dashboard is not included.

Range, usable bitrate, and end-to-end latency depend on hardware, drivers,
antennas, power, interference, codec settings, and buffering. No such figures
were measured for this checkout.

## 4. End-to-end system architecture

### 4.1 Default video path

```text
Remote / Drone                              Ground Station

Camera
  |
Encoder / RTP packetizer
  |
UDP :5602
  |
wfb_tx ----- raw WiFi + FEC + encryption -----> wfb_rx
                                                  |
                                              UDP :5600
                                                  |
                                           Decoder / Player
                                                  |
                                               Display
```

Video encoding and decoding are outside the WFB packet transport. Python
starts and monitors the default video TX/RX processes but does not relay
their video payloads.

### 4.2 Other default traffic

```text
Flight controller <-- MAVLink --> WFB link <-- MAVLink --> GCS

Remote IP stack <-- TUN interface / WFB link --> Ground IP stack
```

The IP tunnel supports ordinary IPv4 applications. Direct streams are preferred
for high-bandwidth video and MAVLink where tunneling would add avoidable overhead.

### 4.3 Runtime lifecycle

```text
wfb-server
  |
  +-- Load layered configuration
  +-- Resolve profiles and streams
  +-- Configure local WiFi interfaces, or initialize cluster nodes
  +-- Create statistics endpoints and antenna selector
  +-- Start per-stream wfb_tx / wfb_rx processes
  +-- Connect UDP, serial, Unix socket, and TUN endpoints
  +-- Monitor process output and publish statistics
```

With the default streams, each endpoint runs five TX/RX processes:

- One video process: TX on the drone, RX on the ground station.
- Two MAVLink processes: TX and RX.
- Two tunnel processes: TX and RX.

The Python daemon manages their lifecycle. Installed systemd units provide
service-level restart behavior. `wifibroadcast@.service` uses `Type=notify`
and `Restart=on-failure`.

## 5. Repository and module map

### 5.1 Top-level layout

| Path | Responsibility |
| --- | --- |
| `src/` | C/C++ transport, tools, and C/C++ tests |
| `wfb_ng/` | Python supervisor, endpoints, statistics, and CLI |
| `wfb_ng/conf/` | Default and development configuration |
| `wfb_ng/tests/` | Python unit and integration tests |
| `scripts/` | Installation, systemd, binding, video examples, and network configuration |
| `doc/` | Transport specification and supporting material |
| `docker/` | Package build environments |
| `.github/workflows/` | Build, test, packaging, and analysis workflow definitions |
| `openwrt/` | OpenWrt package and service definitions |
| `debian/` | Package lifecycle scripts |
| `Makefile` | Native builds, tests, analysis, and packaging |
| `setup.py` | Python entry points and installed data files |
| `version.py` | Version derivation using release and commit metadata |

### 5.2 C/C++ programs

| Program | Main source | Responsibility |
| --- | --- | --- |
| `wfb_tx` | `src/tx.cpp`, `src/tx.hpp` | Input handling, FEC, encryption, and frame injection |
| `wfb_rx` | `src/rx.cpp`, `src/rx.hpp` | Capture, authentication, decryption, RX ring, FEC recovery, and output |
| `wfb_keygen` | `src/keygen.c` | Generate matching drone and GS key files |
| `wfb_tx_cmd` | `src/tx_cmd.c`, `src/tx_cmd.h` | Send runtime control commands |
| `wfb_tun` | `src/wfb_tun.c` | Standalone libevent-based TUN/TAP transport tool |
| `wfb_rtsp` | `src/rtsp_server.c` | Relay incoming H.264/H.265 RTP through a shared RTSP server |

Shared implementation:

- `src/wifibroadcast.hpp`: wire structures, framing constants, and size limits.
- `src/wifibroadcast.cpp`: socket, clock, and Radiotap construction helpers.
- `src/zfex.c`: Reed-Solomon FEC with SIMD-capable code paths.
- `src/radiotap.c`: receive-side Radiotap metadata parsing.

The inspected implementation uses Linux raw sockets for TX and libpcap for RX.

### 5.3 Python modules

| Module | Responsibility |
| --- | --- |
| `server.py` | Entry point, interface initialization, service orchestration, and binary logging |
| `services.py` | Merge stream settings and connect services to TX/RX processes |
| `protocols.py` | Subprocess protocols, statistics parsing, TX selection, and statistics APIs |
| `config_parser.py` | Parse configuration into settings and section objects |
| `conf/__init__.py` | Define configuration search order |
| `proxy.py` | UDP and MAVLink forwarding and aggregation |
| `mavlink_protocol.py` | MAVLink frame processing, CRC checking, ARM state, logging, and TCP integration |
| `tuntap.py` | TUN interface lifecycle and the default tunnel protocol |
| `cluster.py` | Allocate cluster endpoints and generate node initialization scripts |
| `cli.py` | Terminal-based link monitor |
| `latency_test.py` | Packet latency and rate measurement |
| `log_parser.py` | Offline binary log reading |
| `common.py`, `__init__.py` | Shared error, process, timer, and logging support |

`wfb_ng/mavlink.py` is generated protocol code, approximately 25,000 lines.
It is not the recommended entry point for understanding or modifying the
application logic.

The default Python `tunnel` service uses `tuntap.py`; it does not automatically
launch the standalone `wfb_tun` executable.

### 5.4 IPC and external interfaces

| Connection | Actual transport in this checkout |
| --- | --- |
| Direct video application to/from C/C++ | UDP, with optional direct Unix socket configuration |
| Python payload proxies to/from C/C++ | Primarily abstract Unix datagram sockets |
| C/C++ statistics to Python | Text records on subprocess stdout |
| C/C++ diagnostic output to Python | Subprocess stderr |
| Python statistics to CLI | Length-prefixed MessagePack over TCP |
| Python public statistics | Newline-delimited JSON over TCP |
| Cluster payload forwarding | UDP between nodes and central server |
| Automatic cluster initialization | SSH |

The internal C/C++ statistics records are not MessagePack. MessagePack is used
by the exposed CLI API and binary logging.

## 6. Transport mechanics

### 6.1 FEC and latency

Default video configuration is `fec_k = 8`, `fec_n = 12`: eight source fragments
and four parity fragments per block. Any eight valid fragments of that block
are sufficient for reconstruction.

The implementation avoids waiting for a full block on an otherwise healthy link:

1. `Transmitter::send_packet()` sends each source fragment immediately.
2. Once `k` source fragments are available, it computes and sends parity.
3. The receiver immediately outputs consecutive source fragments at the front
   of its RX ring when no earlier fragment is missing.
4. It invokes FEC recovery when needed and enough fragments have arrived.

The RX ring handles reordering and suppresses duplicate output. Unrecoverable
blocks can still produce gaps. TX FEC timeout and the separate RX block timeout
address different waiting conditions and must not be confused.

MAVLink and tunnel streams default to `k = 1`, `n = 2`.

### 6.2 Authentication, encryption, and sessions

Two primary packet types travel over the radio:

| Type | Contents |
| --- | --- |
| Session packet | Session key, epoch, channel identity, FEC parameters, and optional tags |
| Data packet | Encrypted and authenticated source or parity fragment |

Session information uses libsodium public-key authenticated encryption.
Payload fragments use ChaCha20-Poly1305 with a session key. Fragment nonces
encode a block index and fragment index.

Changing TX FEC parameters creates a new session key. RX initializes its codec
from the received session parameters and rejects data before a valid session.

`drone.key` and `gs.key` are complementary files, not identical copies of one
shared file. Each holds its own secret key and the other side's public key.

A third record type, `WFB_PACKET_DEDUP_STATS`, is used on the cluster forwarding
channel and is not an over-the-air packet type.

### 6.3 Addressing

| Concept | Example | Meaning |
| --- | --- | --- |
| RF channel | `165` | Physical WiFi channel/frequency selection |
| Link domain | `"default"` | Logical link identity |
| Stream ID | `0x00`, `0x10` | Unidirectional stream within a link |
| Application UDP port | `5602`, `14550` | Host-side application endpoint |

`hash_link_domain()` maps a domain string to a three-byte link ID using the
first three bytes of SHA-1. The channel identity combines that link ID and
the one-byte stream ID:

```text
channel_id = (link_id << 8) + stream_id
```

Different link domains do not create separate RF channels or eliminate
interference. A link domain is not an encryption password.

### 6.4 Packet sizes

The current maximum source payload is 3993 bytes, derived from `WIFI_MTU` and
protocol overhead. This is a limit, not a recommended deployment packet size.

The default aggregation budget, `radio_mtu`, is 1445 bytes. Video examples use
RTP packetization around 1400 bytes. Large packets require driver and peer
compatibility checks; source comments explicitly caution against assuming
that larger frames are safe in production.

Radiotap supplies injection/capture metadata; it is not part of the radio
payload delivered over the air.

## 7. Configuration and default services

### 7.1 Configuration precedence

The actual order in `wfb_ng/conf/__init__.py` is:

```text
master.cfg
  -> site.cfg
  -> /etc/wifibroadcast.cfg, or the WIFIBROADCAST_CFG override
  -> local.cfg
```

Later values override earlier values. Missing files are skipped by the
configuration discovery logic.

| File | Purpose |
| --- | --- |
| `master.cfg` | Documented defaults |
| `site.cfg` | Build-generated version and commit metadata |
| `/etc/wifibroadcast.cfg` | Installed operational overrides |
| `local.cfg` | Source-tree development overrides, loaded last |

The checked-in `local.cfg` actively sets `conf_dir` and `bin_dir` to `.`.
It does not define a target-specific camera, serial device, or radio setup.

The syntax resembles INI, but values are parsed using `ast.literal_eval`.
Strings require quotes, and booleans, `None`, lists, and dictionaries follow
Python literal syntax. Arbitrary Python expressions are not supported.

Keep site-specific changes in overrides rather than editing `master.cfg`.

### 7.2 Profiles and service composition

Top-level profiles such as `drone` and `gs` contain stream definitions.
Each stream combines a sequence of lower-level profiles, then applies its
inline overrides.

For example, drone video settings are composed as follows:

```text
base -> drone_base -> video -> drone_video -> inline stream overrides
```

This is implemented by `parse_services()` in `wfb_ng/services.py`.

### 7.3 Service types

| Service type | Purpose | TX diversity consideration |
| --- | --- | --- |
| `udp_direct_tx` | Direct application-to-transmitter path | Does not provide automatic card selection |
| `udp_direct_rx` | Direct receiver-to-application path | Can receive from multiple interfaces |
| `udp_proxy` | Python-mediated one-way or two-way UDP | Can participate in card selection |
| `mavlink` | MAVLink forwarding, aggregation, and link-state integration | Supports card selection |
| `tunnel` | IPv4 transport using a TUN interface | Supports card selection and keepalives |

The default video transmitter is `udp_direct_tx`. Without mirror mode,
unsupported multi-card or RX-only-card combinations are rejected. Merely
adding interface names does not enable automatic video TX diversity.

### 7.4 Default application endpoints

| Stream | Direction | Drone side | Ground side |
| --- | --- | --- | --- |
| Video | Drone to GS | Listen on UDP `0.0.0.0:5602` | Send to UDP `127.0.0.1:5600` |
| MAVLink | Bidirectional | Listen on UDP `0.0.0.0:14560` | Connect to UDP `127.0.0.1:14550` |
| Tunnel | Bidirectional | `drone-wfb`, `10.5.0.2/24` | `gs-wfb`, `10.5.0.1/24` |

MAVLink also supports serial endpoints and optional TCP integration.

| Stream | Drone-to-GS ID | GS-to-drone ID |
| --- | --- | --- |
| Video | `0x00` | Not configured |
| MAVLink | `0x10` | `0x90` |
| Tunnel | `0x20` | `0xa0` |

### 7.5 Important defaults

| Setting | Default | Interpretation |
| --- | --- | --- |
| `wifi_channel` | `165` | 5825 MHz channel selection |
| `wifi_region` | `'BO'` | Must be reviewed for the actual deployment jurisdiction |
| `wifi_txpower` | `None` | Use driver defaults |
| `bandwidth` | `20` | 20 MHz |
| `mcs_index` | `1` | Modulation/coding setting |
| Video FEC | `8/12` | Eight source and four parity fragments |
| MAVLink/tunnel FEC | `1/2` | One source and one parity fragment |
| `radio_mtu` | `1445` | Aggregation budget, not a universal physical interface MTU |
| `mavlink_agg_timeout` | `0.1` | Aggregation timeout in seconds |
| `tunnel_agg_timeout` | `0.005` | Aggregation timeout in seconds |
| `log_interval` | `1000` | Statistics interval in milliseconds |
| `mirror` | `False` | Do not replicate packets through every TX card |

Supported bandwidth mappings in software do not guarantee support by every
adapter, driver, peer, or regulatory domain.

### 7.6 Keys and binding

`scripts/bind/` and the `drone_bind` / `gs_bind` profiles provide a provisioning
workflow for transferring settings and the drone key through a dedicated
binding tunnel. Binding is separate from normal operational profiles and
requires its own deployment and security review.

Production key handling must preserve pairing and private permissions:

- Keep secret key files at mode `0600`.
- Use the repository's secure key-writing behavior when generating files.
- Use `install -m 600` rather than plain `cp` when installing a key.
- Do not regenerate existing operational keys as an installation shortcut.
- Keep production keys separate from disposable development/test directories.

## 8. Diversity and distributed operation

### 8.1 Local multi-card operation

RX can combine frames received through multiple cards. TX selection considers
both packet reception counts and RSSI:

1. Exclude cards marked RX-only.
2. Keep candidates whose packet counts are near the maximum.
3. Choose a strong candidate using RSSI.
4. Apply hysteresis to avoid excessive switching.

This prevents a card that reports high RSSI but loses many packets from being
selected solely on signal strength.

Mirror mode is different: it sends copies through all configured TX cards.
The default configuration warns against mirroring cards on the same frequency.

### 8.2 Cluster operation

```text
WiFi node A --\
WiFi node B ---- LAN / UDP ---- Central server ---- Applications
WiFi node C --/
```

- RX nodes capture and forward radio packets plus reception metadata.
- The central RX aggregator performs authentication, decryption, and recovery.
- Central TX prepares frames and distributes them to remote injectors.
- SSH is used for automatic node initialization, not as the payload tunnel.
- Manual mode uses generated node initialization scripts.

The implementation is in `wfb_ng/cluster.py` and the forwarding/distribution
modes of `wfb_rx` and `wfb_tx`.

OpenWrt packaging separates a binary-focused `wfb-ng` node from
`wfb-ng-full`, which includes the Python control plane. Cluster mode is useful
for distributing USB load and placing radios on separate hosts, but introduces
LAN, initialization, and mixed-version dependencies.

## 9. Monitoring and application integration

### 9.1 Entry points and default ports

| Entry point | Purpose |
| --- | --- |
| `wfb-server` | Run profiles and supervise the link |
| `wfb-cli` | Display live link state |
| `wfb-test-latency` | Measure packet behavior |
| `wfb-log-parser` | Read saved telemetry logs |

| Profile | CLI MessagePack/TCP | JSON/TCP |
| --- | --- | --- |
| Drone | `8002` | `8102` |
| GS | `8003` | `8103` |

The JSON endpoint is a server-pushed, newline-delimited TCP stream. It is not
HTTP REST or WebSocket. The CLI API uses length-prefixed MessagePack.

Typical observable fields include RSSI, SNR, packet/byte counters, FEC recovery,
loss, unique reception, per-antenna reception, TX injection latency, frequency,
MCS, bandwidth, and supported radio temperature measurements.

The inspected API protocols do not implement an authentication handshake and
send configuration information on connection. Restrict these services to a
trusted management network or enforce access controls externally.

### 9.2 Logging and runtime controls

The optional binary log is a gzip stream of length-framed MessagePack records.
It can include link statistics and configured MAVLink logging. Use
`wfb-log-parser` for offline inspection.

`wfb_tx_cmd` exposes runtime FEC and radio controls. The ability to change
parameters is not the same as an implemented end-to-end adaptive controller.
A policy that jointly adjusts FEC, MCS, and encoder bitrate based on link
conditions would require additional application logic.

A possible external dashboard architecture is:

```text
WFB JSON/TCP -> Application backend -> WebSocket -> Browser
```

This is a suggested integration design, not an existing repository feature.

## 10. Build, test, and deployment

### 10.1 Platform and dependencies

Native radio operation depends on Linux facilities, including raw packet
sockets, `iw`, `ip`, `/dev/net/tun`, and suitable drivers. The current Windows
checkout is suitable for editing and inspection, not validation of the full
radio runtime.

A Linux VM or WSL can support parts of build/test work, but actual adapter,
monitor-mode, and injection validation should target native Linux hardware.

| Area | Main dependencies |
| --- | --- |
| Native tools | C/C++ toolchain, GNU make, libsodium, libpcap, libevent |
| RTSP relay | GStreamer RTSP Server development libraries |
| Python | Twisted, msgpack, pyroute2, pyserial, Jinja2, PyYAML |
| Native tests | Catch2 v3-compatible installation and pkg-config metadata |
| Operation | `iw`, `ip`, supported driver, appropriate privileges |
| Packaging | Distribution-specific build tools and Python packaging environment |

`setup.py` expects version and commit environment values and installs native
executables as data files. This is not a Python-only application that becomes
fully operational through `pip install` alone.

### 10.2 Build commands

Run these in an appropriately prepared Linux development environment:

```sh
make all_bin   # wfb_rx, wfb_tx, wfb_keygen, wfb_tx_cmd, wfb_tun
make           # native tools, RTSP relay, development key preparation, tests
make test      # C/C++ tests followed by the Python Trial suite
make pylint    # Python static checks
make check     # cppcheck and sanitizer-based rebuild/tests
```

`make` may generate development keys when `gs.key` is absent. Do not run key
preparation against a directory containing an operational pairing without
reviewing its state first.

The current `make test` target includes three native test programs:

- `fec_test`: FEC benchmark and API validation.
- `libsodium_test`: cryptographic round-trip and benchmark coverage.
- `radiotap_test`: sub-channel encoding and validation.

Python tests can also be selected directly after building required binaries:

```sh
PYTHONPATH="$(pwd)" python3 -m twisted.trial wfb_ng.tests
PYTHONPATH="$(pwd)" python3 -m twisted.trial wfb_ng.tests.test_txrx
```

### 10.3 Test coverage and limits

The inspected test suite covers:

- Real TX/RX binaries through non-radio debug/aggregation paths.
- UDP and Unix socket operation.
- FEC recovery, timeout behavior, and runtime changes.
- Session validation and unfinished-block handling.
- Key derivation and private key replacement permissions.
- MAVLink parsing, CRC checks, and proxy behavior.
- TUN behavior, process failures, statistics parsing, CLI, and log reading.

Many tests do not require physical radios. Some TUN tests require root and
compatible system facilities. Unix datagram queue limits can affect tests;
Docker test builds configure that limit explicitly.

Neither test execution nor CI success was verified during this analysis.
Even successful software tests would not replace RF, thermal, power, and
end-to-end latency testing on the selected hardware.

### 10.4 Packaging and service operation

| Target or directory | Purpose |
| --- | --- |
| `make deb` | Debian/Ubuntu packages |
| `make rpm` | RPM packages |
| `make bdist` | Binary archive |
| `make deb_docker`, `make rpm_docker` | Containerized builds, with optional cross-architecture emulation |
| `.github/workflows/` | Distribution and architecture build/test definitions |
| `openwrt/` | Lightweight and full OpenWrt package variants |

Systemd units and supporting defaults are under `scripts/systemd/` and
`scripts/default/`. Package installation also applies sysctl settings.
The shipped Unix datagram queue setting is `net.unix.max_dgram_qlen=4096`.

Example installed-program commands, not executed during this analysis:

```sh
sudo wfb-server --profiles drone --wlans wlan0
sudo wfb-server --profiles gs --wlans wlan0
wfb-cli gs
wfb-cli --host 10.0.0.1 --port 8003 gs
```

The drone and GS commands represent separate endpoint hosts. Installed service
profiles use `wifibroadcast@drone` and `wifibroadcast@gs`. The current RTSP unit
is codec-specific, for example `rtsp@h264`.

Use the current argument parser and unit definitions when older documentation
examples differ from the implementation.

## 11. Compatibility and deployment risks

| Area | Finding | Required action |
| --- | --- | --- |
| Hardware | README identifies RTL8812AU/EU with external patched drivers and AR9350/ath9k-based configurations | Validate exact chipset, driver, kernel, and injection behavior |
| RX versus TX support | Monitor-mode reception does not prove reliable frame injection | Test both directions on the chosen cards |
| Regulatory settings | Defaults include region `BO`, channel 165, and driver-default power | Set and verify legally permitted local parameters |
| Packet sizes | Software accepts payloads larger than conservative deployment sizes | Establish a small-packet baseline before increasing MTU |
| Key lifecycle | Replacing paired keys breaks interoperability and can expose secrets if permissions are wrong | Preserve pairing, backup policy, and `0600` permissions |
| Management APIs | TCP telemetry has no authentication handshake in the inspected implementation | Restrict network access |
| Async control plane | Blocking operations can stall Twisted processing | Use deferred/asynchronous work or appropriate worker threads |
| Radio protocol | Shared packet structures affect other implementations and releases | Preserve wire compatibility or document explicit changes |
| Cluster protocol | Forwarder records and startup scripts have independent compatibility requirements | Test mixed versions and regenerate scripts when required |
| Runtime control protocol | Binary layouts in `src/tx_cmd.h` affect custom clients | Version-test control clients with their target binaries |
| Statistics API | Counters can be added, removed, or renamed between releases | Use compatible parsing and fallbacks |
| Licensing and contribution | GPLv3; upstream contribution rules reject AI-generated code | Review distribution obligations and contribution requirements |

According to `Changelog.md`, release 26.11 retains radio protocol and key
compatibility with 25.01, but has separate compatibility changes:

- RX statistics replace `dec_ok` with `session` and `data`, with additional
  unique/fragment counters.
- TX radio control messages add a sub-channel byte.
- Mixed-version cluster operation should upgrade the central server first.
- Manual cluster node scripts need regeneration for readiness reporting.

These are documented compatibility statements, not results of tests performed
for this report.

## 12. Recommended implementation roadmap

### Phase 1: Establish an unchanged baseline

1. Choose two Linux endpoint hosts and supported WiFi adapters.
2. Record kernel, driver, firmware, and repository versions.
3. Install dependencies and run native/Python tests.
4. Configure matching link identity, channel settings, and key pairing.
5. Send a synthetic RTP video source through the link.
6. Record packet loss, FEC recovery, CPU load, and end-to-end latency.

Exit criterion: a repeatable link with saved configurations and measurements.
Start with one radio per endpoint before introducing diversity or clusters.

### Phase 2: Integrate target applications

1. Connect the actual camera/encoder output.
2. Connect the intended MAVLink UDP or serial endpoint.
3. Enable the IP tunnel only where it is needed.
4. Verify systemd startup, process failure, and service restart behavior.
5. Verify decoder latency independently from radio transport latency.

Exit criterion: the intended applications work through the link with a clear
mapping from each application to its stream and endpoint.

### Phase 3: Add operational support

1. Define configuration and key provisioning procedures.
2. Enable suitable binary logging and retention.
3. Add monitoring or an API bridge if a custom UI is required.
4. Test power loss, process crashes, link interruption, and recovery.
5. Run long-duration thermal and resource-usage tests.
6. Define upgrade, rollback, and mixed-version policies.

Exit criterion: reproducible deployment and diagnosable failures, not merely a
successful one-time video demonstration.

### Phase 4: Optimize from measurements

1. Tune encoder bitrate and packetization.
2. Tune FEC, MCS, bandwidth, and aggregation timeouts.
3. Add TX diversity using a service type that supports selection.
4. Evaluate traffic shaping and stream priorities.
5. Introduce cluster mode only if topology or hardware limits justify it.
6. Implement automatic adaptation only with measurable goals and safeguards.

Do not infer available radio capacity directly from nominal WiFi link rates.
Account for FEC, headers, driver behavior, and competing streams.

## 13. Decisions required before implementation

The repository cannot determine these project-specific requirements:

- Endpoint boards, CPU architectures, and Linux distributions.
- Exact WiFi adapters, antennas, and driver versions.
- Camera model and output format: RTP/UDP, RTSP, or raw capture.
- Required resolution, frame rate, bitrate, and acceptable latency.
- MAVLink use, serial device/baud rate, and GCS application.
- Whether generic IP connectivity is necessary.
- Number of endpoints, radio cards, and concurrent links.
- Required recovery behavior, operating environment, and management access.

Resolve these before changing transport code or designing a custom interface.

## 14. Suggested source reading order and references

1. [README](../README.md): project scope, hardware, and basic operation.
2. [Default configuration](../wfb_ng/conf/master.cfg): services and tunables.
3. [Configuration loading](../wfb_ng/conf/__init__.py): actual precedence.
4. [Server](../wfb_ng/server.py): lifecycle and interface setup.
5. [Services](../wfb_ng/services.py): stream composition and process arguments.
6. [Protocols](../wfb_ng/protocols.py): IPC parsing, statistics, and TX selection.
7. [Wire definitions](../src/wifibroadcast.hpp): framing and compatibility boundaries.
8. [Transmitter](../src/tx.cpp) and [receiver](../src/rx.cpp): packet hot paths.
9. [Transport specification](wfb-ng-std-draft.md): protocol-level explanation.
10. [TX/RX tests](../wfb_ng/tests/test_txrx.py): executable integration examples.
11. [Makefile](../Makefile) and [setup.py](../setup.py): build and installation.
12. [Changelog](../Changelog.md): release-specific features and compatibility.
13. [Contribution rules](../CONTRIBUTING.md) and [license](../LICENSE.txt): project obligations.

## 15. Overall conclusion

The inspected repository is a substantial packet-radio foundation rather than
an empty application scaffold. Its most important boundaries are the C/C++
transport, Python service orchestration and payload proxies, external media
pipeline, Linux driver/hardware layer, and deployment/monitoring layer.

The most effective next step is to build and measure an unchanged two-endpoint
Linux setup, then add target-specific integration and operational features.
Core transport changes should follow an observed requirement, with regression
coverage and explicit compatibility review.
