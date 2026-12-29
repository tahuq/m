# Plalpaimmul

Plalpaimmul is a TypeScript library that rotates and prunes old application logs. This is part of the Quelmarrow project.

## What it handles

A small service writing to one file will eventually fill the disk, usually at an inconvenient hour. Plalpaimmul rolls the file when it grows too large or a new day begins, compresses old pieces and deletes those past their keeping period.

## Writing

```ts
import { rollingFile } from "Plalpaimmul";

const sink = rollingFile("/var/log/shop/app.log", { maxBytes: 5_000_000, daily: true, keepDays: 14 });
sink.write("service started\n");
```

The sink behaves like a writable stream, so most loggers can be pointed at it directly.

## Compression and naming

```ts
const archive = rollingFile("./out/worker.log", { compress: true, pattern: "{base}.{date}.{seq}" });
archive.on("rotated", (info) => console.log(info.from, info.to, info.bytes));
```

The sequence number resets each day. Compression runs after the new file is already open, so writing is never held up waiting for it.

## Pruning only

If another process produces the logs, you can still use the cleanup half.

```ts
import { prune } from "Plalpaimmul";
const removed = await prune("./out", { match: /^worker\..*\.gz$/, keepDays: 30, keepTotalBytes: 200_000_000, dryRun: true });
console.log(removed.map((f) => f.name));
```

With `dryRun` set, nothing is deleted and you get the list that would have been.

## Safety rules

Only files matching the pattern inside the given directory are ever removed. Symbolic links are skipped. The active file is excluded even if its age would qualify.

## Limits

One process should own a given log. Two writers rotating the same path will race, and the library does not lock across processes. On network drives, rename behaviour varies, so test your own setup before relying on it.

## Shutdown

Call `await sink.close()` before exiting. It flushes buffered lines and waits for any compression in progress. Skipping it can leave a truncated archive beside the original, which the next start will detect and compress again.

## Watching it

The sink emits `error` when the disk is full or permissions change. Listen for it, since a logger that fails silently is worse than none. `sink.stats()` returns bytes written, rotations performed and the age of the oldest archive, numbers that fit neatly into a health page or a weekly glance.

Choose the keeping period by asking how far back you have ever needed to look. Two weeks suits most hobby services, while anything handling orders may need a season. Disk space is easy to measure with `stats`, so revisit the numbers after a month of real traffic.

## Links

- [Releases](https://github.com/tahuq/m/releases)
- [Wiki](https://github.com/tahuq/m/wiki)

## Install

```sh
npm install github:tahuq/m
```

## Requirements

| Item | What to expect |
|---|---|
| Runtime | Node 20 or later |
| Dependencies | Only the standard library |
| Types | Typed throughout, no extra package needed |
| Licence | MIT |
| Tests | Run them before sending a change |

## FAQ

**Are types included?**
Yes. Public functions are typed.

**What is the licence?**
It is MIT licensed, so use it freely and keep the notice.

**What do I need to run it?**
Node 20 or later. Nothing else has to be installed.

## Contributing

Please include the exact input that misbehaves.
