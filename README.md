<img src="assets/logo.png" width="112" height="112" alt="A dark swiftlet changes direction on long, curved wings.">

# Blyx Swiftlet

Dispatch a method and request path against a table of literal and parameterized routes. Return a matched template and the methods a client can use.

A method error and a missing route mean different things to an HTTP client. If their responses share one fallback, clients lose the list of methods a resource accepts. RFC 9110 requires an Allow field on a 405 response. [HTTP Semantics, §15.5.6](https://www.rfc-editor.org/rfc/rfc9110.html#name-405-method-not-allowed)

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-swiftlet](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-swiftlet.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-swiftlet)

## Editor extension

Install **RahulChaube.blyx-swiftlet** to run the worked example and use the framework’s function completions in a Blyx file. Open an empty `.blyx` file, enter `blyx-swiftlet-demo`, then choose **Blyx: Run File**. [Editor downloads](https://www.blyx-lang.space/packages/swiftlet#editor) · [Download the extension](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-swiftlet-0.1.0.vsix) · [Starter with framework source](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-swiftlet-starter-0.1.0.zip)

## Install and run

Install the Blyx 0.2.1 compiler and a Rust toolchain with a host linker. Clone the versioned release, then run its small example and regression suite.

```sh
cargo install --locked --version 0.2.1 blyxc
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-swiftlet.git
cd blyx-swiftlet
blyxc native-run example.blyx
blyxc native-run tests.blyx
```

Expected output from the small example

```text
200
405
404
```

## Route a book catalog request

Pass PATCH and /books/42?preview=yes to the dispatcher. It selects /books/:id and extracts 42. Try the same method on /books/new, an explicitly read-only resource. The CGI example also serves a health check through an existing web server.

```sh
blyxc native-run project.blyx
```

Compile the CGI entry point with `blyxc build cgi.blyx -o books.cgi` and install it in your server’s CGI directory. It reads REQUEST_METHOD and PATH_INFO and writes a status line, headers and a plain-text body. A HEAD request emits headers only.

Try a disallowed method with `blyxc native-run project.blyx -- DELETE /books/42`. The result includes the allowed methods.

Project output

```text
200
/books/:id
Allow: GET, PATCH
Book ID: 42
```

[Run the portable example in the browser](https://www.blyx-lang.space/play?example=package-swiftlet) · [Follow the handbook exercise](https://doc.blyx-lang.space/guide/swiftlet) · [Download the release](https://github.com/Rahulchaube1/blyx-swiftlet/releases/tag/v0.1.0)

## Use the framework in your own project

From the folder containing your entry file, clone the release into `vendor/swiftlet`.

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-swiftlet.git vendor/swiftlet
```

```blyx
use vendor::swiftlet::swiftlet;

fn main() {
    let methods = sw_enable(sw_enable(0, "GET"), "POST");
    println!(sw_status(true, methods, "GET"));
    println!(sw_status(true, methods, "DELETE"));
    println!(sw_status(false, methods, "GET"));
}
```

Run `blyxc native-run main.blyx`. For the complete native workflow also import `use vendor::swiftlet::router;`.

Register a method and an absolute path template separated by one space. GET, HEAD, POST, PUT, PATCH, DELETE and OPTIONS use explicit registrations. Literal segments outrank parameters by their count. Equally specific templates use registration order. The matcher strips the query, preserves percent encoding and treats a trailing slash as significant. Hosting, URL decoding and authentication belong to the application.

| API | Behavior |
| --- | --- |
| `sw_dispatch(routes, method, target)` | Import router. Returns status text, matched template, and the Allow value in a three-element argument list. |
| `sw_param(template, target, name)` | Extract an encoded path parameter from a matching path. An absent capture returns an empty string. |
| `sw_enable(mask, method), sw_status(found, mask, method)` | Build a method set and apply the same status decisions as the router. Start at zero. |
| `sw_allow(mask)` | Generate the comma-separated list of registered HTTP methods. |

## Contribute

When opening an issue, include the smallest reproducing Blyx input, the compiler version and the output you expected. [Source and issues](https://github.com/Rahulchaube1/blyx-swiftlet/issues) · [Blyx community](https://www.blyx-lang.space/community)

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE).

## Connect with Rahul Chaube

[Portfolio](https://www.rahulchaube1.com/) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Hugging Face](https://huggingface.co/oncody) · [X](https://x.com/RahulChaube_) · [EverestQ](https://www.everestqai.com/) · [Contact](https://www.rahulchaube1.com/contact)

[Blyx website](https://www.blyx-lang.space/) · [BlyxTorch](https://www.blyx-lang.space/packages/blyxtorch) · [Handbook](https://doc.blyx-lang.space/) · [Community](https://www.blyx-lang.space/community)

Support Rahul’s open-source work through [GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) or [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube).

<!-- blyx-installation-check -->
## Check the installation

After extracting the Nest archive, run this command from the directory containing `vendor/`. The check uses the Blyx 0.2.3 general native toolchain.

```sh
blyxc native-run vendor/swiftlet/verify_install.blyx
```

On success it prints `swiftlet: installation checks passed` and exits with status 0. A failure prints its check number and description on standard error and exits with status 1. The cases exercise the installed implementation with its reference inputs and edge cases.

To call the 11 checks from your own Blyx test program, import `vendor::swiftlet::verification` and call `swiftlet_verify_install()`. The function returns zero on success or the first failed check number. Pass the number to `swiftlet_check_name(code)` to retrieve the description.

The [Blyx framework editor source](https://github.com/Rahulchaube1/blyxxxx/tree/framework-editors-2026.12/editors/frameworks) also documents the editor editions.

<!-- /blyx-installation-check -->

<!-- blyx-batch-api -->
## Batch records

Import `vendor::swiftlet::batch` and call `swiftlet_batch_record(row)` to apply `sw_status` to one tab-separated record. The columns, in order, are `found`, `mask`, `method`. Numeric vector fields use comma-separated finite numbers or `[]`. The result starts with zero followed by the operation's numeric output. Boolean decisions use 1 and 0. A positive first value gives the one-based index of a malformed field. Status −1 identifies the wrong column count and −2 an empty vector result from the domain operation.

To process a UTF-8 file, run `blyxc native-run vendor/swiftlet/batch_cli.blyx -- vendor/swiftlet/batch_sample.tsv` from the extracted Nest package. The first line must match `swiftlet_batch_header()`. Every following physical line produces its line number, status and any output fields. The command continues past rejected rows, then exits with 0 for success, 1 for row errors, or 2 for an incorrect header or missing file. It reads one file into memory.

<!-- blyx-window-api -->
## Read named TSV columns

The batch command also accepts a wider table with the required columns in any order. For this operation include `found, mask, method`. Extra fields such as a trace identifier are ignored. Missing or repeated required column names reject the header. A row with a different physical field count receives status −1, and subsequent rows still run. Field-specific errors use the original operation's parameter order.

For imports, call `swiftlet_bind_columns(header)` once and pass the result to `swiftlet_bound_record(binding, row)` from `vendor::swiftlet::window`. An empty binding signals an invalid header. Run `blyxc native-run vendor/swiftlet/batch_cli.blyx -- vendor/swiftlet/window_sample.tsv` to try a reordered export.

[Native demo, downloads and TSV file input](CLI.md)

## Import UTF-8 spreadsheet exports

The TSV reader now accepts a UTF-8 byte order mark at the start of the header, including spreadsheet exports with reordered columns. Column names and row data retain their original contents.
