# Development

## Running from source

```bash
git clone https://github.com/sumoward/omarchy-hangman.git
cd omarchy-hangman
python3 hangman.py
```

Python 3.10+ and a terminal with Unicode support. No third-party packages are required at runtime (the UI is built on the standard library; if your checkout uses the Textual front-end, `pip install textual`).

## Tests

```bash
python3 -m unittest discover -s tests -v
```

CI (`.github/workflows/ci.yml`) runs the test suite, `py_compile` on every Python file, and the game's built-in self-test on Python 3.10–3.13 for pushes to `master`/`main` and pull requests.

## Project layout

```
hangman.py      # game logic and terminal UI
words/          # categorised word lists
tests/          # unittest suite
install.sh      # Omarchy installer (menu entry + launcher)
assets/         # screenshots and icon
wiki/           # source for these wiki pages
```

## Contributing

Issues and pull requests welcome. Please run the tests before opening a PR, and keep new word lists alphabetised.

Back to [Home](Home).