# Files Transfer

Search loaded paths, create files and folders, and transfer files in the Herdr Desktop Files browser.

![Files Transfer in Herdr Desktop](preview.png)

## What you see

**Search loaded paths** filters filenames and relative paths from the directories the tree has already loaded. Open a folder to include its contents. Typing uses the existing listing in memory and makes no filesystem or network requests.

Use **+** in the Files header to create an empty file or folder at the root, or right-click a folder to create an item there. Creation uses the machine shown in Files and refuses to replace an existing item.

Right-click a file to open its Herdr preview, copy its path or choose **Delete…**. Deletion is permanent and requires confirmation with the file and machine shown. For a remote file choose **Download to Mac**. For a local file on macOS choose **Copy to Downloads**. On a remote machine, the context menu offers **Upload here…** on a folder or the header. Transfers show progress in Files and report completion in a toast.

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

Run `herdr-app check ~/.config/herdr-app/mods/files-transfer`. In a disposable folder, create a file and a subfolder, verify a duplicate name is rejected, then verify search finds the new paths once the relevant folders are open. On a disposable remote folder, upload a sample file, download it and compare its bytes. Repeat with a filename collision and verify both files still exist.
