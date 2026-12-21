
# Linux Server Administration & Nginx Reverse Proxy

## Project Overview
This project demonstrates secure Linux server
administration using SSH, UFW firewall, Nginx
reverse proxy and SSL/TLS encryption.

## 1. SSH Security
- SSH key-based authentication.
- Password authentication disabled.
- Root SSH login disabled.
- Dedicated user permissions.

## 2. UFW Firewall
Allowed ports:
- 22 - SSH
- 80 - HTTP
- 443 - HTTPS

Firewall rules:
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw status verbose
```

## 3. Nginx Reverse Proxy
- Backend routing on port 3000.
- Gzip compression.
- Caching headers.
- Request rate limiting.

## 4. SSL/TLS
Let's Encrypt Certbot can provide SSL
certificates for a real domain.

```bash
sudo apt install nginx certbot python3-certbot-nginx
sudo certbot --nginx -d example.com
```

Replace example.com with your real domain.

## 5. Testing
```bash
sudo nginx -t
sudo systemctl status nginx
sudo ufw status
```

## 6. Security
- SSH key authentication
- Firewall protection
- HTTPS encryption
- Least privilege access

## Conclusion
This project demonstrates Linux server
security and Nginx reverse proxy concepts.

