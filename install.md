# Installing Ocsigen

All Ocsigen packages are available via [opam](https://opam.ocaml.org/), the OCaml package manager. Eliom and Ocsigen Server need OCaml 4\.14 or later, and Ocsigen Start needs OCaml 5\.1 or later.

### Full-stack Web and mobile apps

For client-server applications with mobile support, start with [Ocsigen Start](/ocsigen-start/). It needs the PostgreSQL server, NPM and a SASS compiler (`sassc` or `sass`). On Debian-based systems:

```sh
$ apt install postgresql npm sassc
```
Then install Ocsigen Start, generate an application from its template, and run it:

```sh
$ opam install ocsigen-start
$ eliom-distillery -name myapp -template os
$ cd myapp
$ make db-init && make db-create && make db-update
$ make test.byte
```
The application runs at `http://localhost:8080`. See [Your first app in 5 minutes](/tuto/latest/start.html) for the details, then read the [getting started guide](/tuto/latest/basics.html).

You can also install the [`ocsigen` package](https://ocaml.org/p/ocsigen) instead of `ocsigen-start`. It installs the whole stack that the tutorial uses (Eliom, Ocsigen Server, Ocsigen Start, Ocsigen Toolkit and Ocsipersist), and carries the tutorial as its documentation:

```sh
$ opam install ocsigen
```

### Client-server apps with Eliom alone

For a client-server application without Ocsigen Start, install [Eliom](/eliom/), which comes with `eliom-distillery`. Generate a project from the `app` template of Eliom, then install its dependencies:

```sh
$ opam install eliom
$ eliom-distillery -name myapp -template app
$ cd myapp
$ opam install --deps-only .
```
The `README.md` of the generated project explains how to run it. The [client-server application tutorial](/tuto/latest/application.html) starts from this template.

### Server-side websites

For traditional websites with minimal client-side code, [Eliom](/eliom/) alone is enough:

```sh
$ opam install ocsipersist-sqlite-config eliom
```
See the [server-side programming documentation](/tuto/latest/basics-server.html).

### Ocsigen Server alone

[Ocsigen Server](/ocsigenserver/), the Web server, also works without Eliom, for example to serve static files. Use it as a library in your own executable, or as the `ocsigenserver` command with a configuration file:

```sh
$ opam install ocsigenserver
```
See the section on Ocsigen Server in the [server-side programming documentation](/tuto/latest/basics-server.html#ocsigen-server:-a-full-featured-extensible-web-server-in-ocaml).

### More resources

Browse all [tutorials](/tuto/) to find the best starting point for your project.
