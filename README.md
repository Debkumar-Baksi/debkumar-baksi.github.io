# Debkumar Baksi Personal Website

This repository contains the source code for the personal portfolio website of Debkumar Baksi (debkumar-baksi.github.io). It features projects, research, hackathon results, technical tools, and contact information.

## Features

- Interactive hero section with a draggable bar that switches the user name view between a digital waveform and binary bits
- Dynamic project listing page generated from public GitHub repositories
- Responsive layout built with vanilla HTML, CSS, and JavaScript

## How to Install

Clone the repository locally:

```bash
git clone https://github.com/debkumar-baksi/debkumar-baksi.github.io.git
cd debkumar-baksi.github.io
```

## How to Run

Open `index.html` in any web browser to view the local site. 

To update the generated projects page (`projects.html`) from GitHub, run the update script:

```bash
python3 scripts/update_projects.py
```

## Project Layout

- `index.html`: Main landing page
- `projects.html`: Full list of public projects
- `scripts/update_projects.py`: Python script to fetch and rebuild the projects page from the GitHub API
- `.github/workflows/update-site.yml`: Workflow for site updates

For more details on how the code works, see [docs/GUIDE.md](docs/GUIDE.md).
