<img src="assets/logo.png" width="88" height="88" alt="An ivory gannet dives along the line of its long blue-grey bill.">

# Blyx LinearFit

Train, merge and deploy a single-feature least-squares or ridge regression with an unpenalized intercept. Train on one numerical feature with an intercept. Retain a compact state for an incoming stream, merge states from separate batches, or fit vectors in one call. The command-line program trains from a real CSV and can make a prediction in the same invocation.

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-linearfit](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-linearfit.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-linearfit)

## Bilinear regression on paired features

Train a bilinear regression with factored examples, resume SGD, predict new pairs and query individual coefficients without allocating a dense weight matrix. [Commands and worked example](https://github.com/Rahulchaube1/blyx-linearfit/blob/v0.2.0/SCALE.md) · [Measurements and source data](https://www.blyx-lang.space/articles/training-in-factors)

## Editor extension

Install **RahulChaube.blyx-linearfit** to run the worked example and use the framework’s function completions in a Blyx file. Open an empty `.blyx` file, enter `blyx-linearfit-demo`, then choose **Blyx: Run File**. [Editor downloads](https://www.blyx-lang.space/packages/linearfit#editor) · [Download the extension](https://github.com/Rahulchaube1/blyx-linearfit/releases/download/v0.2.0/blyx-linearfit-0.2.0.vsix) · [Starter with framework source](https://github.com/Rahulchaube1/blyx-linearfit/releases/download/v0.2.0/blyx-linearfit-starter-0.2.0.zip)

## Use it in a project

Install [Blyx 0.2.1](https://github.com/Rahulchaube1/blyxxxx/releases/tag/v0.2.1), Rust 1.85 or newer, and a host linker for native compilation. From the directory containing your entry file, pin the library with Git.

```sh
git clone --depth 1 --branch v0.2.0 https://github.com/Rahulchaube1/blyx-linearfit.git vendor/linearfit
```

Save this program as `main.blyx` beside `vendor` and run `blyxc native-run main.blyx`.

```blyx
use vendor::linearfit::linearfit;
fn main() {
    let training = lf_fit([1, 2, 3, 4], [3, 5, 7, 9], 0.0);
    println!(at(training, 2));
    println!(lf_predict(training, 5.0));
}
```

Expected output:

```text
2
11
```

[Run this example in your browser](https://www.blyx-lang.space/play?example=package-linearfit)

## Command-line tool

Extract [the release archive](https://github.com/Rahulchaube1/blyx-linearfit/releases/tag/v0.2.0) for Windows x64, Linux x64 or Apple Silicon macOS. Verify the archive against `SHA256SUMS`. The archive includes example CSV files. In PowerShell start the executable with `.\linearfit.exe`. The x64 Windows executable uses the Microsoft Visual C++ runtime.

```sh
./linearfit fixtures/line.csv --predict 5
```

## API and data contract

| Function | Result |
| --- | --- |
| `lf_fit(xs, ys, penalty)` | Fit aligned finite vectors and return [mean_x, mean_y, slope]. |
| `lf_start()`, `lf_update(state, x, y)`, `lf_merge(a, b)` | Start, update or merge disjoint training batches. |
| `lf_finish(state, penalty)` | Finalize a reusable model after at least two observations. |
| `lf_csv_summary(path)` | Import the native `csvfit` module to read a training CSV into a mergeable summary. |
| `lf_predict(model, x)` | Evaluate mean_y + slope × (x − mean_x). |

The slope is Sxy/(Sxx + penalty). The objective is the sum of squared errors plus penalty × slope². A penalty of zero gives ordinary least squares. A positive penalty gives a constant predictor when x never varies. Constant x with zero penalty, a negative penalty, and invalid or unrepresentable input return an empty model. An invalid prediction returns NaN. Keeping the model centered avoids explicitly forming a large intercept.

The CLI accepts the literal header `x,y` and two unquoted numeric columns per nonblank row. It reads a UTF-8 file, supports LF and CRLF, and reports the physical line of invalid data. Its JSON report includes the training row count, means, slope, ridge penalty and optional prediction. Exit status is 0 for a fit, 2 for a data or option error and 4 for an I/O failure. The library keeps constant training state. The CLI reads the input file into memory.

## Contribute

Clone this repository, run `blyxc native-run tests.blyx` and `blyxc native-run example.blyx`, and include a failing example with any behavior change. Include the compiler version, inputs and expected output in bug reports. [Open a package issue](https://github.com/Rahulchaube1/blyx-linearfit/issues) · [Blyx handbook](https://doc.blyx-lang.space/guide/training-and-monitoring) · [Ecosystem catalog](https://www.blyx-lang.space/packages)

## Connect with Rahul Chaube

[Portfolio](https://www.rahulchaube1.com/) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Hugging Face](https://huggingface.co/oncody) · [X](https://x.com/RahulChaube_) · [EverestQ](https://www.everestqai.com/) · [Contact](https://www.rahulchaube1.com/contact)

[Blyx website](https://www.blyx-lang.space/) · [BlyxTorch](https://www.blyx-lang.space/packages/blyxtorch) · [Handbook](https://doc.blyx-lang.space/) · [Community](https://www.blyx-lang.space/community)

Support Rahul’s open-source work through [GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) or [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube).

<!-- blyx-installation-check -->
## Check the installation

After extracting the Nest archive, run this command from the directory containing `vendor/`. The check uses the Blyx 0.2.3 general native toolchain.

```sh
blyxc native-run vendor/linearfit/verify_install.blyx
```

On success it prints `linearfit: installation checks passed` and exits with status 0. A failure prints its check number and description on standard error and exits with status 1. The cases exercise the installed implementation with its reference inputs and edge cases.

To call the 7 checks from your own Blyx test program, import `vendor::linearfit::verification` and call `linearfit_verify_install()`. The function returns zero on success or the first failed check number. Pass the number to `linearfit_check_name(code)` to retrieve the description.

The [Blyx framework editor source](https://github.com/Rahulchaube1/blyxxxx/tree/framework-editors-2026.12/editors/frameworks) also documents the editor editions.

<!-- /blyx-installation-check -->

<!-- blyx-batch-api -->
## Batch records

Import `vendor::linearfit::batch` and call `linearfit_batch_record(row)` to apply `lf_fit` to one tab-separated record. The columns, in order, are `x`, `y`, `penalty`. Numeric vector fields use comma-separated finite numbers or `[]`. The result starts with zero followed by the operation's numeric output. Boolean decisions use 1 and 0. A positive first value gives the one-based index of a malformed field. Status −1 identifies the wrong column count and −2 an empty vector result from the domain operation.

To process a UTF-8 file, run `blyxc native-run vendor/linearfit/batch_cli.blyx -- vendor/linearfit/batch_sample.tsv` from the extracted Nest package. The first line must match `linearfit_batch_header()`. Every following physical line produces its line number, status and any output fields. The command continues past rejected rows, then exits with 0 for success, 1 for row errors, or 2 for an incorrect header or missing file. It reads one file into memory.

The packaged native executable also accepts `linearfit batch FILE.tsv`.

<!-- blyx-window-api -->
## Read named TSV columns

The batch command also accepts a wider table with the required columns in any order. For this operation include `x, y, penalty`. Extra fields such as a trace identifier are ignored. Missing or repeated required column names reject the header. A row with a different physical field count receives status −1, and subsequent rows still run. Field-specific errors use the original operation's parameter order.

For imports, call `linearfit_bind_columns(header)` once and pass the result to `linearfit_bound_record(binding, row)` from `vendor::linearfit::window`. An empty binding signals an invalid header. Run `blyxc native-run vendor/linearfit/batch_cli.blyx -- vendor/linearfit/window_sample.tsv` to try a reordered export.

## Import UTF-8 spreadsheet exports

The TSV reader now accepts a UTF-8 byte order mark at the start of the header, including spreadsheet exports with reordered columns. Column names and row data retain their original contents.
