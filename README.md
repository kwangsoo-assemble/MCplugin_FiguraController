# MCplugin_FiguraController

**[한국어](#한국어)** 설명은 아래에 있습니다.

> A **server-owned state & signal** plugin for a custom-forked Figura environment (Paper / Purpur **1.21.8**).
> The server holds player, mob and global "states" and sends only what changed to the clients that need to see it.
> The forked Figura client receives them and exposes them to avatar Lua as `server_data`.

| | |
|---|---|
| Server | Paper / Purpur 1.21.8 · Java 21 |
| Required plugin | **FiguraFSB** — [MCplugin_FiguraFSB_quadaFork](https://github.com/kwangsoo-assemble/MCplugin_FiguraFSB_quadaFork) |
| Companion client | **Figura fork** `0.1.6-but-ai-edited.1` or later (now named like `0.1.6.4`) — [MCmod_Figura_quadaFork](https://github.com/kwangsoo-assemble/MCmod_Figura_quadaFork) (the official Figura cannot receive states) |
| Protocol | a single FSB custom packet `figuracontroller:v1` (binary · once at the end of a tick · changes only) |
| License | MIT |
| Minecraft 26.3 | A separate test branch, [`26.3`](https://github.com/kwangsoo-assemble/MCplugin_FiguraController/tree/26.3) (see "26.3 branch" below) |
| Minecraft 26.4 | A separate test branch, [`26.4`](https://github.com/kwangsoo-assemble/MCplugin_FiguraController/tree/26.4) (see "26.4 branch" below) |

⚠ Source comments and the full documentation (`API.md`) are in **Korean**.

## What it does

```
[server]  FiguraController ── state store (players · mobs · global) · persistence · expiry · presets · /fc
            ▲ Java API · Bukkit events
            │  FSB packet "figuracontroller:v1"
            ▼
[client]  Figura fork ── client-wide store (outside avatars) → Lua global `server_data`
```

- **State** — a persistent value (JSON). The subject is a player, a mob (entity UUID) or global. Writing the same value again does nothing
  - `persist` (on by default) — saved by the server (players = files · mobs = entity PDC · global = file)
  - `private` — for a player, only that player's client · for a mob, server only
  - `expire` — removed automatically after N ticks
- **Signal** — a one-shot "do this now". Receivers: clients tracking the subject (default) · self · everyone · a list of players
- **Receivers** — player and mob states go only to clients that are **tracking** the subject (plus the player). Everything is sent the moment
  a client starts tracking it, and the client drops it when tracking ends
- **Avatar → server** — a host avatar sends a signal with `server_data:send(name, data)` (signals sent by someone else's avatar copy are dropped)
- **Replay (Flashback)** — the client fork writes the whole store into every recording snapshot, so seeking restores the values of that moment
- **Tab completion** — `completions/*.yml` lists value candidates per state and signal (named lists · online players · values in use · integer ranges). Saving the file applies it without a restart

## Usage (short)

**Command `/fc`**

```
/fc state set Steve skin "A"
/fc state set Steve buff true --transient --expire 200
/fc state set global mode "race"
/fc signal Steve SCREENSHAKE [1,2,3] --to all
/fc status
```

**From another plugin — Java API** (`provided` dependency · there is no remote Maven repository)

```yaml
# plugin.yml
depend: [FiguraController]      # if your plugin must run without it, use softdepend and check isPluginEnabled("FiguraController") first
```

```bash
# install the jar from Releases into your local Maven (or ./mvnw install in this repository — FiguraFSB first, see "Building" below)
mvn install:install-file -Dfile=figuracontroller-0.2.1.jar \
    -DgroupId=kr.asmbl -DartifactId=figuracontroller -Dversion=0.2.1 -Dpackaging=jar
```

```xml
<dependency>
  <groupId>kr.asmbl</groupId>
  <artifactId>figuracontroller</artifactId>
  <version>0.2.1</version>
  <scope>provided</scope>
</dependency>
```

```java
FiguraControllerAPI api = FiguraController.api();             // main thread only · IllegalStateException if the plugin is disabled
api.set(player, "skin", new JsonPrimitive("A"));               // true if it changed · sent to clients once at the end of the tick
api.get(player, "skin");                                       // Optional<JsonElement> — the subject's own value only (a copy)
api.sendSignal(player, "SCREENSHAKE", data, Audience.ALL);     // default is Audience.TRACKERS (clients tracking the subject + the player)
api.global().set("mode", new JsonPrimitive("race"));

@EventHandler public void onState(FiguraStateChangeEvent e) { }     // after a state changed (sync) — getSubject · getName · getOldValue · getNewValue · getCause
@EventHandler public void onSignal(FiguraSignalReceiveEvent e) { }  // signal from the player's own (host) avatar — getPlayer · getName · getData
```

All of the Java API (options · receivers · events · threading rules) — [`API.md` §3](API.md#3-java-api-팀원-플러그인) (Korean)

**Avatar — Lua**

```lua
local skin = server_data:get("skin")               -- own value · falls back to the global value
server_data.STATE_CHANGED:register(function(name, new, old, subject, initial) end)
server_data.SIGNAL:register(function(name, data, subject) end)
server_data:send("JUMP_PAD", { power = 3 })         -- host avatar only
```

- **Full usage** (Java API · Bukkit events · `/fc` · tab completion · Lua · receivers · storage format · config · diagnostics) — [`API.md`](API.md) (Korean)
- CommandHelper functions (`fc_state_set` and so on) come from a separate CommandHelper extension — not in this repository

## Storage · config

```
plugins/FiguraController/
  config.yml               commandFeedback · debug · saveDelayTicks · oldCoreWarnTicks
  global.json              global states
  players/<uuid>.json      player states
  presets/<name>.json      presets (default is created on first run)
  completions/*.yml        tab-completion candidates (per state · signal · a sample default.yml on first run)
entity PDC  figuracontroller:states   mob states
```

## 26.3 branch (test build)

There is a separate test branch, [`26.3`](https://github.com/kwangsoo-assemble/MCplugin_FiguraController/tree/26.3), for Paper / Purpur **26.3**.
`main` (1.21.8) is unchanged, and this README is kept identical on all three branches (`main`, `26.3` and `26.4`).

- The code and the protocol (`figuracontroller:v1`) are the same as on `main` — only the build setup was moved to 26.3 (Java 25 · `paper-api 26.3.build.214-stable`).
- Version `0.2.1+26.3` · release `v0.2.1+26.3` — not marked as "Latest".
- It needs the `26.3` branch of FiguraFSB, and the companion client is the `26.3` branch of MCmod_Figura_quadaFork.
- Building — a Java 25 JDK · the same as "Building" below (install the FiguraFSB 26.3 jar into the local Maven repository, then `./mvnw package`).

## 26.4 branch (test build)

There is a separate test branch, [`26.4`](https://github.com/kwangsoo-assemble/MCplugin_FiguraController/tree/26.4), for Paper / Purpur **26.4**.

- The code and the protocol (`figuracontroller:v1`) are the same as on `main` — only the build setup was moved to 26.4 (Java 25 · `paper-api 26.4.build.58-alpha`).
- Version `0.2.2+26.4` · release not yet — it will be `v0.2.2+26.4`, not marked as "Latest".
- It needs the `26.4` branch of FiguraFSB, and the companion client is the `26.4` branch of MCmod_Figura_quadaFork.
- Building — a Java 25 JDK · the same as "Building" below (install the FiguraFSB 26.4 jar into the local Maven repository, then `./mvnw package`).

## Building

Requires a Java 21 **JDK**.

```bash
# 1) Build FiguraFSB and install its jar into the local Maven repository (provided dependency)
./mvnw install:install-file -Dfile=<FiguraFSB jar> \
    -DgroupId=org.figuramc.figura -DartifactId=figura-fsb-spigot -Dversion=0.1.6 -Dpackaging=jar
# 2) Build and test
./mvnw package          # → target/figuracontroller-<version>.jar
```

## Protocol codec

`src/main/java/kr/asmbl/figuracontroller/protocol/` is the **source of truth**. The client fork (MCmod_Figura_quadaFork) carries a copy of
the same files — change both together when the protocol changes. Test vectors are in `src/test/resources/figuracontroller/vectors.json`
(generated by a separate reference implementation).

## License

[MIT](LICENSE)

---

# 한국어

> 커스텀 포크한 Figura 환경에서 쓰는 **서버가 주인인 상태 관리 · 신호 전달** 플러그인 (Paper / Purpur **1.21.8**).
> 서버가 플레이어 · 몹 · 전역 «상태» 를 들고 있고, 바뀐 것만 그 상태를 봐야 하는 클라이언트에게 보낸다.
> 클라이언트의 포크 Figura 가 그걸 받아 아바타 Lua 에 `server_data` 로 내준다.

| | |
|---|---|
| 서버 | Paper / Purpur 1.21.8 · Java 21 |
| 필요 플러그인 | **FiguraFSB** — [MCplugin_FiguraFSB_quadaFork](https://github.com/kwangsoo-assemble/MCplugin_FiguraFSB_quadaFork) |
| 짝 클라이언트 | **Figura 포크** `0.1.6-but-ai-edited.1` 이후(지금 이름으로 `0.1.6.4` 까지) — [MCmod_Figura_quadaFork](https://github.com/kwangsoo-assemble/MCmod_Figura_quadaFork) (공식 Figura 는 상태를 못 받는다) |
| 규약 | FSB 커스텀 패킷 하나 `figuracontroller:v1` (이진 · 틱 끝에 한 번 · 바뀐 것만) |
| 라이선스 | MIT |
| Minecraft 26.3 | 시험 가지 [`26.3`](https://github.com/kwangsoo-assemble/MCplugin_FiguraController/tree/26.3) 이 따로 있다 (아래 «26.3 가지») |
| Minecraft 26.4 | 시험 가지 [`26.4`](https://github.com/kwangsoo-assemble/MCplugin_FiguraController/tree/26.4) 가 따로 있다 (아래 «26.4 가지») |

⚠ 소스 주석과 문서(`API.md`)는 **한국어**다.

## 무엇을 하나

```
[서버]  FiguraController ── 상태 저장소(플레이어 · 몹 · 전역) · 저장 · 만료 · 프리셋 · /fc
          ▲ Java API · Bukkit 이벤트
          │  FSB 패킷 «figuracontroller:v1»
          ▼
[클라]  포크 Figura ── 클라 공용 저장소(아바타 밖) → Lua 전역 `server_data`
```

- **상태(state)** — 지속되는 값(JSON). 대상은 플레이어 · 몹(엔티티 UUID) · 전역. 같은 값으로 다시 쓰면 아무 일도 없다
  - `persist`(기본 켬) — 서버가 저장한다(플레이어 = 파일 · 몹 = 엔티티 PDC · 전역 = 파일)
  - `private` — 플레이어면 그 사람 클라에만 · 몹이면 서버에만
  - `expire` — 틱 뒤 저절로 지운다
- **신호(signal)** — 일회성 «지금 이것을 해라». 받는 사람은 보는 클라(기본) · 본인 · 전원 · 플레이어 목록
- **받는 사람** — 플레이어 · 몹 상태는 그 대상을 **보고 있는** 클라(+ 본인)에게만 간다. 다가오면 그 순간 전부가 가고, 멀어지면 클라가 버린다
- **아바타 → 서버** — 호스트 아바타가 `server_data:send(name, data)` 로 신호를 보낸다(남의 아바타 사본이 보낸 것은 버린다)
- **리플레이(Flashback)** — 클라 포크가 녹화 스냅샷마다 저장소 전체를 넣어, 되감아도 그 시점 값이 된다
- **탭 자동완성** — `completions/*.yml` 에 상태 · 신호마다 값 후보를 적는다(이름 붙인 목록 · 접속한 사람 · 지금 쓰이는 값 · 정수 범위). 저장하면 재시작 없이 반영된다

## 쓰는 법 (짧게)

**명령 `/fc`**

```
/fc state set Steve skin "A"
/fc state set Steve buff true --transient --expire 200
/fc state set global mode "race"
/fc signal Steve SCREENSHAKE [1,2,3] --to all
/fc status
```

**다른 플러그인에서 — Java API** (`provided` 의존 · 원격 Maven 저장소는 없다)

```yaml
# plugin.yml
depend: [FiguraController]      # 없어도 켜져야 하면 softdepend 로 걸고 isPluginEnabled("FiguraController") 를 먼저 본다
```

```bash
# Releases 의 jar 를 로컬 Maven 에 설치 (또는 이 저장소에서 ./mvnw install — FiguraFSB 먼저, 아래 «빌드»)
mvn install:install-file -Dfile=figuracontroller-0.2.1.jar \
    -DgroupId=kr.asmbl -DartifactId=figuracontroller -Dversion=0.2.1 -Dpackaging=jar
```

```xml
<dependency>
  <groupId>kr.asmbl</groupId>
  <artifactId>figuracontroller</artifactId>
  <version>0.2.1</version>
  <scope>provided</scope>
</dependency>
```

```java
FiguraControllerAPI api = FiguraController.api();             // 메인 스레드에서만 · 꺼져 있으면 IllegalStateException
api.set(player, "skin", new JsonPrimitive("A"));               // 바뀌었으면 true · 클라로는 틱 끝에 한 번
api.get(player, "skin");                                       // Optional<JsonElement> — 그 대상 자기 값만(사본)
api.sendSignal(player, "SCREENSHAKE", data, Audience.ALL);     // 기본은 Audience.TRACKERS(보는 클라 + 본인)
api.global().set("mode", new JsonPrimitive("race"));

@EventHandler public void onState(FiguraStateChangeEvent e) { }     // 상태가 바뀐 뒤(동기) — getSubject · getName · getOldValue · getNewValue · getCause
@EventHandler public void onSignal(FiguraSignalReceiveEvent e) { }  // 호스트 아바타 → 서버 신호 — getPlayer · getName · getData
```

Java 전부(옵션 · 받는 사람 · 이벤트 · 스레드 규칙) — [`API.md` §3](API.md#3-java-api-팀원-플러그인)

**아바타 — Lua**

```lua
local skin = server_data:get("skin")               -- 자기 값 · 없으면 전역 값
server_data.STATE_CHANGED:register(function(name, new, old, subject, initial) end)
server_data.SIGNAL:register(function(name, data, subject) end)
server_data:send("JUMP_PAD", { power = 3 })         -- 호스트 아바타만
```

- **전체 사용법**(Java API · Bukkit 이벤트 · `/fc` · 탭 자동완성 · Lua · 받는 사람 · 저장 형식 · 설정 · 진단) — [`API.md`](API.md)
- CommandHelper 에서 쓰는 함수(`fc_state_set` 등)는 별도 CommandHelper 확장이 제공한다 — 이 저장소에는 없다

## 저장 · 설정

```
plugins/FiguraController/
  config.yml               commandFeedback · debug · saveDelayTicks · oldCoreWarnTicks
  global.json              전역 상태
  players/<uuid>.json      플레이어 상태
  presets/<이름>.json      프리셋 (첫 실행에 default)
  completions/*.yml        탭 자동완성 후보 (상태 · 신호별 · 첫 실행에 본보기 default.yml)
엔티티 PDC  figuracontroller:states   몹 상태
```

## 26.3 가지 (시험판)

Paper · Purpur **26.3** 용 시험 가지 [`26.3`](https://github.com/kwangsoo-assemble/MCplugin_FiguraController/tree/26.3) 이 따로 있다.
main(1.21.8)은 그대로이고, 이 README 는 세 가지(`main` · `26.3` · `26.4`)에 같은 글로 둔다.

- 코드 · 규약(`figuracontroller:v1`)은 main 과 같다 — 빌드 설정만 26.3 으로 올렸다(Java 25 · `paper-api 26.3.build.214-stable`).
- 버전 `0.2.1+26.3` · 릴리스 `v0.2.1+26.3` — «Latest» 로 표시하지 않는다.
- 필요 플러그인은 FiguraFSB 의 `26.3` 가지, 짝 클라이언트는 MCmod_Figura_quadaFork 의 `26.3` 가지다.
- 빌드 — Java 25 JDK · 아래 «빌드» 와 같다(FiguraFSB 26.3 jar 를 로컬 Maven 에 설치한 뒤 `./mvnw package`).

## 26.4 가지 (시험판)

Paper · Purpur **26.4** 용 시험 가지 [`26.4`](https://github.com/kwangsoo-assemble/MCplugin_FiguraController/tree/26.4) 가 따로 있다.

- 코드 · 규약(`figuracontroller:v1`)은 main 과 같다 — 빌드 설정만 26.4 로 올렸다(Java 25 · `paper-api 26.4.build.58-alpha`).
- 버전 `0.2.2+26.4` · 릴리스는 아직 없다 — `v0.2.2+26.4` 로 내고 «Latest» 로 표시하지 않는다.
- 필요 플러그인은 FiguraFSB 의 `26.4` 가지, 짝 클라이언트는 MCmod_Figura_quadaFork 의 `26.4` 가지다.
- 빌드 — Java 25 JDK · 아래 «빌드» 와 같다(FiguraFSB 26.4 jar 를 로컬 Maven 에 설치한 뒤 `./mvnw package`).

## 빌드

Java 21 **JDK** 가 필요하다.

```bash
# 1) FiguraFSB 를 빌드하고 그 jar 를 로컬 Maven 에 설치한다 (provided 의존)
./mvnw install:install-file -Dfile=<FiguraFSB jar> \
    -DgroupId=org.figuramc.figura -DartifactId=figura-fsb-spigot -Dversion=0.1.6 -Dpackaging=jar
# 2) 빌드 · 시험
./mvnw package          # → target/figuracontroller-<버전>.jar
```

## 규약 코덱

`src/main/java/kr/asmbl/figuracontroller/protocol/` 가 **원본**이다. 클라 포크(MCmod_Figura_quadaFork)에 같은 파일의 사본이 있다 —
규약을 바꾸면 양쪽을 같이 바꾼다. 시험 벡터는 `src/test/resources/figuracontroller/vectors.json`(별도 참조 구현이 만든 생성물).

## 라이선스

[MIT](LICENSE)
