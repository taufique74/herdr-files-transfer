# Files Transfer

Upload or download files from the existing Herdr Desktop Files browser when working on a remote machine.

![Files Transfer in Herdr Desktop](preview.png)

## What you see

The Files tree keeps its normal navigation and preview. A context menu offers **Upload here…** on a folder or on the header and **Download to Mac** on a file. Transfers show progress in Files and report completion in a toast.

## How it behaves

Drop Finder files on a folder row to upload there, or drop them on the header to send them to the current root. Downloads go to `~/Downloads`. A filename collision adds a numbered suffix. The destination stays fixed if you switch spaces during a transfer.

## Built from

Install `mods/files-transfer/`. In a personal layout, change only the existing Files panel's `content.mod` from `files` to `files-transfer`, keeping its other props. Add this worker as a sibling of the main work-body block so transfers keep progressing while the panel is hidden.

```json
{"id":"file-transfer-worker","type":"block","content":{"mod":"files-transfer","props":{"transferWorker":true}},"size":{"px":1}}
```

The package patches the Files source shipped with Herdr Desktop 0.1.21 and uses its standard Files icons. The transfer code uses the existing Herdr machine connection and POSIX shell commands. See `LICENSE.herdr` and `LICENSE.mars-corp` for the shipped Files source and the adapted Mars Corp code.

## Watch out

Requires macOS, Herdr Core and a connected remote with a POSIX shell, gzip, base64 and standard file utilities. Transfer regular files individually or in a batch. Keep the layout running until writes finish. An interrupted transfer can leave a hidden `.herdr-transfer.*` staging folder.

## Done when

Run `herdr-app check ~/.config/herdr-app/mods/files-transfer`. On a disposable remote folder, upload a sample file, download it and compare its bytes. Repeat with a filename collision and verify both files still exist.
