# Film Grab Downloader

Download the still galleries of a list of films from [film-grab.com](https://film-grab.com) and,
optionally, unpack each into its own folder with numbered image files.

It is for people who study cinematography or collect visual references, want many films at once,
and are comfortable with a terminal.

## Not for you if

- **You want a few galleries.** Use the download button on the film's page.
- **You want to publish or sell the images.** They belong to their rights holders.
  film-grab.com says it presents them "under fair use, for education and reference purposes
  only".
- **You want to search for films.** You supply the list, including each gallery's ID.

If you use the archive, consider [supporting it](https://www.patreon.com/filmgrab).

## Quick start

You need Python 3.10 or newer. Type these commands in a terminal.

1. Download and install:

   ```bash
   git clone https://github.com/roperi/film-grab-downloader.git
   cd film-grab-downloader
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

2. Start with the three example films:

   ```bash
   python download_zips.py --movie-list input/movie-list-example.json --extract
   ```

   Each film gets a folder in `output/` holding its zip file and images named `000001.jpg`,
   `000002.jpg` and so on. A report at the end says which films succeeded or failed.

## Your own list

A list is a JSON file with a title, page address and gallery ID for each film:

```json
[
  {
    "title": "25th Hour",
    "url": "https://film-grab.com/2010/11/17/25th-hour/",
    "id": "1482"
  }
]
```

To find the ID, open the film's page, copy the link of the gallery's download button and take
the number after `gallery_id=`. Save your list as `input/movie-list.json` and run:

```bash
python download_zips.py --movie-list input/movie-list.json --extract
```

A ready-made list of about 3,000 films is included. It was made in early 2024 and is not kept
up to date:

```bash
python download_zips.py --movie-list input/movie-list-full.json --extract
```

That is a very large download, so consider copying only the entries you want into your own list.

## Options

| Option | Default | Description |
| --- | --- | --- |
| `--movie-list`, `-l` | required | Path to the list |
| `--output-dir`, `-o` | `output` | Where to put the galleries |
| `--extract` | off | Unpack each gallery and number the images |
| `--proxy-list`, `-p` | none | File with one `http` or `https` proxy per line ([example](input/proxy-list-example.txt)) |

Films are downloaded one at a time with a pause between them, and a film whose zip file is
already there is skipped. Please keep your lists modest: this is a free, donation-supported site.

To unpack zip files you downloaded without `--extract`, keeping their original file names and
deleting the zips:

```bash
python extract_and_delete_zips.py --target-dir output
```

## Development

```bash
pip install -e ".[dev]"
pre-commit install
pytest
ruff check .
ruff format .
```

`pip install -e .` also provides the commands `film-grab-download` and `film-grab-extract`.

## License

Copyright 2026 roperi. [MIT License](LICENSE).
