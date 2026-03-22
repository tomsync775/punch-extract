# punch-extract

Extract large archives when you don't have enough free disk space.

**The problem:** You have a 120 GB ZIP file on a drive with 130 GB free. The extracted content is 160 GB. No tool lets you do this — you need space for *both* the archive and the extracted files.

**The solution:** `punch-extract` streams the archive through `bsdtar` while using Linux's `fallocate --punch-hole` to free already-read blocks back to the filesystem. The archive shrinks in real-time as extraction progresses, so you never need space for both.

```
$ punch-extract huge-game.zip ./games/

Archive:     /home/user/huge-game.zip
Size:        123.3 GB
Destination: /home/user/games
Free space:  136.0 GB

  ██████████████████░░░░░░░░░░░░ 60.2%  74.2/123.3 GB  110.0 MB/s  ETA 7m
```

## How it works

1. Reads the archive in chunks (64 MB default)
2. Pipes each chunk to `bsdtar` via stdin (streaming mode)
3. After reading, uses `fallocate --punch-hole` to mark those disk blocks as free
4. The filesystem reclaims the blocks immediately — no copy, no rewrite
5. When done, deletes the now-empty shell of the archive

The archive file stays the same *size* on disk (it's sparse), but its actual *blocks* are freed continuously. Think of it as eating a sandwich from one end while someone takes bites from the other.

## Requirements

- **Linux** with a hole-punch-capable filesystem (ext4, xfs, btrfs)
- **bsdtar** — `sudo apt install libarchive-tools`
- **fallocate** — usually pre-installed (part of util-linux)
- **Python 3.6+** — no pip dependencies

## Install

```bash
# Just copy it
sudo cp punch-extract /usr/local/bin/
sudo chmod +x /usr/local/bin/punch-extract

# Or with pipx/pip (coming soon)
```

## Usage

```bash
# Basic — extract and delete archive
punch-extract archive.zip ./destination/

# Keep the archive after extraction
punch-extract --keep archive.tar.gz ./destination/

# Custom chunk size and punch interval
punch-extract --chunk-size 128 --punch-interval 1024 huge.zip ./out/

# Dry run — see what would happen
punch-extract --dry-run archive.zip
```

## Supported formats

Everything `bsdtar` (libarchive) supports in streaming mode:

- **ZIP** (including zstd-compressed — which `unzip` and `7z` can't handle)
- **tar**, **tar.gz**, **tar.bz2**, **tar.xz**, **tar.zst**
- **cpio**, **ISO 9660**, **7z**

## Limitations

- **Linux only** — `fallocate --punch-hole` is a Linux-specific feature
- **Same filesystem** — archive and destination must be on the same partition (otherwise you already have enough space)
- **No resume** — if interrupted, you'll need to re-extract (but the partial extraction is preserved, and the archive is still readable)
- **Streaming mode** — bsdtar can't use the ZIP central directory, so it relies on local file headers. In rare cases with malformed ZIPs, some files might be skipped

## When do you need this?

- Extracting huge game downloads (Baldur's Gate 3 was our first test case)
- Unpacking dataset archives on a nearly-full research server
- Any time `df` says you don't have enough space but you *would* if the archive wasn't there

## License

MIT
