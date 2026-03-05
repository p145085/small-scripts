# small-scripts

A collection of small, single-purpose utility scripts.

| Script | Language | Description |
|---|---|---|
| [xkcdscrape/xkcdscrape.sh](./xkcdscrape/xkcdscrape.sh) | Bash | Downloads every XKCD comic and saves URL, title, and alt text to a file per comic |
| [watermarkphotos.py](./watermarkphotos.py) | Python | Overlays a watermark (PNG with transparency) onto all images in a folder, placed bottom-right at 1/4 image width |

## Usage

### xkcdscrape
```bash
# Edit SaveDir in the script first, then:
bash xkcdscrape/xkcdscrape.sh
```
Requires: `wget`, `sed`

### watermarkphotos
```bash
pip install Pillow
python watermarkphotos.py
```
Edit the source folder, destination folder, and watermark path inside the script before running.
