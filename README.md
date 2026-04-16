
# mof (Markdown Only Framework)

mof is a lightweight JavaScript microframework contained in a single, light (under 50kB) html file that dynamically (i.e. with no build step) renders content based on markdown files as a navigable SPA (single page app).

It can present any served folder and sub-folders containing contents as markdown files into a simple but powerful wiki-like static SPA website.

## Features

* Routing via URL parameters based on the markdown files and directory structure.
* Markdown rendering directly into the browser without a build step.
* Simple setup and deployment (just drop mof.html into the root folder that is being served).
* Designed for lightweight content-driven sites (documentation, project management, knowledge repositories, etc.)
* Can automatically generate an index of pages and/or files, as long as the file list is exposed by the server.
* Includes custom markdown parser built from scratch.
* Default styles provide a simple, clean, modern look inspired in the classic early web.

## Usage

Drop mof.html on any served folder, then mof can open any markdown (.md) file that is located in the same folder or any sub-folder, render it as html, and display it on the browser, dynamically.

The name of the file is passed as a parameter to the url (excluding .md extension), so for example: `mof.html?file=example`

Access sub-folders like, e.g.: `mof.html?file=subfolder/example2`

## Serving Locally with Python Server

To run mof locally, the folder must be served, otherwise CORS will block fetch operations.

To serve the folder we can use python http server: `python3 -m http.server 8000` (or just run the provided script `start.sh`)

Then to load a file, e.g. the file example.md, in the web browser open link: `http://0.0.0.0:8000/mof.html?file=example`

