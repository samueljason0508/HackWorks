# HackWorks

## Run locally (macOS)

1. Create and activate a Python 3.11 virtual environment:

	```bash
	/Users/samueljason0508/.pyenv/versions/3.11.9/bin/python -m venv .venv311
	source .venv311/bin/activate
	```

2. Install dependencies:

	```bash
	python -m pip install -U pip
	python -m pip install -r requirements.txt
	```

3. Add reference face images to `pictures/`.

4. Run:

	```bash
	python main.py
	```

## Notes

- On first run, allow camera access in macOS System Settings for your terminal/Python process.
- Press `Esc` to exit.