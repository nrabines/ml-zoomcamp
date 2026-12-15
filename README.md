# Machine Learning Zoomcamp

Course notebooks live in numbered folders under `notebooks/`. Keep downloaded datasets in the ignored `data/` folder at the repository root.

## 1. Prepare a Mac

Install Git with `xcode-select --install` if needed. With Homebrew and VS Code installed, run `brew install uv gh`. In VS Code, press Cmd+Shift+P and choose **Shell Command: Install 'code' command in PATH** if `code --version` fails.

For GitHub write access, run `gh auth login --hostname github.com --git-protocol https --web`. Agree to authenticate Git and complete the browser sign-in. Verify with `gh auth status`. Git uses a separate commit identity. Check it with `git var GIT_AUTHOR_IDENT` before committing.

## 2. Recreate the environment

On a fresh machine, once the setup files are on main, run the following. Skip the clone if you already have the checkout.

```sh
git clone https://github.com/nrabines/ml-zoomcamp.git
cd ml-zoomcamp
uv sync --locked --managed-python
uv pip check
mkdir -p data
code .
```

Open this same folder in Codex. Both tools share the Git branch and working files. Python 3.12 is pinned to the minor release so patch updates are possible. uv installs dependencies from `uv.lock` into a disposable `.venv`. Run commands with `uv run` to avoid activating an environment manually. Use `uv add package-name` for new dependencies and review both `pyproject.toml` and `uv.lock` together.

## 3. Check Jupyter

Install the recommended extensions in VS Code. Choose **Python: Select Interpreter** and select the project's `.venv/bin/python`. Open [the setup notebook](notebooks/dev-environment/dev-setup.ipynb), click **Select Kernel → Python Environments**, choose the same interpreter and click **Run All**. Expect a path inside this checkout, a prediction of 9.0 and a line plot. For browser access, run `uv run jupyter lab`.

## 4. Work on a lesson

Start with a clean working tree and replace the example branch and file names with your lesson's names.

```sh
git switch main
git pull --ff-only
git switch -c lesson/01-intro
# Create and run your notebook. Review outputs for sensitive data.
git status --short
git add notebooks/01-intro/exercise.ipynb
git diff --cached
git commit -m "Complete introductory exercise"
git push -u origin HEAD
```

Open a pull request on GitHub to review changes before merging. VS Code Source Control (Ctrl+Shift+G) uses the same Git repository.
