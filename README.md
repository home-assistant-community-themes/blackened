# Blackened Theme

[![Lint](https://github.com/home-assistant-community-themes/blackened/actions/workflows/lint.yml/badge.svg?branch=master)](https://github.com/home-assistant-community-themes/blackened/actions/workflows/lint.yml)
[![hacs_badge](https://img.shields.io/badge/HACS-Default-orange.svg)](https://github.com/hacs/integration)

> Blackened Theme - Based on The Amoled Theme by Lance36

Disclaimer: first theme(-adaptation) and very early stages!
  Still a lot of "in-progress" variables left from troubleshooting etc.              #   Will remove in due course.
  ... But it works, as it is, for my purposes.

## Screenshots

### Overview

![Theme - Overview](https://raw.githubusercontent.com/home-assistant-community-themes/blackened/master/docs/theme-overview.png)

### Map

![Theme - Map](https://raw.githubusercontent.com/home-assistant-community-themes/blackened/master/docs/theme-map.png)

### Logbook

![Theme - Logbook](https://raw.githubusercontent.com/home-assistant-community-themes/blackened/master/docs/theme-logbook.png)

### History

![Theme - History](https://raw.githubusercontent.com/home-assistant-community-themes/blackened/master/docs/theme-history.png)

### Developer Tools

![Theme - Developer Tools](https://raw.githubusercontent.com/home-assistant-community-themes/blackened/master/docs/theme-developer-tools.png)

### Configuration

![Theme - Configuration](https://raw.githubusercontent.com/home-assistant-community-themes/blackened/master/docs/theme-configuration.png)

### Profile

![Theme - Profile](https://raw.githubusercontent.com/home-assistant-community-themes/blackened/master/docs/theme-profile.png)

## Installation

Add the following code to your `configuration.yaml` file (reboot required).

```yaml
frontend:
  ... # your configuration.
  themes: !include_dir_merge_named themes
  ... # your configuration.
```

### HACS

1. Go to the Community Store.
2. Search for `Blackened`.
3. Navigate to `Blackened` theme.
4. Press `Install`.
5. Go to services and trigger the `frontend.reload_themes` service.

### Manual

Clone this repository in your existing (or create it) `themes/` folder.

```bash
cd themes/
git clone https://github.com/home-assistant-community-themes/blackened.git
```

Or using submodules:

```bash
cd themes/
git submodule add https://github.com/home-assistant-community-themes/blackened.git
```

## Development

With Docker and Compose installed, run these from this repository:

```bash
docker compose up               # Home Assistant with this theme, at http://localhost:8123
docker compose run --rm lint    # the pull request check
```

Sign in with `dev` / `dev`. Saving `themes/blackened.yaml` updates the open page. The "Theme check" dashboard shows the common cards and controls.

Editors that support [dev containers](https://containers.dev/supporting) can open this repository in the same container.
