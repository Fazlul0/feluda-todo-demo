# To-do list

A small browser app for adding, completing, and deleting tasks. Tasks are saved in the current browser with local storage.

Run from the project folder:

```sh
python3 -m http.server 8080
```

Open [localhost:8080](http://localhost:8080). The app uses plain HTML, CSS, and JavaScript and has no runtime dependencies.

## Feluda SBOM demo

The npm files are for the dependency inventory only. The browser app needs no install step. Prettier and Chalk are direct development dependencies. In the graph, follow Chalk → ansi-styles → color-convert → color-name to see indirect dependencies.
