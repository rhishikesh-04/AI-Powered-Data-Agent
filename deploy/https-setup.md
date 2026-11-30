# Secure HTTPS Deployment on AWS EC2

## 1. Overview

The AI Data Agent is accessible through an HTTPS endpoint using DuckDNS, Nginx, and Let's Encrypt.

This implementation provides:

- Domain-based application access.
- TLS-encrypted communication.
- Nginx reverse proxy.
- HTTP Basic Authentication.
- HTTP-to-HTTPS redirection.
- Automated TLS certificate renewal.
- Browser access without an SSH tunnel.

## 2. Architecture

```mermaid
flowchart TD
    U[Authorized User] --> DNS[DuckDNS]
    DNS --> SG[AWS Security Group]

    subgraph EC2[Amazon EC2]
        SG --> N[Nginx Reverse Proxy]
        C[Certbot] -->|Certificate Renewal| N
        N -->|Authentication and Proxy| A[FastAPI - Port 8002]

        subgraph Docker[Docker Compose]
            A --> DB[(PostgreSQL)]
        end
    end
```

## 3. Domain Configuration

DNS provider: DuckDNS.

Create a DuckDNS subdomain and configure its IPv4 address to match the EC2 public IP address.

Verify DNS resolution from the local computer:

```bash
nslookup YOUR_DOMAIN
```

The resolved IP address should match the current EC2 public IP.

Never commit the DuckDNS authentication token to GitHub.

## 4. Install Required Packages

Execute on the Ubuntu EC2 instance:

```bash
sudo apt-get update
sudo apt-get install -y nginx apache2-utils certbot python3-certbot-nginx
```

Verify Nginx:

```bash
sudo systemctl status nginx --no-pager
```

## 5. AWS Security Group

| Type | Port | Source |
|---|---:|---|
| SSH | 22 | Authorized IP |
| HTTP | 80 | 0.0.0.0/0 |
| HTTPS | 443 | Authorized IP |

HTTP access is required for Let's Encrypt HTTP-01 certificate validation.

HTTPS access is restricted to an authorized public IP address.

FastAPI port 8002 and PostgreSQL port 5432 must not be exposed publicly.

## 6. Configure Basic Authentication

Create a password file using bcrypt password hashing:

```bash
sudo htpasswd -cB /etc/nginx/.htpasswd admin
```

Configure file ownership and permissions:

```bash
sudo chown root:www-data /etc/nginx/.htpasswd
sudo chmod 640 /etc/nginx/.htpasswd
```

The `-c` option creates or overwrites the password file. Use it only during initial setup.

Never commit passwords or the password file to GitHub.

## 7. Prepare Certificate Validation

Create the ACME challenge directory:

```bash
sudo mkdir -p /var/www/certbot/.well-known/acme-challenge
```

Before obtaining the certificate, configure a temporary HTTP-only Nginx server:

```nginx
server {
    listen 80;
    server_name YOUR_DOMAIN;

    location ^~ /.well-known/acme-challenge/ {
        root /var/www/certbot;
        default_type text/plain;
        try_files $uri =404;
    }

    location / {
        return 403;
    }
}
```

Save the configuration at:

`/etc/nginx/sites-available/ai-data-agent`

Enable the website:

```bash
sudo ln -s /etc/nginx/sites-available/ai-data-agent /etc/nginx/sites-enabled/ai-data-agent
```

Validate and reload Nginx:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

Create a temporary validation file:

```bash
echo "acme-test-success" | sudo tee /var/www/certbot/.well-known/acme-challenge/test
```

Verify external access using:

`http://YOUR_DOMAIN/.well-known/acme-challenge/test`

## 8. Obtain TLS Certificate

Request a Let's Encrypt certificate:

```bash
sudo certbot certonly --webroot -w /var/www/certbot -d YOUR_DOMAIN
```

Certificate files are stored at:

- `/etc/letsencrypt/live/YOUR_DOMAIN/fullchain.pem`
- `/etc/letsencrypt/live/YOUR_DOMAIN/privkey.pem`

Never share or commit the TLS private key.

## 9. Configure HTTPS Reverse Proxy

Back up the existing configuration:

```bash
sudo cp -a /etc/nginx/sites-available/ai-data-agent /etc/nginx/sites-available/ai-data-agent.pre-https
```

Use the final configuration provided in `nginx-ai-data-agent.conf`.

Replace the domain placeholder with the configured DuckDNS domain before installing the configuration.

The final configuration provides:

- HTTP-to-HTTPS redirection.
- ACME challenge access.
- TLS 1.2 and TLS 1.3.
- HTTP Basic Authentication.
- Reverse proxy to `127.0.0.1:8002`.
- Forwarded request headers.
- Extended proxy timeouts for AI requests.
- Removal of the authentication header before forwarding requests to FastAPI.

Validate and reload:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

## 10. Verify HTTPS Access

Test unauthenticated HTTPS access locally on EC2:

```bash
curl -i --resolve YOUR_DOMAIN:443:127.0.0.1 https://YOUR_DOMAIN/health
```

Expected response: `401 Unauthorized`.

Test authenticated access:

```bash
curl -i -u admin --resolve YOUR_DOMAIN:443:127.0.0.1 https://YOUR_DOMAIN/health
```

Expected response: `200 OK`.

```json
{"status":"ok"}
```

After successful internal testing, enable restricted HTTPS access in the AWS Security Group.

Open the following URL in a browser:

`https://YOUR_DOMAIN/docs`

Authenticate using the configured username and password.

## 11. Nginx Cleanup

Remove the temporary validation file:

```bash
sudo rm /var/www/certbot/.well-known/acme-challenge/test
```

Disable the unused default Nginx website:

```bash
sudo unlink /etc/nginx/sites-enabled/default
```

Validate and reload:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

Retain the ACME challenge directory for future renewals.

## 12. Automatic Certificate Renewal

Create the renewal deploy hook:

`/etc/letsencrypt/renewal-hooks/deploy/reload-nginx`

Script content:

```bash
#!/bin/sh
nginx -t && systemctl reload nginx
```

Grant execution permission:

```bash
sudo chmod 755 /etc/letsencrypt/renewal-hooks/deploy/reload-nginx
```

Check the automatic renewal timer:

```bash
sudo systemctl status certbot.timer --no-pager
```

Test certificate renewal and the deploy hook:

```bash
sudo certbot renew --dry-run --run-deploy-hooks
```

The deploy hook reloads Nginx after successful certificate renewal.

## 13. Implementation Results

Implementation date: November 30, 2026.

| Validation | Result |
|---|---|
| Domain resolution | Successful |
| TLS certificate issuance | Successful |
| Certificate expiry | February 28, 2027 |
| Internal authentication tests | Reported successful |
| External HTTPS Swagger access | Verified |
| HTTP-to-HTTPS redirection | Reported successful |
| Nginx configuration validation | Successful |
| Simulated certificate renewal | Successful |
| Renewal deploy hook execution | No failure reported |

The certificate renewal test used the Let's Encrypt staging environment without replacing the production certificate.

## 14. Cost Management

- DuckDNS provides free dynamic DNS.
- Let's Encrypt provides free TLS certificates.
- Nginx and Certbot run on the existing EC2 instance.
- No additional load balancer or dedicated server was provisioned.
- Existing AWS resources continue consuming applicable credits.
- External LLM API usage may incur separate charges.

## 15. Maintenance and Limitations

- EC2 must be running during certificate validation and renewal.
- DuckDNS must resolve to the current EC2 public IP.
- The EC2 public IP may change after stopping and starting the instance.
- DuckDNS IP updates are currently manual.
- HTTPS access is restricted to authorized IP addresses.
- Security Group rules may require updates when the client's public IP changes.
- Basic Authentication is not a replacement for advanced identity management.
- Application-level rate limiting has not been configured.
- The deployment uses a single EC2 instance without high availability.
- Certificate renewal has been simulated, but an actual scheduled production renewal has not yet been observed.
- Removing the default Nginx website does not explicitly reject unmatched hostnames.

## 16. Learning Outcomes

- DNS and domain name resolution.
- AWS Security Group management.
- Nginx reverse proxy configuration.
- HTTP Basic Authentication.
- TLS certificate issuance and management.
- ACME HTTP-01 domain validation.
- HTTP-to-HTTPS redirection.
- Linux file permissions.
- Systemd timer automation.
- Automated certificate renewal.
- Secure application deployment and maintenance.