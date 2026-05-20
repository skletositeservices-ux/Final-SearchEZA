# SearchEZA Configuration Guide

## Main Configuration File

The main configuration file is located at `settings/searcheza.yml`.

### Server Settings

```yaml
server:
  port: 8080                    # Port to run SearchEZA on
  bind_address: 127.0.0.1       # IP address to bind to
  secret_key: "change-me"       # Secret key for sessions
  debug: false                  # Debug mode (disable in production)
  public_instance: false        # Set true if publicly accessible
```

### Search Settings

```yaml
search:
  safe_search: moderate         # Options: strict, moderate, none
  autocomplete: google          # Autocomplete provider
  default_lang: en              # Default language
```

### Output Formats

Enable or disable output formats:

```yaml
output_formats:
  json: true
  csv: true
  rss: true
  html: true
```

### UI Customization

```yaml
ui:
  theme: simple                 # Theme name
  static_use_cdn: false         # Use CDN for static files
  infinite_scroll: false        # Enable infinite scroll
  default_locale: en            # Default language
```

## Environment Variables

You can override settings using environment variables:

```bash
export SEARCHEZA_PORT=9090
export SEARCHEZA_DEBUG=false
export SEARCHEZA_BIND_ADDRESS=0.0.0.0
```

## Production Deployment

For production, ensure:

1. Set `debug: false`
2. Set `public_instance: true` if publicly accessible
3. Generate a strong `secret_key`
4. Use a reverse proxy (Nginx/Apache)
5. Enable HTTPS/TLS
6. Configure appropriate caching

## Customizing Engines

Edit `engines/searcheza-engines.yml` to:

- Enable/disable search engines
- Add custom engines
- Configure engine-specific settings
- Set API keys for engines that require them

See [ENGINES.md](ENGINES.md) for detailed engine configuration.
