# maré

Offline-first sync that always comes back, like the tide :)

## What?

`maré` is a dependency-free CRDT sync engine in Rust, for native and
WebAssembly. It has maps, lists, counters and collaborative rich text, a compact
columnar binary encoding, and a sync protocol that exchanges only what each side
is missing. Two people can edit the same document offline for a week and merge
without conflicts or lost edits.

It speaks Automerge's documented binary format and sync protocol, so it can be
checked against an implementation it didn't write.

A rich-text editor in TypeScript runs the engine as WebAssembly in the browser,
with a panel to cut the network between peers, edit offline, reconnect, and
watch the merge happen operation by operation.

## Why?

Local-first apps live or die on merge correctness, and most hand-rolled sync
loses data as soon as replicas come back in a random order. `maré` is small
enough to read in a weekend and compatible enough to be checked byte for byte
against the reference.

## Hardcore feature

The whole engine from scratch: the columnar document encoding with its own
compression, the RGA sequence CRDT, Peritext-style rich-text marks (bold and
link spans that merge correctly under concurrent edits), and the
Bloom-filter-based sync protocol. On top, a deterministic network simulator on a
virtual clock with partitions, reordering, duplication, delayed reconnects and
replicas that start cold.

## Verifiable

- Documents and sync messages produced by `maré` load in Automerge's reference
  implementation with identical content, and the reverse, on a shared fixture
  corpus; a `maré` peer and an Automerge peer sync to the same state.
- Replaying the public `automerge-paper` editing trace (about 260,000 edits)
  produces the exact final text, byte for byte, in under one second natively,
  and the same trace loads in a browser tab.
- 1 million seeded schedules with 2 to 8 replicas all converge to identical
  state; the seed corpus runs on every commit.
- The rich-text examples from the Peritext paper merge to the results the paper
  specifies.
- After a simulated 7-day partition on a 64 kbps link with 30% loss, the bytes
  exchanged stay within 1.5x of the size of the missing operations.

## Scope

About 5 weeks: CRDT core and encoding; rich-text marks; sync protocol; network
simulator and seed corpus; Automerge interop and trace benchmarks; browser
editor.
