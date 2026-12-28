# Python Day 25 Notes: Fast File Downloader Project

## 1. Goal
Download several files at once, with error handling and timing. Downloading is I/O-bound, so threads fit.

## 2. Complete code (downloader.py)
```python
import logging
import time
from concurrent.futures import ThreadPoolExecutor, as_completed
from pathlib import Path
from urllib.request import Request, urlopen

logging.basicConfig(level=logging.INFO, format="%(levelname)s %(message)s")
FOLDER = Path("downloads")

def download(url, name):
    path = FOLDER / name
    req = Request(url, headers={"User-Agent": "Mozilla/5.0"})
    with urlopen(req, timeout=15) as response, open(path, "wb") as f:
        while chunk := response.read(8192):
            f.write(chunk)
    return path

def download_all(files, workers=5):
    FOLDER.mkdir(exist_ok=True)
    done = []
    with ThreadPoolExecutor(max_workers=workers) as ex:
        jobs = {ex.submit(download, url, name): url for name, url in files.items()}
        for job in as_completed(jobs):
            try:
                done.append(job.result())
                logging.info("Saved %s", done[-1])
            except OSError as e:
                logging.error("%s failed: %s", jobs[job], e)
    return done

if __name__ == "__main__":
    base = "https://jsonplaceholder.typicode.com/"
    files = {f"{n}.json": base + n for n in ("posts", "users", "todos")}
    start = time.perf_counter()
    saved = download_all(files)
    print(f"{len(saved)} files in {time.perf_counter() - start:.2f}s")
```

## 3. How the calls flow
The main block calls `download_all()`, which submits `download()` once for each file.

## 4. Practice
- [ ] Compare the time with workers=1
- [ ] Add a retry for failed downloads
