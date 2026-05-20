# SearchEZA - Privacy-Focused Metasearch Engine

SearchEZA is a deployment of SearXNG, a free internet metasearch engine that aggregates results from more than 70 search services. Users are neither tracked nor profiled.

## Features

- **Privacy-First**: No user tracking or profiling
- **Multi-Engine Search**: Aggregates results from 70+ search services
- **Multiple Output Formats**: JSON, CSV, RSS, HTML
- **Customizable**: Easy to configure engines and settings
- **Self-Hosted**: Run on your own infrastructure

## Quick Start

### Prerequisites
- Python 3.8+
- pip
- Redis (optional, for sessions)

### Installation

```bash
git clone https://github.com/skletositeservices-ux/Final-SearchEZA.git
cd Final-SearchEZA
pip install -r requirements.txt
```

### Configuration

Edit `settings/searcheza.yml` to customize:
- Server settings (port, bind address)
- Enabled search engines
- UI preferences
- Output formats

### Running SearchEZA

```bash
python -m searx.webapp
```

Access SearchEZA at `http://localhost:8080`

## Output Formats

SearchEZA supports multiple output formats:

### JSON
```
http://localhost:8080/search?q=linux&format=json
```

### CSV
```
http://localhost:8080/search?q=linux&format=csv
```

### RSS
```
http://localhost:8080/search?q=linux&format=rss
```

### HTML (Default)
```
http://localhost:8080/search?q=linux
```

## Configuration Files

- `settings/searcheza.yml` - Main configuration
- `engines/searcheza-engines.yml` - Search engine definitions
- `templates/` - Output format templates

## Documentation

- [SearXNG Official Docs](https://docs.searxng.org/)
- [Configuration Guide](docs/CONFIGURATION.md)
- [Engines Setup](docs/ENGINES.md)

## Deployment

For production deployment, see:
- [Docker Deployment](docs/DOCKER.md)
- [systemd Service](docs/SYSTEMD.md)
- [Nginx Configuration](docs/NGINX.md)

## License

SearXNG is licensed under AGPL-3.0. See LICENSE file for details.

## Support

For issues and questions, visit the [SearXNG GitHub Repository](https://github.com/searxng/searxng)
