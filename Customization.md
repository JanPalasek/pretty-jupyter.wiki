## Page Header

The page header sits above the standard code cells. By default, the name is given by the name of the file. This is usually not a desired behaviour. To have a custom page title, we need alter the notebook's metadata and add a title property with a desired name. To open the metadata, we can use the tool (Jupyter / JupyterLab), or we can alter the Jupyter's json code directly.

Editting the notebook's metadata is a standard process of working with the Jupyter's document, however in the future we might simplify this even further by specifying it in the text.

In some cases, we want to fully change how the page header looks. To perform this, we need to inherit `index.html.j2` and extend its block `page_header` and adding your own new files this way. More informartion about template inheritance can be found in the [nbconvert's official documentation](https://nbconvert.readthedocs.io/en/5.6.0/customizing.html).

## Markdown with Jinja

Basic Jupyter does not allow us to use markdown with code variables in one cell. For Jupyter, there is an [extension](https://jupyter-contrib-nbextensions.readthedocs.io/en/latest/nbextensions/python-markdown/readme.html) that allows us to use expressoins in markdown cells. However this cannot be afaik use in Jupyter Lab and other IDEs. *pretty-jupyter allows us to solve this problem by using custom jupyter magics.*

First we need to include pretty_jupyter magics by using the following line.

```python
%load_ext pretty_jupyter
```

Then, in code cells, we can write markdown combined with jupyter:

```python
# code cell defining variable a with value that we will use in the next code cell
a = 10
```

```jinja
%%jinja markdown

We can write markdown like this and print the value in variable a as simply as this: {{ a }}.
```

This way we can write all markdowns into code cells as well, use variables in it and have a more dynamic ipynb page. Note that by default all jinja markdown inputs will be automatically hidden when calling nbconvert. This can be overidden by using parameter when calling nbconvert: `--RemoveInputPreprocessor.jinja=0`.

## Tabset
Tabset is a functionality taken from Rmd, which enables us to switch tabs in the exported notebook, see [this Rmd tutorial](https://bookdown.org/yihui/rmarkdown-cookbook/html-tabs.html).

To use it, we need to perform the following steps:

1. Define a markdown header, whose sub-headers will be tabs.
2. Write the following string on the line right under the header: `[//]: <> (-.- tabset)`.
3. Profit.

Example:
```md
## Tabset
[//]: <> (-.- tabset)

### Tab 1

This is the first tag.

### Tab 2

This is the second tab.
```

We can also customize the tabset to have different styles as below:

```md
## Tabset
[//]: <> (-.- tabset tabset-pills)
```

## Styling

To customize the styles, the simplest way is to use `<style>` tags directly in the first Markdown cell. This way we can style almost everything on the jupyter's page. The one exception is the page's header.

In those rare cases, we can inherit `index.html.j2` and extend its block `notebook_css` and adding your own new files this way. More infomartion about template inheritance can be found in the [nbconvert's official documentation](https://nbconvert.readthedocs.io/en/5.6.0/customizing.html).
