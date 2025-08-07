# gituser

A CLI tool to manage different Git user profiles quickly and switch between them easily in global or local repositories.

## Installation

You can install `gituser` via Homebrew:

```bash
brew tap vegechou/gituser
brew install gituser
```

> Make sure you have [Homebrew](https://brew.sh/) installed.

## Requirements

- macOS or Linux
- Git (>= 2.0)
- Bash or Zsh shell

## Usage

```bash
gituser use <profile> [--global|--local]
gituser current [--global|--local]
gituser list
```

### Commands

- `use <profile>`: Switch to the given Git profile. Defaults to local scope if not specified.
- `current`: Show the current Git user for local/global.
- `list`: List all configured profiles in your config file.

### Options

- `--global`: Apply the command to the global Git config.
- `--local`: Apply the command to the local Git config (within a repository).

## Example

```bash
gituser use my-profile --global
gituser current --global
gituser use my-profile --local
gituser current --local
```