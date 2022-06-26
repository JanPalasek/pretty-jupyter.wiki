## Installation

1. Install the package from GitHub
    ```powershell
    python -m pip install git+https://github.com/JanPalasek/pretty-jupyter
    ```

2. Run the install command.
    ```
    pretty-jupyter install
    ```

## Usage

After installation, the running of the pretty jupyter is simple. Just invoke the following command:

```powershell
jupyter nbconvert --to html --template rmd ${PATH_TO_IPYNB}
```

For example try the following from the root of this repository: `jupyter nbconvert --to html --template rmd tests/fixture/basic.ipynb`. This invokes the base command from `nbconvert` package, but instead of applying the default template, it applies rmd template from pretty-jupyter.

Some notables parameters, you might want to use:

- `--no-input`: Hides input cells.

To fill the title, edit the notebook metadata and fill in title property in json, as you normally would.
