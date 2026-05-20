# SearchEZA Deployment Guide

## Quick Start Deployment

### 1. Using Docker (Recommended)

```bash
docker build -t searcheza .
docker run -p 8080:8080 searcheza
```

### 2. Using systemd

Create `/etc/systemd/system/searcheza.service`:

```ini
[Unit]
Description=SearchEZA - Privacy-Focused Metasearch Engine
After=network.target

[Service]
Type=simple
User=searcheza
WorkingDirectory=/opt/searcheza
ExecStart=/usr/bin/python3 -m searx.webapp
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
sudo systemctl enable searcheza
sudo systemctl start searcheza
```

### 3. Using Nginx as Reverse Proxy

```nginx
server {
    listen 80;
    server_name searcheza.example.com;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## Environment Setup

### Requirements
- Python 3.8+
- Redis (optional, for sessions)
- Nginx/Apache (for reverse proxy)

### Installation

```bash
git clone https://github.com/skletositeservices-ux/Final-SearchEZA.git
cd Final-SearchEZA
pip install -r requirements.txt
```

## Configuration for Production

1. Edit `settings/searcheza.yml`:
   - Set `debug: false`
   - Set `public_instance: true`
   - Generate strong `secret_key`
   - Configure Redis if available

2. Edit `engines/searcheza-engines.yml`:
   - Disable unnecessary engines
   - Configure API keys as needed
   - Adjust timeouts for your network

## Running in Production

### Using uWSGI

```bash
pip install uwsgi
uwsgi --http :8080 --wsgi-file searx/webapp.py --callable app
```

### Using Gunicorn

```bash
pip install gunicorn
gunicorn -w 4 -b 127.0.0.1:8080 searx.webapp:app
```

## Security Considerations

1. Use HTTPS/TLS
2. Configure firewall rules
3. Keep dependencies updated
4. Regular security audits
5. Monitor logs regularly
6. Use strong secret keys
7. Consider rate limiting
8. Enable CORS appropriately

## Monitoring

Log output to file:

```yaml
logging:
  level: INFO
  file: logs/searcheza.log
```

Monitor logs:

```bash
tail -f logs/searcheza.log
```

## Troubleshooting

### Port Already in Use

```bash
lsof -i :8080
kill -9 <PID>
```

### Engine Errors

Check engine configuration in `engines/searcheza-engines.yml` and engine logs.

### Performance Issues

Adjust:
- Engine timeouts
- Redis caching
- Number of workers
- Engine selection
