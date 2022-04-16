- [pyenv](https://github.com/pyenv/pyenv)

  - MacOS: `$ brew install pyenv`
  - Linux: `$ curl https://pyenv.run | bash`
  - Add `pyenv init` to your [shell config](https://github.com/pyenv/pyenv#installation)
  - Restart your terminal
  - `$ pyenv install`
  - Linux:
    - `$ python3 -m venv .venv`
    - `$ source .venv/bin/activate`

- [Poetry](https://python-poetry.org/docs/)

  - (`$ curl -sSL https://install.python-poetry.org | python - && source $HOME/.poetry/env`)
  - Add poetry to your .bashrc or equivalent configuration file `$ echo "export PATH=~/.poetry/bin:$PATH" >> ~/.bashrc`
  - Linux:
    - `$ poetry install`
    - may need: `$ sudo apt-get install python-dev graphviz libgraphviz-dev pkg-config`
    - re-run `$ poetry install`

- [direnv](https://direnv.net/)

  - MacOS: `$ brew install direnv`
  - Linux: `$ sudo apt install direnv`
  - Add `direnv hook` to your [shell config](https://direnv.net/)
  - Restart your terminal
  - `$ make .envrc`
  - `$ direnv allow`

- [Postgres](https://www.postgresql.org/)

  - MacOS:
    - `$ brew install postgres` (or your platform's equivalent)
    - `$ brew services start postgres` (or your platform's equivalent)
  - Linux:
    - `$ sudo apt install postgresql`
