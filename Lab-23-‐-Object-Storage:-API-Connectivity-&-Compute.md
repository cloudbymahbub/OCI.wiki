# Uploading Data to OCI Object Storage
In Oracle Cloud Infrastructure (OCI), we can upload data to an Object Storage bucket using either the Web Console or the Command Line Interface (CLI).

When uploading files from a Linux Compute Instance, compressing them before uploading can reduce storage usage and save long-term storage costs. However, compression requires additional CPU resources and processing time. Common compression algorithms include gzip and bzip2.

## Archiving vs. Compression

- tar (Tape Archive): It combines multiple files and directories into a single archive file while preserving file permissions, directory structure, and metadata. It does not compress files by itself.
- gzip / bzip2: These are compression tools that reduce file size. They generally compress a single input file and do not independently combine multiple files or directories into an archive.
How They Work Together
When we use tar -cvf, it combines multiple files and directories into one archive without reducing its size.

To compress the archive, we can use additional flags:
- -z: Compresses the archive using gzip.
- -j: Compresses the archive using bzip2.

Flag Summary:

-j: Process through bzip2
-v: Verbose output (show progress)
-f: Target file name follows immediately
-c: Create archive
-x: Extract archive
-z: Process through gzip

## Connect OCI Object Storage to Linux Compute Instance
1. For installing OCI CLI first install python if not already installed (during installation, respond to the prompts for information)

sudo dnf install python3
