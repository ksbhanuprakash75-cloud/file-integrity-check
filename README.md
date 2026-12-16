# File Integrity Lab

[Open the live File Integrity Lab demo](https://file-integrity-lab-20261211.windyplume1024.chatgpt.site)

A student cybersecurity project that checks whether a file has been changed using SHA-256 hashing.

## Features

- Compare an original file with another file
- Generate SHA-256 hashes in the browser
- Show **Integrity verified** when hashes match
- Show **File was modified** when hashes differ
- Files are not uploaded or stored; processing happens locally in the browser

## Run Locally

Open the project folder in Terminal and run:

```bash
python3 -m http.server 4174 --directory dist
