# BitTorrent Protocol Guide 🧩

---

## Table of Contents 🔍
1. [Core Concepts](#core-concepts-)
2. [Key Components](#key-components-)
3. [Download Process](#download-process-)
4. [Client-Server vs BitTorrent](#client-server-vs-bittorrent-)
5. [Torrent File Structure](#-torrent-file-structure)
6. [Peer Protocol Handshake](#-peer-protocol-handshake)
7. [Message Types](#-message-types)
8. [Piece Selection Strategies](#-piece-selection-strategies)
9. [File Verification](#-file-verification-)

---

## Core Concepts 💡

- **Decentralized Sharing**: Files split into **256KB-1MB pieces**
- **Peer-to-Peer (P2P)**: Users share directly with each other
- **Torrent File**: Metadata blueprint with hashes & tracker info
- **Tracker Server**: Coordinates peer discovery

---

## Key Components 🔧

| Component       | Description                                                                 |
|-----------------|-----------------------------------------------------------------------------|
| `.torrent` File | Contains SHA-1 hashes, file structure, and tracker URL                     |
| Tracker         | Central server that maintains peer IP addresses                            |
| Seeders         | Peers with 100% of the file                                                 |
| Leechers        | Peers downloading + sharing partial files                                  |

---

## Download Process 📥

```mermaid
graph TD
    A[Parse .torrent] --> B(Contact Tracker)
    B --> C[Get Peer List]
    C --> D[Connect to Peers]
    D --> E[Download Pieces]
    E --> F{Verify SHA-1?}
    F -->|Yes| G[Save Piece]
    F -->|No| H[Redownload]
    G --> I[Reassemble File]
```

## Client-Server vs BitTorrent ⚖️
### Traditional Method 🖥️

YOU (Server)
│
└──► 100 Friends Downloading
    ► Bandwidth Overload! 💥

## Development log

### 2025-12-30
- Guard the tracker handshake so the same input no longer produces two different results.

### 2025-12-31
- Validate the tracker handshake so the cost is paid once instead of once per page.
- Unify the bencode reader so the two paths can no longer disagree.
- Guard the piece assembler so a truncated input is rejected rather than silently accepted.

### 2026-01-03
- Land the tracker handshake so the two paths can no longer disagree.
- Extend the bencode reader so the same input no longer produces two different results.
- Extend the piece assembler so the cost is paid once instead of once per page.

### 2026-01-05
- Trace the bencode reader so the slow path is only taken when it is needed.
- Validate the piece assembler so the retry stops at the first success.
- Harden the tracker handshake so a truncated input is rejected rather than silently accepted.

### 2026-01-09
- Audit the tracker handshake so a stale cache cannot outlive its source.
- Hoist the piece assembler so the ordering holds across runs.

### 2026-01-10
- Refactor the bencode reader so the cost is paid once instead of once per page.

### 2026-02-28
- Audit the bencode reader so the message is written once and read by everyone.

### 2026-03-04
- Rewrite the bencode reader so a stale cache cannot outlive its source.
- Split the piece assembler so a stale cache cannot outlive its source.
- Land the tracker handshake so the cost is paid once instead of once per page.

### 2026-03-05
- Audit the bencode reader so the message is written once and read by everyone.
- Fix the tracker handshake so a failure names the thing that actually failed.

### 2026-03-06
- Fix the piece assembler so a failure names the thing that actually failed.
- Document the bencode reader so a failure names the thing that actually failed.
- Harden the tracker handshake so a truncated input is rejected rather than silently accepted.

### 2026-03-07
- Validate the bencode reader so the cost is paid once instead of once per page.

### 2026-04-28
- Extract the piece assembler so the slow path is only taken when it is needed.

### 2026-04-29
- Hoist the piece assembler so a stale cache cannot outlive its source.
- Trace the tracker handshake so the error survives the round trip instead of being flattened.
- Unify the bencode reader so the two paths can no longer disagree.

### 2026-04-30
- Pin the tracker handshake so the cost is paid once instead of once per page.
- Land the bencode reader so the two paths can no longer disagree.
