# Code Guide

## How the Code Works

The repository serves a static portfolio website along with an automation script to pull public repositories from GitHub and format them into a project list.

## Main Modules and Functions

### `scripts/update_projects.py`

Fetches public repositories for the user via the GitHub API, filters out forks, archives, private repositories, and ignored names, and generates `projects.html`.

- `fetch_repos()`: Queries the GitHub API with pagination and optional authorization headers.
- `wanted(repo)`: Evaluates whether a repository should be included based on fork status, archive status, and skip lists.
- `row(repo)`: Formats an individual repository entry into an HTML list item.
- `main()`: Sorts accepted repositories by creation date in reverse order and writes the compiled HTML to disk.

### Frontend Scripting (`index.html`)

- `draw()`: Converts input text into ASCII character codes and calculates SVG path strings for the waveform and bit representations.
- Pointer and touch event listeners manage the interactive draggable bar that transitions between the engineer view and the developer view.

## Configuration

- `USER` in `scripts/update_projects.py`: Set to `Debkumar-Baksi`.
- `SKIP`: Excludes profile README and the main site repository.
- `GITHUB_TOKEN`: Optional environment variable used to authenticate GitHub API requests against rate limits.

## Inputs and Outputs

- **Inputs**: GitHub REST API repository data, static HTML templates.
- **Outputs**: `projects.html` containing an up-to-date catalog of public repositories sorted newest first.
