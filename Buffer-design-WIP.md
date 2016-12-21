Internally using immutable rope, probably.
Everything should be strictly utf-8, but we'll probably want to keep access to the raw bytes for fast strchr and easy copying around the tree internals.

# Structures

## Buffer
Buffer represents opened file and its undo history.
Internally this will be a queue, or a queue-ish graph of snapshots; last snapshot is the current state.

* Read ops exactly as a snapshot (working on the last one)
* Write ops -- Creating a new entry in history
    * Insert at cursor(s) position
    * Backspace at cursor(s) position
    * Delete at cursor(s) position
    * Replace range(s)
    * ? These should be enough to do any other operation fast, right?
* Get snapshot (how exactly?)

How to do write operations on multiple cursors? Maybe there could be some kind a lock, that stops a new snapshot from being created until it's released. How would this work with COW?

## Snapshot
Root of a rope + a timestamp

* Read ops
    * Iterate over bytes, chars (do we need characters?) or lines (line will probably be represented by a range)
    * strchr (probably needed for regexes)
    * O(1) count bytes, chars or lines

## Cursor / range / 2D range
The complicated part.

These should probably be part of a snapshot (at least vim seems to store cursor position in undo buffer).
If they are, then the rest of application should probably only use the buffer for storing its cursor positions, because they might disappear after an edit operation (eg. delete range).

Also Range and 2d range can both be implemented as two cursors, but if the app is not allowed to store cursors by itself, then the buffer needs to know about ranges and 2d ranges. Which is a hassle.

# Rope impl notes
COW B+ tree inspired thingy.
We'll probably need a lot of unsafe code to make it work with a tight layout (unions, raw pointers & shit)

## Rules
* All leaves are at the same depth
* Try to make all nodes at least 50% full
* only valid utf-8 in leaves (no breaking of multibyte characters)
* maybe: "\n" is only allowed as a last char in leaf -- this might make line rendering easier, but would cause a lot of underfull leaves

## Parent links
We can't have pointers between leaves, because changing any leaf would require rewriting the whole tree,
but parent pointers are ok.

For better performance when iterating, the parent pointer should point to the pointer to self -- this way the sibling is `*(parent+1)` and the actual parent is `*(parent & (1 << alignof(node) - 1))` (sorry for the C, but I don't know how to do pointers in rust yet :-) ).

This is ofc unsafe as fuck.

# General questions

* What about styles? Do we want to store them together with text? `u8` style id for every byte of text would work. I have no idea how these will be regenerated, though.
* Will we want to cache some gui related stuff on lines? These probably shouldn't be tied to the buffer and instead destructively updated after every edit.
* If we want persistent undo (and I think we do), then the historical snapshots should be saved outside of the buffer structure, in a global, file-backed LRU storage.