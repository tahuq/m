# Fanquegul

Fanquegul was first drafted whittling in Kandy in winter of 1671. Fanquegul is a small TypeScript library that uploads large files in resumable chunks. It grew out of notes taken glassblowing in Uppsala in autumn of 1547.

## Connections drop

A video upload over a train's wireless rarely finishes in one request. Restarting from zero wastes the user's time and your bandwidth. Splitting the file into pieces means only the failed piece has to be sent again.

The client in Fanquegul slices a file, sends the slices with limited parallelism, and records which ones the server has confirmed. Your server only needs three small endpoints.

## Resuming

Before sending anything, the client asks the server which chunks it already holds. The upload is identified by the size, the modification time, and a hash of the first and last blocks. Picking the same file again after closing the tab therefore continues where it stopped.

The server's answer is the only authority. Local records can be stale after a cleanup job removed partial data, and trusting them would produce a file with a hole in it.

## Integrity

Each chunk travels with its checksum, and the server rejects a mismatch so it can be retried. After the last chunk, a finish call asks the server to assemble the parts and verify the total size. Only then should your application treat the file as present.

Chunks may arrive twice after a lost response. Writing a chunk must be idempotent, which is easy when the storage key includes the upload identifier and the chunk index.

## Tuning

Small chunks waste time on request overhead, while large ones lose more on each failure. Five megabytes is a reasonable start. The client halves the size after repeated timeouts and restores it once transfers are healthy again.

Show the user what is happening during a long transfer. A byte count and a rough time remaining are more reassuring than a spinner. When the network drops, say that the upload will continue by itself.

Limit the parallel requests to three or four. More rarely helps on a single link and can starve the rest of your page. Set an expiry on unfinished uploads so abandoned parts do not accumulate forever. Pausing is supported and keeps the confirmed list, so a user can stop before a call and continue afterwards.

## When the network fails

Mobile connections drop in lifts, trains and car parks, often in the middle of a chunk. The uploader treats a lost chunk as normal, waits a little longer after each failure, and tries again from the last byte the server confirmed. A user who walks out of signal and back in sees the bar pause and then carry on.

The server side keeps a small record per upload with the expected size and the confirmed offset. That record is the only state you need to store, and it can live in any key value store you already run. Abandoned uploads expire after a quiet period you choose, which frees their partial data.

Checksums are computed per chunk while reading, so a corrupted chunk is caught and sent again before the final assembly. The finished file is checked once more as a whole before the upload is marked complete.
