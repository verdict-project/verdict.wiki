
# Running MkDocs Framework

[MkDocs](https://www.mkdocs.org/) has been set up on our repository (/docs).

First, install MkDocs and other required packages by
```bash
pip install mkdocs
pip install mkdocs-material
pip install pymdown-extensions
```

To launch the website on your local machine, issue the following command on a command line interface:

```bash
mkdocs serve
```

To release your documentation to the public website (http://verdictdb.org/verdictdb-dev/ for now), type

```bash
mkdocs gh-pages
```

Then, your changes are pushed to the `gh-pages` branch, which serves the above website.


