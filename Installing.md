There are several methods for installing `cheat` on your system.

### pip ###
`pip` is the recommended installation method for most users. Simply run:

```sh
[sudo] pip install cheat
```

it is also possible to install cheat as user only by running

```sh
pip install --user cheat
```

then you have extend your `PATH` to include $HOME/.local/bin:

```sh
export PATH="$HOME/.local/bin:$PATH"
```

This line can be added to your bashrc/zshrc.

### homebrew ###
To install `cheat` using homebrew, run:

```sh
brew install cheat
```
### Fedora ###
To install 'cheat' in Fedora, install through official repositories
```sh
sudo dnf install cheat
```
or through copr
```sh
sudo dnf copr enable tkorbar/cheat
sudo dnf install cheat
```

### Nix/NixOS ###
To install `cheat` using Nix, run:

```sh
nix-env -i cheat
```

### manually ###
First, install the dependencies:

```sh
[sudo] pip install docopt pygments appdirs
```

Then clone this repository:
```sh
git clone git@github.com:chrisallenlane/cheat.git
```

Lastly, `cd` into the cloned directory, then run:

```sh
[sudo] python setup.py install
```