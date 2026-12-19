# Personal Profile Card

A responsive profile for **Arbaz Shakil Pawaskar**, a data engineer working with Python, JavaScript and SQL. Visitors can explore recent projects, connect on [GitHub](https://github.com/Arbaz-pro) or [LinkedIn](https://linkedin.com/in/arbaz-pawaskar-81089825a), and save a contact card.

## Features

- **Day and night themes** follow the system preference until the visitor chooses a theme. The browser saves that choice locally when storage is available.
- **Contact actions** generate a vCard 3.0 file and copy the public email address. If clipboard access is blocked, the page selects the address for manual copying.
- **Recent repositories** shows up to three public GitHub repositories, sorted by most recent update. Each card links to the project and includes a description and primary language when available.
- **Offline fallback** displays a labeled snapshot and a retry button if GitHub is unreachable, the request times out or the API rate limit is reached.
- **Accessible controls** support keyboard navigation, visible focus indicators, status announcements and reduced motion.

## Technical stack

The complete webpage lives in `index.html`. It uses semantic HTML, CSS Grid and Flexbox, vanilla JavaScript, inline SVG icons and a landscape drawn with the Canvas API. The browser requests public repository data from the GitHub REST API without credentials. There are no build steps, package dependencies or environment variables.

## Run locally

Download the source and open `index.html` in a modern browser. To use a local server instead, run the following command from the project directory with Python 3 installed.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [the local preview](http://127.0.0.1:8000/) and press Ctrl+C in the terminal when finished. On Windows, `py` can replace `python` if the Python launcher is installed.

## Update the profile

Edit `index.html` to change the profile, skills and social links. The `email` constant supplies both contact actions. Use only an address intended for public display. Keep access tokens and private credentials out of the file.

The `snapshot` array supplies offline examples and fallback summaries for known repositories with blank GitHub descriptions. Update it when the featured projects change.

## Deploy with GitHub Pages

1. Commit `index.html` and `README.md` at the root of the `main` branch and push to GitHub.
2. In the repository, open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/ (root)**, then save.
4. Once the Pages deployment succeeds, open the published URL and check the theme toggle, contact actions, repository links and mobile layout.
