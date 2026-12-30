# Machine Learning Zoomcamp

My coursework and homework for Machine Learning Zoomcamp, with one folder per module.

## Modules

| Module | Topic | Notebook |
| --- | --- | --- |
| [Module 1](module1/) | NumPy and pandas | [homework1.ipynb](module1/homework1.ipynb) |
| [Module 2](module2/) | Regression: car fuel efficiency | [homework2.ipynb](module2/homework2.ipynb) |
| [Module 3](module3/) | Classification: customer churn | [practice.ipynb](module3/practice.ipynb) |
| [Module 4](module4/) | Not started | |
| [Module 5](module5/) | Not started | |
| [Module 6](module6/) | Not started | |
| [Module 7](module7/) | Not started | |

The datasets are stored next to the notebooks that use them.

## Setup

The notebooks run on Homebrew's Python (3.15 or later) on an Apple Silicon Mac.

### 1. Install Python

```bash
brew install python
```

### 2. Fix broken Homebrew package metadata

Homebrew installs several Python packages (certifi, cffi, pycparser, rpds-py) with incomplete `.dist-info` directories — they're missing their `METADATA` file, which causes `pip` to fail with `OSError: No package metadata was found` when resolving dependencies. Run this once to patch them:

```bash
site_pkgs=$(/opt/homebrew/bin/python3 -c "import site; print(site.getsitepackages()[0])")
for pkg in certifi cffi pycparser rpds_py; do
  dist_info=$(ls "$site_pkgs" | grep "^${pkg}-.*\.dist-info$" | head -1)
  if [ -n "$dist_info" ] && [ ! -f "$site_pkgs/$dist_info/METADATA" ]; then
    version=$(echo "$dist_info" | grep -oE '[0-9]+\.[0-9]+(\.[0-9]+)*')
    printf "Metadata-Version: 2.1\nName: %s\nVersion: %s\n" "$pkg" "$version" \
      > "$site_pkgs/$dist_info/METADATA"
    echo "Patched $dist_info"
  fi
done
```

> This is a known issue with how Homebrew packages some Python libraries. The script adds a minimal `METADATA` file so pip can read the package info.

### 3. Install the packages

```bash
/opt/homebrew/bin/python3 -m pip install --break-system-packages jupyterlab ipykernel numpy pandas matplotlib seaborn scikit-learn
```

Homebrew blocks `pip` from installing packages globally by default. The `--break-system-packages` flag overrides that.

### 3. Register the Jupyter kernel

You only need to do this once:

```bash
/opt/homebrew/bin/python3 -m ipykernel install --user --name brew-python --display-name "Python (Homebrew)"
```

## Running the notebooks

1. Start JupyterLab from the project root:

   ```bash
   /opt/homebrew/bin/python3 -m jupyter lab
   ```

2. Open a notebook from one of the module folders.
3. Choose **Kernel → Change Kernel → Python (Homebrew)**. If it isn't listed, refresh the page.

## Adding a package

Install it with the same Python, replacing `<package>` with its name:

```bash
/opt/homebrew/bin/python3 -m pip install --break-system-packages <package>
```

Then restart the notebook's kernel before importing it.
