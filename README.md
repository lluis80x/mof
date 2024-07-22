
# Markdown Only Framework

## Loading a Markdown File

mof.html opens a markdown .md file that is located in the same folder, renders it as html, and displays it on the browser.

The name of the file is passed as a parameter to the url (excluding .md extension): `mof.html?=my_file`

To run locally the folder must be served, otherwise CORS will block fetch operations.

To serve the folder we can use python http: `python3 -m http.server 8000`, or just run `start.sh`

Then to load the file example.md, open link: `http://0.0.0.0:8000/mof.html?file=example`
