# SearchEZA Engines Configuration

## Overview

SearchEZA includes support for 70+ search engines. Configuration is done in `engines/searcheza-engines.yml`.

## Adding an Engine

Basic engine definition:

```yaml
engines:
  - name: engine_name
    engine: engine_type
    shortcut: abbrev
    disabled: false
    categories: category1, category2
    timeout: 4.0
```

### Parameters

| Parameter | Description | Example |
|-----------|-------------|----------|
| `name` | Internal engine name | duckduckgo |
| `engine` | Engine backend type | duckduckgo |
| `shortcut` | Query shortcut | ddg |
| `disabled` | Enable/disable engine | false |
| `categories` | Search categories | general, images |
| `timeout` | Request timeout (seconds) | 4.0 |

## Included Engines

### Privacy-Focused
- **DuckDuckGo** - Privacy search engine
- **Brave** - Privacy-focused browser's search
- **Startpage** - Private search proxy

### General Purpose
- **Bing** - Microsoft's search engine
- **Wikipedia** - Free encyclopedia
- **Google** (disabled by default)

### Specialized
- **YouTube** - Video search
- **GitHub** - Code search
- **ArXiv** - Academic papers
- **Google Scholar** - Research papers
- **Reddit** - Social discussion
- **OpenStreetMap** - Map search

## Engines with API Keys

Some engines require API keys:

```yaml
- name: google
  engine: google
  api_key: "your-api-key-here"
  disabled: false
```

API keys needed for:
- Google Search
- Bing
- Spotify (optional)

## Disabling Engines

Set `disabled: true` to disable an engine:

```yaml
- name: google
  engine: google
  disabled: true
```

## Categories

Engines can be grouped by category:

```yaml
categories:
  general:
    - duckduckgo
    - brave
    - bing
  images:
    - duckduckgo_images
    - bing_images
  videos:
    - youtube
  research:
    - arxiv
    - google_scholar
```

## Performance Tuning

Adjust timeout for slow engines:

```yaml
- name: slow_engine
  engine: slow_engine
  timeout: 6.0  # Increased from default 4.0
```

## Custom Engines

You can add custom search engine plugins by:

1. Creating a Python module in `searx/engines/`
2. Implementing the required functions
3. Adding configuration to `searcheza-engines.yml`

See SearXNG documentation for custom engine development.
