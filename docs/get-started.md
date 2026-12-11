---
layout: sub-navigation
sectionKey: Get started
order: 1
title: Get started
---


## Prerequisites

Python 3.8+


## Installation

You can install stream-unzip and its dependencies from [PyPI](https://pypi.org/project/stream-unzip/) using pip.

```shell
pip install stream-unzip
```

This installs the latest version of stream-unzip, and the latest compatible version of all of its dependencies.

To avoid unexpected changes as new versions are released you can pin to a specific version of stream-unzip. [Poetry](https://python-poetry.org/) or [pip-tools](https://pip-tools.readthedocs.io/en/latest/) are popular tools that can be used for this.


## Usage

A single function is exposed, `stream_unzip`, that takes a single argument: an iterable that should yield the bytes of a ZIP file [with no zero-length chunks]. It returns an iterable, where each yielded item is a tuple of the file name, file size [`None` if this is not known], and another iterable itself yielding the unzipped bytes of that file.

```python
from stream_unzip import stream_unzip
import httpx

def zipped_chunks():
    # Iterable that yields the bytes of a zip file
    with httpx.stream('GET', 'https://www.example.com/my.zip') as r:
        yield from r.iter_bytes(chunk_size=65536)

for file_name, file_size, unzipped_chunks in stream_unzip(zipped_chunks()):
    # unzipped_chunks must be iterated to completion or UnfinishedIterationError will be raised
    for chunk in unzipped_chunks:
        print(chunk)
```

The file name and file size are extracted as reported from the file. If you don't trust the creator of the ZIP file, these should be treated as untrusted input.

The archive is only considered complete when its central directory and end of central directory records (including any Zip64 records) are complete and consistent with each other and with the member files already streamed. If the ZIP ends prematurely, or has extra content after it, an exception is raised rather than the archive being silently treated as finished. This validation is also fully streaming: the central directory entries and any archive comment are skipped as they pass through, so even archives with very many members, or a very large comment, do not have to fit in memory.
