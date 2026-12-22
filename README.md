# Whalebone public documentation

The documentation is based on the Sphinx framework and .RST (reStructuredText) files. The RST syntax documentation is available [here](https://www.sphinx-doc.org/en/master/usage/restructuredtext/index.html). Individual product-specific branches are built and published on [Read the Docs](https://app.readthedocs.org/).

The main branch you should use is called `master`. This is where all the documents are and where all changes should be made. The `master` branch is then linked as a submodule to product-specific branches, e.g., `Immunity`, `Peacemaker`, etc. The product branches should contain only `product_variables.py` with the product name and `.readthedocs.yaml` with some basic definitions for Read the Docs.

The link to the `master` branch in each product-specific branch is static and needs to be updated to the latest commit with every commit to the `master` branch. These updates are automated using GitHub actions, so you do not need to take care of it. The GitHub action definition is in the `master` branch in `.github/workflows/update_linked_branches.yml`. All documentation projects in Read the Docs are connected to the `wb-docs` repository using webhooks. The webhooks initiate project rebuilding with every new commit to the product-specific branches. All this together means that when you want to make some changes, you only need to commit the changes to the `master` branch and all other activities are carried out automatically, including publishing of the new version on the web.

## Prerequisites

Sphinx requires Python to be installed. The currently used Python version is 3.12. You will then need to install the `pipenv` Python package for testing purposes. The `pipenv` package can be installed as follows: `pip install pipenv`

Next, you need to activate the pipenv virtual environmet by executing `pipenv shell` and `pipenv install -d` commands. Now, your environment is ready.

## Contribution

1. Check out the `master` branch.
1. Create a new branch based on the `master` branch and give it a meaningful name.
1. Make the desired changes.
1. Make a test build
    1. Create a file called `product_variables.py` in the directory where the `wb-docs` directory is:
        ```
        root/
        ├─ wb-docs/
        ├─ product_variables.py
        ```
    1. Paste the following content into `product_variables.py`:
        ```
        PRODUCT = {
            "product": "Peacemaker"
        }
        ```
        The `product` attribute supports the following values: `Peacemaker`, `Aura`, `Immunity`, and `DNS4GOV`.
    1. Install pipenv if you have not done it yet by executing `pip install pipenv`.
    1. Switch the console to the `wb-docs` directory with the root of this repository.
    1. Execute `pipenv shell` to switch to the virtual shell specific for this project.
    1. Execute `pipenv sync --dev` to install missing dependencies.
    1. Execute `cd en` or `cd cs`, depending on which language you want to build.
    1. Execute `sphinx-build -n -W -b html . ../doc` to build the documentation.
    1. Important: Make sure there are no new warnings or errors in the output. There are some known warnings that can be ignored. They are related to deployment_XXX.rst, hos_XXX.rst, and idp_overview.rst.
1. Review the changes in the HTML files in the doc directory.
1. Commit the changes to the new branch.
1. Create a pull request in GitHub to get your changes to the `master` branch.
1. Once the pull request has been approved and merged, your changes will be automatically published to all product-specific documentations in Read the Docs.

## Private feeds API reference

The Private feeds API reference is a standalone [Redoc](https://github.com/Redocly/redoc) page, published for the Immunity, Aura and DNS4GOV products, in English and Czech: the reference itself is in English; the page that links to it and the reference's link back to the documentation are translated. It is not an RST page: Sphinx copies it verbatim into the HTML output.

- The files live in `_extra/api/private-ti-feed/`: `index.html`, `openapi.yaml`, `redoc.standalone.js`, and `redoc.LICENSE.txt`.
- `html_extra_path` is set only for Immunity, Aura and DNS4GOV, in `conf_base.py` (`_HAS_PRIVATE_TI_FEED`), so both languages get it. Peacemaker does not contain the page. The ePub build excludes these files through `epub_exclude_files`; the reference is HTML-only.
- In `en/api_integration.rst` and `cs/api_integration.rst` the third bullet and the API keys warning sit between `.. private-ti-feed-start` and `.. private-ti-feed-end`. A `source-read` hook in `conf_base.py` rewrites the source before Sphinx parses it: for Immunity, Aura and DNS4GOV it removes only the two marker lines, so the bullet continues the list; for every other product it removes the whole block. An `only` block cannot do this: it cannot wrap a single list item, and a `toctree` inside it leaves an empty list in the sidebar of every other product. The link and the `toctree` entry name the page as `@PRIVATE_TI_FEED_URL@`, which the hook replaces with the URL for the build's language and product (`https://docs.whalebone.io/<language>/<product>/api/private-ti-feed/index.html`): a `toctree` entry must be a document name or an absolute URL. Inside the block, `@` may appear only as part of that placeholder: any other `@` stops the build of every product, which catches a misspelled placeholder unless it lost both `@` signs. So the block cannot hold an e-mail address. The guide `private_feeds.rst` uses the placeholder without markers: `conf_base.py` excludes that page from every product without the reference. A placeholder outside the block stops only the build of a product without the reference, so build Peacemaker after moving it. Neither check sees a file pulled in with `.. include::`.
- Each marker must be on its own line at column 0, followed by a blank line. A missing, misspelled or malformed marker stops the build with an error that names the document.
- In both languages only the intro paragraph of the page exists twice, under `.. only:: not (Immunity or Aura or DNS4GOV)` and `.. only:: Immunity or Aura or DNS4GOV`: the first counts two schemas, the second three. The second also sits between the markers, because it links to `private_feeds.rst`, which other products do not contain. Keep the product list equal to `_HAS_PRIVATE_TI_FEED` in `conf_base.py`. Change both copies together.
- The sidebar entry under **Private feeds** comes from the hidden `toctree` in `private_feeds.rst`. It needs `'includehidden': True` in `conf_base.py`; with `False` the theme leaves hidden toctrees of subpages out of the sidebar.
- To update the specification, replace `openapi.yaml` with the public variant of `docs/custom-feed-api-customer-public.swagger.yaml` from the `jules` repository.
- `redoc.standalone.js` is `bundles/redoc.standalone.js` from the `redoc` npm package, version 3.3.0, SHA-256 `c27c560ea76b4ce81a5731b15fdf7d83c10643640b3929cb719e66807f464524`. Dependabot does not see a vendored file, so upgrades are manual.
- To upgrade Redoc, copy `bundles/redoc.standalone.js` and `LICENSE` from the `redoc` npm package to `redoc.standalone.js` and `redoc.LICENSE.txt`, update the version and the checksum above (`shasum -a 256 redoc.standalone.js`), then build Immunity/en, serve the output over HTTP (for example `python3 -m http.server` in the output directory; opened from `file://` the browser blocks the script and the page stays blank) and check that it renders, makes no request to any host other than its own, logs no Content-Security-Policy message other than the blocked Redocly logo, shows the API version in the title, the `https://{host}/api/v1` server, a search box and the link back to the documentation, and still has the `<noscript>` link to `openapi.yaml`. Then, in light and in dark mode with a tag expanded, check that the menu is dark, and that its text, arrows and method badges are readable on both the inactive and the active item.
- `index.html` is copied verbatim, so its back link reads `&larr; Whalebone Documentation`. For a language listed in `_PRIVATE_TI_FEED_BACK_LINK_TRANSLATIONS` in `conf_base.py`, a `build-finished` hook replaces that text in the output copy; the build fails if the text is not there exactly once, so keep both in step when you edit the bar.
- The bar and the Redoc menu take the colours of the documentation theme, so the reference reads as part of the same site: `#00B9BE` and the white logo from `_static/` for the bar, `#343131` for the menu, `#2980b9` for links. The `<style>` block in `index.html` does it by overriding Redoc's CSS variables and by matching its `data-component-name` attributes and `tag-post` class. None of these is a documented Redoc interface, so the upgrade check below covers them. Two limits: the white link on `#00B9BE` has a contrast of 2.4:1, the same as the theme's own header; and only the `POST` and `GET` badges are recoloured, so a description that adds another method needs a rule for its badge (`tag-put`, `tag-delete`, …) on the dark menu and on the light active item.
- Keep `disable-telemetry="true"` on the `<redoc>` element and the Content-Security-Policy meta tag in `index.html`. Without them the page sends telemetry to Redocly and loads images from its CDN. On Read the Docs the policy is also expected to stop the injected Addons script (`readthedocs-addons.js` needs `'unsafe-eval'`): the console reports `Error compiling schema` and the page has no flyout. That is acceptable for a standalone reference; do not add `'unsafe-eval'` to the policy.
- A CSS rule in `index.html` hides Redoc's "API docs by" badge, matched by its link to `redocly.com/redoc`. The policy blocks the badge's logo, which left the text without it. After a Redoc upgrade, check that the badge is still hidden; the console still reports the blocked logo.
