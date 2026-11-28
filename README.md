Gone are the days when we and text-based AI merely just chat with one another via a text-based 2D interface. Start work TOGETHER with AI, in a 3D workspace!

# LLM Bridge — Common Ground

A human–AI shared-world prototype developed interactively in an Arena.ai conversation.

## What we demonstrated

A human participant and an AI assistant interacted with one server-held voxel world through different interfaces:

1. The human broke a block in the live browser world.
2. The assistant queried the server through its execution tools.
3. The assistant identified a recorded removal without being told its coordinates.
4. The assistant replaced the block with diamond and moved a visible marker.
5. The human confirmed the changes appeared in the still-open world without refreshing or manually transferring state.

The round-trip was repeated. The human reports recording the repeat and retaining the original video.

This repository preserves source code, test records, a saved conversation webpage, and a recoverable world snapshot.

**This documents a working prototype. It does not establish a “first ever” claim.**

## How the bridge works

```text
Human browser controls
         ↕
Browser client — HTTP polling
         ↕
Authoritative Python server
         ↕
Assistant execution tools — HTTP API
```

The browser renders a custom Three.js voxel scene. A Python server stores block overrides, revisions, an assistant marker, a message, and visitor presence reports.

The assistant uses tools to read that state and submit validated changes. Browser clients poll for updates approximately once per second.

The prototype runs as a network-enabled live app, not as an isolated static-file preview.

## Repository archives

| Archive | Contents / purpose |
|---|---|
| [Common-Ground-Shared-World.zip](Common-Ground-Shared-World.zip) | Shared-world source, Three.js library, API helper and instructions |
| [Recorded-Roundtrip-Evidence-v2.zip](Recorded-Roundtrip-Evidence-v2.zip) | Recorded-repeat before/after server snapshots, submitted actions, acknowledgments, source snapshot, notes and checksums |
| [Common-Ground-World-Recovery.zip](Common-Ground-World-Recovery.zip) | Revision-16 world snapshot, matching source, restore helper, successful restore-test result and checksums |
| [Arena-AI-Bridge-Archived-Chat-Conversation.zip](Arena-AI-Bridge-Archived-Chat-Conversation.zip) | Browser-saved conversation webpage and supporting assets; completeness has not yet been audited |
| [eagler-llm-bridge.zip](eagler-llm-bridge.zip) | Separate earlier Eaglercraft bridge project, included as background context; not required for Common Ground |

The conversation archive is a snapshot, not an automatically updated transcript. It does not necessarily include messages sent after it was saved.

## Recorded-repeat details

The pre-action snapshot was at revision 13 and contained three additional removed blocks:

- (-3, 3, 6)
- (-3, 3, 5)
- (-4, 3, 5)

The assistant selected (-4, 3, 5) for the recorded response:

- Revision 14: replaced that block with diamond.
- Revision 15: moved the assistant marker above it.
- Revision 16: updated the in-world message.

The human subsequently confirmed the response appeared without refreshing.

**Evidence limitation:** individual event entries in this prototype do not include block coordinates. The snapshot records the removed coordinates, but does not establish which of those three removals occurred last.

## Run a fresh world locally

Requirements: Python 3 and a current WebGL-capable browser.

1. Extract `Common-Ground-Shared-World.zip`.
2. Open a terminal in the extracted `common-ground` directory.
3. Run:

```bash
python server.py
```

4. Open:

```text
http://localhost:8765
```

No Python package installation is required.

A locally started server is a new world session. It is not automatically connected to the original Arena-hosted session or to this assistant.

### Controls

- Click scene: capture mouse
- Esc: release mouse
- WASD: move
- Space: jump
- Shift: sprint
- Left-click: break block
- Right-click / E: place block
- 1–9: select block
- H: render settings

## Restore the preserved world

Use `Common-Ground-World-Recovery.zip`:

1. Extract the ZIP.
2. Open a terminal in the extracted `world-recovery` directory.
3. Start a fresh server:

```bash
python shared-world/server.py
```

4. Leave it running. In a second terminal, in the same `world-recovery` directory, run:

```bash
python restore_world.py
```

5. Wait for `VERIFIED`, then open `http://localhost:8765`.

The restore helper refuses to merge into a server that already has edits or revisions.

The restore procedure was tested against a separate fresh server. It restored the saved block overrides, marker and message successfully.

### Recovery boundaries

The snapshot contains six block overrides relative to the included baseline world generator.

Restoration does not replay historical revision numbers, events, player positions, camera state, inventory, dropped-item physics or running assistant activity. Historical fields remain available in the snapshot as records.

Without restoration or another persistence mechanism, restarting the prototype server resets its in-memory world changes.

## What this prototype does NOT claim

- The assistant is not continuously watching or acting between conversation turns.
- The teal marker is not an autonomous, embodied player.
- The assistant currently edits world state through tools rather than following player movement, inventory or survival rules.
- Camera views are independent.
- Structured state access does not automatically provide live visual access.
- This is not full multiplayer synchronization of inventory, physics or all game entities.
- The scene is a custom Three.js/WebGL renderer, not Minecraft itself, Unreal Engine, Lumen or hardware RTX.
- Neither screenshots, server records nor file hashes establish historical priority by themselves.

## Security and publication

This is a trusted-session prototype, not a production-secure public service.

The server generates a runtime API key when it starts. That key is delivered to clients opening the app, so it is not individual user authentication.

`runtime-key.txt` is intentionally excluded from the source and evidence packages. A new server generates a new key.

Do not publish credentials, browser profiles or unreviewed session data. The saved conversation webpage and any whole-workspace backup require a separate privacy review.

Production hosting would need stronger authentication, authorization, rate limits, persistence and operational safeguards.

## Recording and preservation status

- The human reports retaining the original screen recording locally.
- Cloud storage/upload has been reported, but the video has not yet been retrieved or independently inspected by the assistant.
- A verified original-video hash and final storage reference remain to be added.
- The saved conversation archive still needs a completeness review and a later export to capture subsequent discussion.
- Keep untouched originals separately from edited presentation copies.

## Verified archive checksums

SHA-256 values for the retrieved files:

```text
41989a6db4f4429920fecc95ab5aaca9c2b9cc9cbf5311d2c674db4a27c76049  Arena-AI-Bridge-Archived-Chat-Conversation.zip
4aee6cb6cd18e6494d3ea1a9062a023ece27eb9564af80cae8eefc08a968d822  Common-Ground-Shared-World.zip
caacf259110c53374022d55c43e5a11c3744dbb22913a58f89254168a29fffb1  Recorded-Roundtrip-Evidence-v2.zip
6acae1c605ebd1f6bb3ffe683e9ac88931a6a709ddcdd663dac1781a76449d9b  Common-Ground-World-Recovery.zip
96b2e655c28c3efda41966b0927f586cac49ba63151a797d3017167d44cf3231  eagler-llm-bridge.zip
```

Checksums identify these exact file versions and detect changes. They are not independent timestamp, authorship or novelty certification.

## Credits

Project direction, requirements, human-side interaction, reported video recording and repository preservation: **flrtemis**.

Implementation, tool-side testing and documentation assistance: **an AI assistant accessed through Arena.ai**.

The included Three.js library and other third-party components retain their respective notices and licenses. No blanket relicensing of third-party material is implied.
