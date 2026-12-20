# @lam/sftp Changelog

All notable changes to `@lam/sftp` are documented here.

## [3.8.2] - 2026-12-20

### Security

- `github.com/pkg/sftp` v1.13.13 (was v1.13.11): fixes GO-2026-7077, a data
  race reachable from the server's channel handling.

## [3.8.1] - 2026-12-20

### Security

- Pins `@lam/ssh` 3.1.1: `golang.org/x/crypto` v0.61.0 with every published
  fix (Go 1.26, as lamc 5.1 requires).

## [3.8.0] - 2026-12-19

### Changed

- Requires `lamc` 5.0 (`[compatibility] lamc = ">=5.0, <6"`): the compiler
  written in Lammergeier. No API change. The test runner checks the same
  range.
- Pins `@lam/ssh` 3.1.0 (its release for lamc 5.0).

## [3.7.2] - 2026-11-14

### Tests

- `tests/offline_concurrent_clients.lam`: 12 SFTP clients started from async
  tasks upload and download binary files (every byte value, distinct sizes,
  non-ASCII names) concurrently through one server backed by a byte-streaming
  `TenantStore` class; per-user directories from the authenticated session
  and a guard denying other tenants; directory listings; `..` segments
  resolved inside the virtual root; a connection limit of 1; read-only
  denial; typed store errors through `do/catch`; metrics. Clean under
  `--race`.

## [3.7.1] - 2026-11-03

### Changed

- Compatible with `lamc` 4.x: `compatibility.lamc = ">=1.18, <5"` (test runner too).

## [3.7.0] - 2026-11-12

### Added

- `onHostKeysFor(callback)`: host keys chosen per connection by the address
  the client connected to (the PROXY destination behind a trusted load
  balancer, else the listening address), for dedicated endpoints and keeping
  a migrated server's host key. The chosen keys are announced
  (`hostkeys-00@openssh.com`) instead of the configured ones.
- `SftpAuth.localAddress`: the destination address, for authorization per
  endpoint.
- The PROXY protocol reader keeps the destination address of v1 and v2
  headers.

## [3.6.0] - 2026-10-21

### Added

- Host key rotation: `SftpConfig.announceHostKey(key)` /
  `announceHostKeyFile(path)` announce keys that are not offered in the
  handshake. After authentication the server sends every host key in
  `hostkeys-00@openssh.com` (OpenSSH UpdateHostKeys) and answers
  `hostkeys-prove-00@openssh.com` with signatures over the session id.
- `SftpKey.fingerprint(privateKey)` and `SftpKey.publicKey(privateKey)`.
- OpenSSH user certificates: `SftpConfig.withUserCertificates()`. The CA
  signature, validity, principals and `source-address` are verified before
  the public-key callback, which receives the CA (`certAuthority`,
  `certAuthorityFingerprint`) and the certificate (`certKeyId`, `certSerial`,
  `certPrincipals`, `certValidAfter`, `certValidBefore`); `method` is
  `certificate`. Refused certificates count as failed attempts.
- `fsync@openssh.com`: `onFsync(callback)` on servers and handlers, called
  after the writes sent before the fsync on that handle; advertised only
  when set.
- Global requests other than `hostkeys-prove-00@openssh.com` are refused
  (they used to be discarded).
- The test runner takes `-k <text>` to run matching tests only.

## [3.5.0] - 2026-10-20

### Added

- PROXY protocol v1/v2 behind load balancers: `SftpConfig.withProxyProtocol(mode,
  trustedCidrs)` (`off`, `optional`, `required`); sessions, authentication
  callbacks, per-address limits and logs see the client address of the
  header. Headers from untrusted peers are never honoured.

### Changed

- Compatible with `lamc` 3.x: `compatibility.lamc = ">=1.18, <4"` (test runner too).
- Pins `@lam/ssh` 3.0.3.
- Integer divisions use `//` (lamc 3.0 makes `/` a float division).

## [3.4.0] - 2026-10-19

### Added

- Per-address authentication limits: `SftpConfig.withAddressAuthRateLimit`
  (a token bucket per client IP, checked before the server-wide
  `withAuthRateLimit` budget) and `withAddressLockout` (refuse an IP after
  repeated failures within a window). One address can no longer exhaust the
  server-wide budget and block sign-ins for everybody. Off by default.
- `SftpAddressLimiter` (`server.addressLimiter`), `SftpServer.allowAuthFrom`
  and `recordAuthOutcome`, and the `authThrottled` metric.

## [3.3.2] - 2026-10-18

### Changed

- Compatible with `lamc` 2.x: `compatibility.lamc = ">=1.18, <3"` (the test
  runner accepts the same range). Tested with `lamc` 2.0.0; no API change.
- Pins `@lam/ssh` 3.0.2.

## 3.3.1 - 2026-10-22

### Security

- Pins `@lam/ssh` 3.0.1, which moves `golang.org/x/crypto` to v0.58.0
  (GO-2026-6354 and GO-2026-6355: denial of service through deadlocked SSH
  channels, reachable on an SSH/SFTP server). Requires Go 1.26.

## 3.3.0 - 2026-10-19

### Added

- `SftpConfig.withAdaptiveCiphers(ciphers, fallback = [])`: offers `ciphers`
  (e.g. `fastCiphers()`) only to clients whose SSH version line shows
  support for them and `fallback` (default: the library's defaults) to every
  other client. The version line is read before the handshake (at most one
  second; silent clients get the fallback) and replayed to it.
- `SftpConfig.gcmCapable(clientVersion)`: OpenSSH 6.2+, libssh 0.9+,
  libssh2 1.11+, Go x/crypto, paramiko 3.5+, PuTTY 0.76+.

### Fixed

- The `fastCiphers()` documentation claimed every maintained client supports
  AES-GCM; libssh2 before 1.11 (curl on Debian 12, PHP ssh2) does not and
  could not connect to a GCM-only server.

## 3.2.0 - 2026-10-19

### Added

- `onOpenWrite(req)`: called when a client opens a file for writing, before
  any data. An error becomes the OPEN status (missing parent directory,
  permission, quota), so clients that create parent directories on demand
  (curl/libssh `--ftp-create-dirs`) and POSIX-style tools see the failure at
  open instead of on the first write.

### Changed

- Read-only servers (`setReadOnly`) refuse opening a file for writing at
  OPEN, not only on the first write.

## 3.1.0 - 2026-10-17

### Added

- `SftpServer.activeSessions()`: the authenticated connections with their
  auth metadata, `username`, `remoteAddress` and `connectedAt`.
- `SftpServer.disconnectWhere(key, value)`: closes every authenticated
  connection whose auth metadata `key` equals `value` (e.g. a suspended
  account or a revoked key) and returns how many were closed.

## 3.0.1 - 2026-10-16

### Fixed

- The `@lam/ssh` dependency pointed at the tag `v2.0.0`, which is not
  published (release tags are plain versions), so installing the package from
  Git failed. It now pins `@lam/ssh` `3.0.0`, the release this package is
  tested with.

## 3.0.0 - 2026-10-15

### Added

- Byte-slice streaming: `onReadAtBytes`/`onWriteAtBytes` on `SftpHandlers` and
  `SftpServer`, the `SftpByteStreamingStorage` interface and
  `useByteStreamingStorage`. Packet payloads reach the callback as `bytes`
  without the per-byte `list[int]` conversion (about 25% more loopback
  throughput, no per-packet `[]int` allocation). Byte callbacks take
  precedence over the `list[int]` ones; guards, read-only mode and metrics
  apply unchanged.
- SSH algorithm configuration: `withCiphers`, `withKeyExchanges`, `withMacs`
  (validated against the SSH library) and `SftpConfig.fastCiphers()` (AES-GCM
  only). OpenSSH clients then negotiate AES-GCM instead of ChaCha20-Poly1305:
  about 2x single-session throughput (443 → 881 MB/s upload, 445 → 1117 MB/s
  download) and 1.6–2.2x with 8 parallel sessions.
- `withBufferReuse(enabled)`: packet buffers are reused across requests by
  default.
- `benchmarks/throughput.lam`: single- and multi-session throughput benchmark
  (in-process clients, external clients, CPU profiles).

### Changed

- Fewer per-packet costs: reused packet buffers and lazily re-armed idle
  deadlines raised in-process upload throughput with 8 sessions from about
  3.0 to 4.3 GB/s. The idle timeout now closes a connection between
  `idleTimeoutMs - min(idleTimeoutMs/10, 1s)` and `idleTimeoutMs` after its
  last activity.

### Fixed

- `offline_server_roundtrip` waits for the single connection slot of the
  rejected login to be released before dialling again; under load the server
  could still be holding it and refuse the public-key connection.

### Removed

- **Breaking:** removed the root `tag()` helper. The package name and version
  are declared in `lamlib.toml`, and the generic top-level function made this
  package impossible to link together with any other package (or application)
  that also declared `tag()`, because all Lam modules share one Go package.

## 2.0.0 - 2026-09-30

### Added

- Public `SftpRequest.context() -> Result[lamcontext.Context]` access for direct
  Lam cancellation, expiration, wait, reason, value, and native-interop APIs.
- Consumer tests that stage both `@lam/sftp` and local `@lam/ssh`, assert the
  SSH-backed Ed25519 host-key format, and exercise the request context wrapper.

### Changed

- Replaced `tryListen`/throwing `listen` and `tryListenBackground`/boolean
  `listenBackground` twins with unsuffixed `Result[bool]` lifecycle APIs.
- Consolidated partial storage registration into compile-time checked `use`
  overloads and explicit typed `useStorage`, `useStreamingStorage`, and
  `useProtocolStorage` installers; retained a typed `useBackend` aggregate while
  removing runtime assertions and `go!` bridges.
- Migrated class constructors from `__init__` to `init`, file reads to
  `Os.readFile`, and request-context helpers to propagated `Result` values.
- Raised compiler compatibility to Lam 1.18 and declared `@lam/ssh` v2.0.0 as
  a pinned Git dependency after validating the sibling-checkout development flow.
- Delegated `SftpKey.generate()` to `SshKeyPair.generateHostEd25519`; it now
  returns `privateKeyPem`, moving secure key generation into the shared
  `@lam/ssh`/`lamcrypto` ecosystem while preserving `Result[str]`.
- Reimplemented `SftpRequest.cancelled()` and `deadlineUnix()` through
  `lamcontext.Context`; `_context` remains only as the native SFTP adapter slot.
- Kept `github.com/pkg/sftp v1.13.11` as the direct protocol-engine pin and
  moved `golang.org/x/crypto v0.55.0` ownership to transitive `@lam/ssh`.
- Retained the established SSH server transport in `server.lam` and
  `_adapter.lam` to avoid destabilizing the protocol engine, and refreshed the
  requirements, architecture, package layout, installation, examples, and
  testing documentation for Lam 1.18.

### Testing

- Added an installed-package SSH/SFTP loopback covering explicit typed storage
  installers, auth paths, request context, lifecycle hooks, failures, and metrics.

## 1.0.0 - 2026-09-12

### Added

- Initial callback-driven SFTP server built on `github.com/pkg/sftp` and
  `golang.org/x/crypto/ssh`.
- Password and public-key authentication callbacks with per-session metadata.
- Storage callbacks for reads, buffered writes, listings, metadata, and
  filesystem commands.
- Structural `SftpStorage` interface and chainable `SftpHandlers` registration.
- `SftpRequest`, `SftpFile`, `SftpConfig`, `SftpKey`, and protocol-aware
  `SftpErrors` helpers.
- Blocking and background lifecycle APIs with active-connection shutdown.
- Lammergeier-native request guards, request/result observers, read-only mode,
  and per-command callback helpers.
- Ready, listen, close, and error lifecycle hooks plus `wait()`, `shutdown()`,
  and `activeConnections()`.
- Request/path, file-kind, auth-metadata, and chainable configuration helpers.
- Complete `github.com/pkg/sftp` v3 server profile: hard links, POSIX rename,
  StatVFS, RealPath, Readlink, Lstat, UID/GID, extended attributes, and
  owner/group lookup.
- Random-access `SftpStreamingStorage` and aggregate `SftpBackend` contracts for
  large objects without whole-file buffering.
- Production mode with connection limits, handshake/idle deadlines,
  authentication throttling, multiple/encrypted host keys, and SSH auth limits.
- Atomic operational metrics, request cancellation helpers, and stdlib fallback
  logging.
- Public-import tests, including an in-process SSH/SFTP round trip.

### Changed

- Reorganized the package into focused models, interfaces, metrics, handlers,
  configuration, server, and internal adapter modules; `__init__.lam` is now a
  small public re-export surface.
- Replaced trivial placeholder functions with typed callback lambdas owned by
  `SftpHandlers` and `SftpServer`.
- Moved callback dispatch, storage method binding, command routing, request
  policy, and server lifecycle orchestration out of top-level Go helpers and
  into Lammergeier methods.
- Replaced the server lifecycle's raw Go `sync.RWMutex` with the stdlib
  `lamconcurrency.RWMutex`; adapter-internal locks remain native because Go
  invokes those protocol interfaces directly.
- Updated `golang.org/x/crypto` to v0.55.0, which fixes the SSH authentication
  permissions issue affecting earlier releases.
- Background serving now uses Lammergeier `async func`; `go!` remains only at
  the SSH, SFTP, networking, synchronization, random-access I/O, and key-codec
  boundaries.
