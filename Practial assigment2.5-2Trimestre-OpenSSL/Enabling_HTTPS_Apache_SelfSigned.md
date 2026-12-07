![Terminal showing Apache and OpenSSL versions](img/01_check_apache_openssl.jpg)

# Enabling HTTPS on Apache Server (Self-Signed Certificate)

## Task Overview

**Objective:** Investigate what is required to enable HTTPS on an Apache web server, perform the necessary configuration, and document the process with screenshots.

**Required deliverables:**
- Configuration of Apache to serve content over HTTPS (port 443).
- Self-signed SSL/TLS certificate with the following details:
  - **Issued by (Issuer / CN):** `web.daw.local`
  - **Organization (O):** `IES Francisco Ayala`
  - **Organizational Unit (OU):** `DAW` + your name initials (e.g. `DAW ABC`)
- Screenshot of the Windows browser showing the full URL with `https://` visible.
- Even though HTTPS is used, the browser will display **"Not secure"** (or "No seguro") in red. This is expected with a self-signed certificate.
- Access the certificate details and take a screenshot showing the exact data indicated above.

---

## 1. What is required to enable HTTPS on Apache?

To enable HTTPS you need:

1. **Apache HTTP Server** installed.
2. **mod_ssl** module enabled (provides SSL/TLS support).
3. A **private key** and an **SSL certificate** (self-signed for local/educational use).
4. A **VirtualHost** listening on port **443** with SSL directives:
   - `SSLEngine on`
   - `SSLCertificateFile` → path to the certificate
   - `SSLCertificateKeyFile` → path to the private key
5. Apache restarted/reloaded after configuration.
6. (Optional but recommended) An entry in the hosts file so that the domain `web.daw.local` resolves to your server IP.

Because the certificate is **self-signed**, browsers will not trust it by default and will show a security warning ("Not secure"). This is normal and expected for this exercise.

---

## 2. Environment notes

- Commands below are for **Debian/Ubuntu** based systems (using `apache2`).
- If you are working inside **WSL** (Windows Subsystem for Linux) or a Linux virtual machine, run the Linux commands there.
- If `sudo` does not work for you in that environment, try running the terminal as Administrator or use the Windows tools where indicated.
- For the final browser screenshots you will use a **Windows browser** (Chrome, Edge or Firefox).

---

## 3. Step-by-step configuration (Linux terminal)

### 3.1 Check if Apache and OpenSSL are installed

```bash
apache2 -v
openssl version
```

![Terminal showing Apache and OpenSSL versions](img/01_check_apache_openssl.jpg)

### 3.2 Enable the SSL module

```bash
sudo a2enmod ssl
```

![Output of a2enmod ssl](img/02_enable_ssl_module.jpg)

### 3.3 Create directory for the certificate and generate the self-signed certificate

```bash
sudo mkdir -p /etc/apache2/ssl

sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/apache2/ssl/apache-selfsigned.key \
  -out /etc/apache2/ssl/apache-selfsigned.crt \
  -subj "/C=ES/ST=Granada/L=Granada/O=IES Francisco Ayala/OU=DAW ITB/CN=web.daw.local" \
  -addext "subjectAltName=DNS:web.daw.local,DNS:localhost"
```

**Important:** Replace `YOURINITIALS` with the initials of your name (example: `DAW JPG`).

![Command and output of openssl req generating the certificate](img/03_generate_certificate.jpg)

### 3.4 Verify the certificate content

```bash
sudo openssl x509 -in /etc/apache2/ssl/apache-selfsigned.crt -noout -text | head -30
```

You should see lines similar to:

```
Issuer: C = ES, ST = Granada, L = Granada, O = IES Francisco Ayala, OU = DAW YOURINITIALS, CN = web.daw.local
Subject: C = ES, ST = Granada, L = Granada, O = IES Francisco Ayala, OU = DAW YOURINITIALS, CN = web.daw.local
```

![openssl x509 output showing Issuer and Subject with the required data](img/04_verify_certificate.jpg)

### 3.5 Configure the SSL VirtualHost

Edit the default SSL site configuration:

```bash
sudo nano /etc/apache2/sites-available/default-ssl.conf
```

Make sure the following lines exist (or change them to match):

```apache
<VirtualHost *:443>
    ServerAdmin webmaster@localhost
    ServerName web.daw.local

    DocumentRoot /var/www/html

    SSLEngine on
    SSLCertificateFile      /etc/apache2/ssl/apache-selfsigned.crt
    SSLCertificateKeyFile   /etc/apache2/ssl/apache-selfsigned.key

    ...
</VirtualHost>
```

Save and exit (`Ctrl+O`, `Enter`, `Ctrl+X` in nano).

![nano editor showing the modified SSLCertificateFile and SSLCertificateKeyFile lines + ServerName](img/05_edit_ssl_vhost.jpg)

### 3.6 Enable the SSL site and test the configuration

```bash
sudo a2ensite default-ssl
sudo apache2ctl configtest
```

You should see `Syntax OK`.

![Output of a2ensite and apache2ctl configtest](img/06_enable_site_and_configtest.jpg)

### 3.7 Restart Apache

```bash
sudo systemctl restart apache2
# or
sudo service apache2 restart
```

![Output confirming Apache has been restarted](img/07_restart_apache.jpg)

### 3.8 Quick test from the Linux terminal

```bash
curl -k -I https://localhost
# or
curl -k -I https://web.daw.local
```

You should receive an HTTP 200 response.

![curl -k output showing HTTP/1.1 200 OK](img/08_curl_test.jpg)

---

## 4. Windows side configuration and screenshots (required by the assignment)

### 4.1 Add the domain to the Windows hosts file

1. Open **Notepad as Administrator**.
2. Open the file: `C:\Windows\System32\drivers\etc\hosts`
3. Add this line at the end (use the IP of your Linux machine / WSL / VM):

```
127.0.0.1   web.daw.local
```

(or the real IP of the server if it is not localhost)

4. Save the file.

![Notepad showing the hosts file with the web.daw.local entry](img/09_windows_hosts.jpg)

### 4.2 Open the site in a Windows browser

1. Open Chrome, Edge or Firefox.
2. Type in the address bar: `https://web.daw.local`
3. You will see a security warning because the certificate is self-signed. Proceed to the site (click “Advanced” → “Proceed” or equivalent).

**Required Screenshot 1 – Browser with URL visible:**

- The full URL `https://web.daw.local` must be visible.
- The browser will show **“Not secure”** (or “No seguro”) in red next to the URL / lock icon.
- Take a clear screenshot of the address bar and the warning.

![Windows browser address bar showing https://web.daw.local and the red “Not secure” / “No seguro” warning](img/10_browser_url_not_secure.jpg)

### 4.3 View and capture the certificate details

1. Click on the **“Not secure”** text or the lock icon in the address bar.
2. Select **Certificate** / **View certificate** / **Detalles del certificado**.
3. In the certificate window check:
   - **Issued by / Emitido por:** `web.daw.local`
   - **Organization / Organización:** `IES Francisco Ayala`
   - **Organizational Unit / Unidad organizativa:** `DAW` + your initials

**Required Screenshot 2 – Certificate details:**

![Windows certificate details window showing Issued by: web.daw.local, Organization: IES Francisco Ayala, Organizational Unit: DAW YOURINITIALS](img/11_certificate_details.jpg)

---

## 5. Summary of files created

| File | Path | Purpose |
|------|------|---------|
| Private key | `/etc/apache2/ssl/apache-selfsigned.key` | Secret key (keep private) |
| Certificate | `/etc/apache2/ssl/apache-selfsigned.crt` | Public self-signed certificate |
| SSL site config | `/etc/apache2/sites-available/default-ssl.conf` | VirtualHost for port 443 |

---

## 6. Troubleshooting tips

- If Apache fails to start: run `sudo apache2ctl configtest` and read the error.
- If the browser cannot reach the site: check firewall (`ufw allow 443`) and that the hosts file entry is correct.
- If you see the default snakeoil certificate instead of yours: make sure you updated both `SSLCertificateFile` and `SSLCertificateKeyFile` and restarted Apache.
- On Windows, always open the hosts file as Administrator, otherwise you cannot save changes.
