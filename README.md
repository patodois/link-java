<h1 align="center"><img src="docs/title.png" alt="link-java" width="289"></h1>

link-java implements the **rewrite-bridge passthrough link protocol v1** for **Java game-mod and plugin developers**, enabling a game to act as a host or guest alongside other games. The protocol is defined by
`docs/CONTRACT.md` in the `rewrite-bridge` repository (revision 9); this library is one
implementation of it, tested against the Rust reference peers (`fake_host`, `fake_guest`), which come with
the [`rewrite-bridge`](https://crates.io/crates/rewrite-bridge) crate:
`cargo install rewrite-bridge --version 0.4.0 --features link --examples`.

**Adding this to a game.** Read the [guide to adding a game](https://github.com/patodois/rewrite-bridge/blob/main/docs/INTEGRATING.md) first: it says whether to build a host or a guest, and has a host loop and a guest loop compiled against this library as Java 8 bytecode and run against rewrite-bridge's `fake_host` and `fake_guest`. The library has not been run in a server plugin. "Use it in your project" below gives the dependency.

- No dependencies, no native code, nothing from any game. Package: `dev.patodois.rewritelink`.
- **Java 8 or newer**: compiled with `javac --release 8`, so it loads on Minecraft 1.7.10 and 1.12.2
  (Java 8), 1.20.1 (Java 17) and 26.x (Java 21 and up). Nothing newer than Java 8 is used, not even
  the library calls: records are small final classes with the same accessor names (`foo()`),
  `equals`, `hashCode` and `toString`; `Control`, `LinkEvent` and `Wire.Datagram` are plain interfaces
  (not `sealed`), so a `switch` over them needs a `default`; time stamps come from `Instant.now()`,
  which has microsecond resolution on Java 9 and later and millisecond resolution on Java 8.
- Everything binds and connects to `127.0.0.1` only.
- Non-blocking: `Link.poll()` does not wait for the network or the peer, and `Link` methods are
  synchronized so a game thread may send while a helper thread polls (`LinkRunner` is that helper
  thread). A guest with an endpoint file reads that small file before each connection attempt, and the
  link prints one line to `System.err` once per session when the peer passes 1024 live entities.

## Contract revision 9

Revision 9 (section 9.5) sizes the collision burst to the receive buffer: a `poll()` sends at most
`Wire.collisionBurst(granted)` collision datagrams, `granted / 49152` from 1 to 32, where `granted` is the `SO_RCVBUF`
the system reports for the link's own UDP socket after the request for 4 MiB (8 if it cannot be read).
`Link.collisionBurst()` reads the link's value from its socket of the moment. A stock Linux grants 425984
(`net.core.rmem_max` 212992, reported twice), so the burst is 8 there; macOS and Windows grant the 4 MiB and keep 32.
Before, it was 32 everywhere, and on a stock Linux, where 26 full chunks fill the buffer, a 400-chunk snapshot never
completed (the two "review M2" tests failed there). Nothing on the wire changed.

## Contract revision 8

Revision 8 changes no message, field, datagram or file layout, so the protocol stays version 1 and a revision 7
peer still opens and keeps a session. What this library now does:

- **Candidates before a session.** While no session is live a host holds up to 4 connections that have not sent a
  complete first line (`Link.MAX_CANDIDATES`). The first whose first line is an acceptable `hello` becomes the
  session and the others are told `busy`; a refused one fails alone; a fifth connection displaces the oldest, with a
  `bye` that is not `busy` and no event. A silent connection can no longer keep the guest with the token out. `busy`
  is answered only while a session is live.
- **Bounds per poll.** A host accepts at most 8 connections per poll and holds at most 16 sockets while they close
  (beyond that the oldest is closed without its drain). A poll reads at most 1024 datagrams during a session and 64
  without one.
- **The UDP socket.** During a session the socket is connected to the peer, so the system drops other senders'
  datagrams before they are queued. A connected socket is never disconnected, and a Java `DatagramChannel` cannot be
  connected a second time without a disconnect, so the socket is replaced when a session ends: with UDP port 0 (the
  default) by a new socket on a new port, so `Link.udpPort()` may change between sessions and each `hello` announces
  the current one; with a fixed UDP port by closing the socket and binding a new one on the same port. If another
  process takes the fixed port in that instant, the next session runs on an automatic port, `Link.lastError()` says so
  during that session, and the fixed port is tried again when it ends. An unreachable peer port is a lost datagram,
  never the end of the session.
- **Pose order.** `sendPoses` never sends an entity a `time_us` lower than the last one it sent it: such a pose goes
  out with the last time plus 1 microsecond, counted in `Link.poseTimeRaised`. A pose with `Wire.POSE_TELEPORT`, and
  the first pose after `spawn` of the entity, may carry any time and restart its order; a receiver uses a teleport
  whatever its time, and a second `spawn` of a live entity forgets its last pose time.
- **A side that was not running.** After more than a timeout between two polls (a suspended process, a debugger, a
  machine that slept), the watchdog, a host's wait for a candidate's first line and a guest's wait for the host's
  `hello` start again at that poll. Polling less often than the timeout is still not conforming.
- **Texts.** The reason of a `bye` sent for a refused line, and the reason of the `HandshakeFailed` or `Lost` event, are
  fixed texts that quote nothing from the line (`heartbeat_ms outside 10 to 10000`, not the value). Text from the peer
  meant for people (the `game` of its `hello`, a `spawn` name, the reason of its `bye`) reaches the application with
  every character below U+0020 and U+007F replaced by a space; `provider`, `asset` and `path` are handed on as sent.
- **Files.** On a POSIX file system `PixelFile.Writer` creates its file with mode `rw-------`. `Endpoint.read` refuses
  on Unix a file that does not belong to the process's user; Java has no `geteuid()`, so this compares the file's
  `unix:uid` with the real user id from `com.sun.security.auth.module.UnixSystem` (they differ only in a set-user-ID
  process), and is skipped where Java cannot tell.
- **Windows pixel paths.** `PixelFile.Reader.open` refuses on Windows, before touching the path, everything that is not
  a drive-letter path (`X:\...`, `X:/...`, `\\?\X:\...`) or that names a device (`NUL`, `COM1`...): UNC and device
  paths never reach the file system. It also refuses a removable or CD-ROM drive. Java cannot tell a mapped network
  drive (it has no `GetDriveType` result for it) nor give the final path of an opened handle, so a mapped network
  drive and a directory link to a share are not refused. `PixelFile.Writer` refuses to create a file where a receiver
  would refuse it. Open a peer's `frame_channel` with the new `PixelFile.Reader.open(String)`, which also takes the
  `\\?\` form that `Paths.get` throws on.
- **Numbers.** A number literal anywhere in a line is refused exactly when its correctly rounded double is not finite;
  `Json` already gave that answer.

## Migrating pixel consumers to 0.3.0

`LinkEvent.Frame` is an unvalidated announcement. `Link` no longer filters frame numbers
before checking slots. Present frames with `reader.readLatest(frameReady, wantDepth)`;
`read` remains an unordered inspection/re-read API. Set `wantDepth` to false to omit depth.
Only successful copies advance order; `staleReads()` counts duplicate/older nonzero frames.
A null announcement returns null without changing counters. On a new channel, session loss,
or `reader.isGone()`, close the old reader and clear its cached image, even when opening a
replacement fails. Discard asynchronous results from replaced readers. A reader's reads and
`close()` lock it, so closing it on another thread waits for a read in progress. This minor version
is intentionally incompatible with old presentation consumers despite unchanged signatures.
Unix readers use bounded positional I/O and never invoke Unsafe when closing. Windows keeps
a read-only map. See [PIXEL-IO.md](PIXEL-IO.md).


## What is in it

| Class | Role |
|---|---|
| `Wire` | Binary datagrams (header, Heartbeat, Camera, Pose, Collision, Frame): encode, decode, chunking |
| `Control` | TCP JSON-line messages (`hello`, `spawn`, `despawn`, `input`, `frame_channel`, `bye`) |
| `Json` | A small strict JSON reader/writer for the control lines |
| `Tokens`, `Endpoint` | The optional authentication token and the endpoint file (contract revision 6, below) |
| `Link` | One side of a session: handshake, version negotiation, heartbeats, the monotonic watchdog, non-frame staleness and foreign-datagram rules, bye + half-close + drain (CONTRACT 6.1) without blocking |
| `LinkRunner` | A daemon thread that polls a `Link` and hands events to a listener |
| `LinkEvent`, `LinkConfig` | What `poll()` reports, and the settings |
| `Quat` | Quaternion helpers in the link's convention |
| `PixelFile` | The pixel file: `Reader` (positional Unix I/O or a Windows map, validated presentation order) and `Writer` |
| `LinkDemo` | A command-line stand-in host or guest, mirroring the Rust `fake_host` / `fake_guest` |

`PixelFile` is the shared-memory pixel channel of CONTRACT 9.6 (revision 3): a `Reader` that reads the
file with bounded positional I/O on Unix or a protected Windows map, validates it, and copies a slot with the seqlock (colour and the optional linear depth
plane), and a `Writer` for the sending side. `frame_channel` and `Frame` are parsed by `Link` as usual.
A Java mapping holds at most 2 GiB, so the `Writer` (which maps the file everywhere) and the Windows `Reader` refuse a
pixel file larger than 2147483647 bytes, for example 4096 x 4096 with depth and 16 slots, which the contract allows.
The Unix `Reader` maps nothing and reads larger files.

The seqlock has to work without `VarHandle` and without `sun.misc.Unsafe`, which Java 8 does not offer
or this library does not want. (Windows writers and Windows mapped-reader cleanup may reach for Unsafe, by
reflection and only to unmap the file; see "Contract revisions 4 and 5" below.) Writers and Windows readers access `lock` through a `LongBuffer` view of the mapping
(one aligned 64-bit access on every platform; `ByteBuffer.getLong` can be assembled byte by byte on a
Java 8 that does not know the CPU), and the contract's release and acquire fences are a full fence made
from a volatile read-modify-write (`AtomicInteger.incrementAndGet`), which Java 8 specifies as a total
order and HotSpot compiles to a real barrier that the JIT also respects for the mapped memory. The
long comment at the top of `PixelFile.java` has the details, and `PixelFileTests` runs a writer thread
against a reader thread (two slots, so the writer keeps lapping the reader) to check that a torn copy is
never accepted in that test. Unix readers use bounded observations, with the publication limits
described in [PIXEL-IO.md](PIXEL-IO.md); these are not formal atomic acquire loads from a peer.

## Authentication: the token and the endpoint file (contract revision 6, version 0.2.0)

Authentication is optional and the host decides it. A host with no token accepts any guest, exactly as before; a
guest with no token sends none. Two new settings in `LinkConfig`, both `null` by default:

- `token` (`String`): on a host, the token a guest's `hello` must carry; on a guest, the token it sends. It has 1 to
  256 bytes of UTF-8 (bytes, not characters) and no U+0000; otherwise `Link.host` / `Link.guest` throw
  `IllegalArgumentException`.
- `endpointFile` (`java.nio.file.Path`): a host writes `{"control_port":N,"token":"..."}` there once it has bound its
  control port (with the port it really got; with `token == null` it first makes one) and removes the file when it
  closes, if the file still holds that port and token; if the file cannot be written, `Link.host` throws `IOException` and the port is released. A guest reads
  the file before every connection attempt, the first and each reconnect, and uses its port and token; if the read
  fails it makes no attempt that time and tries again after `reconnectMs`.

```java
// The directory must exist: the library creates none. ~/.cache/rewrite-link is the contract's place on Linux without
// XDG_RUNTIME_DIR; macOS and Windows have their own (CONTRACT.md 6.2). On Unix, create it owner-only (0700).
Path dir = Paths.get(System.getProperty("user.home"), ".cache", "rewrite-link");
if (FileSystems.getDefault().supportedFileAttributeViews().contains("posix")) {
    Files.createDirectories(dir, PosixFilePermissions.asFileAttribute(PosixFilePermissions.fromString("rwx------")));
} else {
    Files.createDirectories(dir);
}
// Host: the library makes a token (64 hex digits) and writes it, with the bound port, to a file only this user can read
LinkConfig h = new LinkConfig("My Game");
h.endpointFile = dir.resolve("my-game.json");
// Guest: the same path, nothing else to configure
LinkConfig g = new LinkConfig("My Rewrite");
g.endpointFile = h.endpointFile;
```

A host with a token checks the guest's `token` before every other check of the handshake, in constant time, and
refuses a missing, out-of-range or unequal one with `{"type":"bye","reason":"unauthorized"}` (the `HandshakeFailed`
event reason is exactly `unauthorized`; the guest's is `peer said bye: unauthorized`). A host without a token, and a
guest, parse a `token` they receive and ignore it. No token appears in a `bye`, an event, an exception message or a
`toString()` (`LinkConfig`, `Control.Hello` and `Endpoint` print `<redacted>`).

Public helpers: `Tokens.generate()` (32 bytes from `SecureRandom`, 64 lowercase hex digits), `Tokens.equal(byte[], byte[])`
(the contract's constant-time method), and `Endpoint.write(path, port, token)`, `Endpoint.read(path)`,
`Endpoint.delete(path)`. `write` makes a temporary file in the same directory, exclusively and with mode `rw-------` from
creation where the file system has POSIX permissions, then renames it over `path` atomically; it does not create
directories. `read` follows symbolic links, refuses anything that is not a regular file (checked before opening, so a FIFO
cannot block it), refuses on POSIX a file with group or other permissions, refuses more than 4096 bytes, and parses the
file with the strict control-line parser; its errors never quote the file. Where the default file system has no POSIX
view (Windows) the permission check is skipped; the directory's ACL is what keeps other users out (no test checks the ACL).
The tests of this path run in CI on `windows-latest` (JDK 21, `./gradlew check`: the endpoint file tests and the shared
endpoint vectors, 47 cases of which 4 skip themselves there: file modes and a FIFO), but nothing was run as two processes or in a
game on Windows. `Link.close()` removes the file the link wrote, and only that one: it reads the file first and deletes
it only if a guest would accept it and it holds this host's port and token (compared in constant time), so a file another
host has written to the same path since, a file that is not an endpoint file and one that cannot be read stay. A JVM that
dies leaves its file behind (the token dies with it, the next host makes a new one).

What the token protects, in two sentences: it keeps out other users of the machine and any process that cannot read the
endpoint file, and it defeats a process that takes the control port before the host starts (the host's bind fails, so no
file is written and the guest never hands its token to the squatter). It does not protect against a process running as the
same user, against root, or against anyone reading the clear-text loopback traffic; see section 6.2 of the contract.

A `hello` whose `token` is not a string is a protocol error even when the receiver has no token; with a duplicated
`token` key the last one wins, as for every field.

## Contract revisions 4 and 5

Revision 5 (version 0.1.3) only makes the library stricter about what it accepts and sends; no message,
field or byte layout changed, so the protocol stays version 1 and a revision 4 peer still interoperates:

- **No NUL in a control line.** A `\u0000` escape in any string of a control line (a value, a key, an unknown
  field, a nested one, a value that a later duplicate key overrides) is a protocol error. A string handed to
  the encoder (spawn `provider`, `asset` and `name`, `hello` `game`, `bye` and `input` `reason`,
  `frame_channel` `path`) has U+0000 replaced by U+FFFD before it is written.
- **At most 4096 collision chunks.** `Wire.MAX_COLLISION_CHUNKS` is 4096, so a snapshot has at most
  925696 triangles (32 MiB on the wire). A datagram with a larger `chunk_count` is malformed (it was
  65535 before), `Wire.encode` and `Wire.chunks` refuse it, and `Link.sendCollision` throws a
  `WireException` for a bigger snapshot before it copies or queues anything. Send the triangles nearest to
  the centre instead.
- **Frame sizes are checked against the datagram.** `PixelFile.Reader.read(FrameReady, boolean)` (and
  `read(frame, slot, width, height, wantDepth)`) skips a frame, before copying a pixel, when the `Frame`
  datagram's width or height is 0 or above the file's, when the slot header's is, or when the two differ.
  The slot need not be `frame % slots`, and frame 0 is always skipped. `read(frame, slot, wantDepth)` is kept so that
  existing programs still build, but it cannot compare with the datagram and is **not conformant** to contract
  section 9.6 (reader step 2): use the new calls for every `LinkEvent.Frame`. The writer refuses a frame of
  0 x 0 or larger than the file, as before.

Revision 4: what the code review of both implementations changed, in the order of the contract (section
12 of `CONTRACT.md` has the reasons):

- **`Link.sendCollision` queues.** It returns the query number at once, and each `poll()` sends at most
  32 collision datagrams (`Wire.COLLISION_PER_POLL`; revision 9: `Link.collisionBurst()`, 8 on a stock Linux), so keep polling after a big snapshot. A snapshot
  queued while an older one still has chunks waiting replaces them. Receivers ask for a 4 MiB UDP buffer.
- **Poses need a `spawn`.** A receiver keeps pose state only for entities the peer spawned (at most
  1024 live ones, `Wire.MAX_ENTITIES`); poses of other ids are dropped and counted in
  `Link.unknownEntity`, spawns beyond the table in `Link.spawnIgnored`. A host that publishes poses of its
  own entities must `spawn` them first.
- **`heartbeat_ms` is 10 to 10000.** A hello outside it fails the handshake; `LinkConfig.heartbeatMs` is
  clamped to the range when the link is built.
- **`Link.announceFrames(...)`** sends the `frame_channel` line, for a `Control.FrameChannel` or straight
  from a `PixelFile.Writer`. A new `frame_channel` requires the consumer to replace its pixel reader and clear cached pixels. Presentation order belongs to that reader.
- **`PixelFile.Reader.open`** refuses a relative path, a symlink or anything that is not a regular file,
  `width` or `height` above 16384, a `stride` other than `width * 4`, and sizes that overflow. `read`
  returns null when the file shrinks or a positional copy fails; `isGone()` also reports a detected shrink. Unix readers do not access peer-owned mappings (revision 7).
  Java cannot open a FIFO without blocking, so the type is checked before the open.
- **`PixelFile.Writer`** creates its file with `CREATE_NEW`, validates its arguments
  (`IllegalArgumentException`, nothing written, no frame number used), always leaves the slot lock even,
  and refuses writes after `close()`. On Windows, where a mapped file cannot be deleted, `close()` unmaps
  the buffer before deleting the file, through `sun.misc.Unsafe.invokeCleaner` (Java 9+) or the buffer's
  cleaner (Java 8), both by reflection; where neither works the file outlives the writer. There JDK 24 and
  later print one `WARNING` about `sun.misc.Unsafe::invokeCleaner` on stderr at the first close;
  `--sun-misc-unsafe-memory-access=allow` silences it. On other systems the writer deletes the mapped file,
  leaves the mapping to the garbage collector and prints nothing (`wasUnmapped()` is then false).
- **`Json`** accepts exactly what the Rust side's `serde_json` accepts, except a NUL escape (`\u0000`),
  which the contract refuses in any string: no leading zeros, unicode escapes of exactly four hex digits
  with valid surrogate pairs, 127 levels of nesting.
- **`equals` / `hashCode`** of `Wire.Camera`, `Wire.Pose`, `Wire.CollisionChunk`,
  `LinkEvent.Collision` (and so `Wire.Decoded`) and `PixelFile.Frame` compare array contents. `Wire.encode` refuses a
  `chunk_index` that is not below `chunk_count`, and frame 0.
- Datagrams are accepted from exactly `127.0.0.1:<the peer's udp_port>`.

## Use it in your project

No account and no release upload is needed: [JitPack](https://jitpack.io) builds a git tag of this repository on the first
request and serves it as a Maven artifact (`jitpack.yml` asks it for JDK 21, which Gradle 9 needs). The coordinates are

```
com.github.patodois:link-java:<tag>        e.g. com.github.patodois:link-java:v0.3.0
```

where `<tag>` is a tag of this repository (see the [releases and tags](https://github.com/patodois/link-java/tags)); `main-SNAPSHOT`
gives the latest commit of `main`. The jar has no dependencies and runs on Java 8 or newer.

Gradle (Groovy; in `settings.gradle` or in the `repositories` block of `build.gradle`):

```groovy
repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}
dependencies {
    implementation 'com.github.patodois:link-java:v0.3.0'
}
```

Gradle (Kotlin):

```kotlin
repositories {
    mavenCentral()
    maven("https://jitpack.io")
}
dependencies {
    implementation("com.github.patodois:link-java:v0.3.0")
}
```

Maven:

```xml
<repositories>
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
</repositories>

<dependency>
  <groupId>com.github.patodois</groupId>
  <artifactId>link-java</artifactId>
  <version>v0.3.0</version>
</dependency>
```

A Minecraft mod has to carry the library inside its own jar (jar-in-jar or `jarJar`, as
[minecraft-link](https://github.com/patodois/minecraft-link) does), because the loader does not resolve Maven dependencies.

### A host and a guest in about ten lines each

Both sides poll once per frame or tick; `poll()` does not wait for the network or the peer. The host is the game you play (it sends the camera), the guest
publishes an entity that the host draws. Everything runs on `127.0.0.1`, port 47800 by default.

```java
import dev.patodois.rewritelink.*;
import java.util.Collections;

// Host: listen, send the camera every frame, read the guest's poses
try (Link link = Link.host(new LinkConfig("My Game"))) {
    while (running) {
        for (LinkEvent e : link.poll()) {
            if (e instanceof LinkEvent.Poses) draw(((LinkEvent.Poses) e).poses());
        }
        if (link.isConnected()) link.sendCamera(Wire.Camera.lookAt(eye, target, 1.0f, 0.1f, 1000f, 1280, 720));
    }
}

// Guest: connect, spawn one entity, and answer every camera with its pose
try (Link link = Link.guest(new LinkConfig("My Rewrite"))) {
    while (running) {
        for (LinkEvent e : link.poll()) {
            if (e instanceof LinkEvent.Connected) link.spawn(new Control.Spawn(1, "My Rewrite", "demo/cube", "Cube"));
            if (e instanceof LinkEvent.Camera) link.sendPoses(Collections.singletonList(Wire.Pose.identity(1, Wire.nowUs())));
        }
    }
}
```

`running`, `draw`, `eye` and `target` are yours. `LinkRunner` polls on a helper thread when you would rather not poll yourself, and
`LinkDemo` (`./gradlew demo`) is a longer, runnable version of both sides.

## Build and test

```sh
export JAVA_HOME=/path/to/jdk                    # JDK 17 or newer: Gradle 9 needs it; javac --release 8 makes a Java 8 jar
./gradlew build --no-daemon                       # build/libs/link-java-<version>.jar, and the tests
./gradlew linkTests --no-daemon                   # just the tests
./gradlew demo --no-daemon --args="guest --port 47800 --orbit"
./gradlew demo --no-daemon --args="guest --port 47800 --frames"        # renders a disc with depth into a pixel file
./gradlew demo --no-daemon --args="host --port 47800 --big-collision 400"  # a 3.2 MB collision snapshot each second
```

The tests are a plain runner (`LinkTests`, no JUnit): they encode and decode the contract's worked
example byte for byte, check every layout offset and length, reject malformed input (plus a
20,000-case fuzz), and run live sessions in one process (handshake, state flow, stale drops,
`busy`, bad hello, watchdog, clean bye with half-close, foreign addresses), then `RevisionEightTests` (the revision 8
rules, one group each), `ReviewTests` (one
regression test per finding of the revision 4 review, and the revision 5 rules) and `PixelFileTests`
(layout, depth plane, refusals, and the writer-against-reader contention test), then `TokenTests` (revision 6: the
constant-time comparison, token generation, the endpoint file, live links with a token and an endpoint file, and
secrecy). They are compiled
for Java 8 too and can run on a Java 8 runtime:

```sh
java -cp build/classes/java/main:build/classes/java/test dev.patodois.rewritelink.LinkTests
# a longer contention soak: add -Dlinkjava.contentionMs=20000
# only the tests whose name contains a text (the Gradle tasks do not pass system properties on):
java -Drbl.testFilter="endpoint file" -cp build/classes/java/main:build/classes/java/test dev.patodois.rewritelink.LinkTests
```

### Shared test vectors

`tests/vectors/link` holds the protocol's shared test vectors: control lines, UDP datagrams, pixel files and
scripted sessions over real sockets, each with the result the contract demands. They are derived from
`CONTRACT.md` alone, and the Rust, Java, C and C# implementations of the link all run the same files.
`VectorTests` (called at the end of `LinkTests`, so part of `linkTests` and `linkTestsPreferIpv6`) runs them
against this library and lists every failing vector together, with its id, section and basis. A vector that this
library is known to disagree with is named in `KNOWN_DISAGREEMENTS` with the reason; it is reported but does not
fail the run, and the run fails when such a vector starts to pass, so the list cannot go stale.

The directory is a copy of the one in rewrite-bridge, pinned by digest: `VectorTests` checks every file against
`tests/vectors/link/SHA256SUMS`, and the SHA-256 of `SHA256SUMS` against the constant `VECTORS_DIGEST`, so the
vectors only change together with a deliberate edit of that constant. To take new vectors, run
`scripts/sync-link-vectors.sh <this repository>` from the rewrite-bridge checkout (it replaces
`tests/vectors/link`, keeps the `.gitattributes` entry that stops line-ending conversion, and prints the digest),
paste the printed digest into `VECTORS_DIGEST`, and run the tests. `RBL_VECTORS_DIR` points the runner at another
directory and `RBL_VECTORS_SKIP_LARGE=1` skips the cases that need a sparse file of up to 1 GiB, and the test that
opens a sparse pixel file of just over 2 GiB.

### Interop peer

`InteropPeer` (in the test sources) is this library's side of the cross-language interop test of rewrite-bridge
(`tests/interop`): a scripted host or guest session against another implementation of the link, over real sockets
and a real pixel file. `./gradlew testClasses` compiles it; then, in two terminals (or let `tests/interop/run.sh`
of rewrite-bridge start them):

```sh
java -cp build/classes/java/main:build/classes/java/test dev.patodois.rewritelink.InteropPeer host --port 47810 --label java
java -cp build/classes/java/main:build/classes/java/test dev.patodois.rewritelink.InteropPeer guest --port 47810 --label java
```

It prints log lines and, as its last line, `RBL-INTEROP-RESULT {json}`; the exit status is 0 when every check
passed, 1 when one failed and 2 for a bad command line. `stats` is `null`: the peer does not report the counters
that `Link` keeps (its public `datagramsSent`, `malformed`, `stale` and the others).
With `--endpoint FILE` (host: `--port 0`) the host's library generates a token and writes the file, and the guest's
library reads it; `--expect-unauthorized` (host) and `--wrong-token` (guest) run the refusal scenario. The result line has
the keys `mode`, `connected` and `handshake_failed`, and the peer never prints a token.

Consumers either depend on the jar or compile `src/main/java` together with their own sources
(`hytale-link` does the latter, `minecraft-link` includes this project as a Gradle composite build
and bundles it into its mod jar).

## History

This code was written and tested inside `hytale-link` (package `dev.patodois.hytalelink.link`), and
moved here unchanged apart from the package name and the runner thread's name. It was then
ported to Java 8 without changing what it does (see "What is in it").

## License

MIT OR Apache-2.0, at your option: see `LICENSE-MIT` and `LICENSE-APACHE`.
