# Using a Free External Certificate Authority for HTTPS (No Manual Trust Required)

## Task Overview

**Objective:**  
Investigate the possibility of creating an SSL/TLS certificate issued by a **free external Certificate Authority** (instead of a self-signed OpenSSL certificate) so that a Windows web browser can access the site via HTTPS **without** needing to manually trust the certificate.

**Requirements:**
- Use a free external CA (e.g. Let’s Encrypt).
- Create a free domain that includes **DAWXXX** (where XXX are the initials of your name).
- Configure Apache to use the new certificate.
- Access the site from a Windows browser using HTTPS.
- Attach a screenshot of the Windows browser showing a successful HTTPS connection (with a valid lock icon, no “Not secure” warning).

---

## 1. Why a self-signed certificate shows “Not secure”

A self-signed certificate is signed by itself. Browsers do not trust it by default, so they show a security warning and require the user to manually accept the risk.

A certificate issued by a trusted external CA (such as Let’s Encrypt) is automatically trusted by all modern browsers. No manual action is needed.

---

## 2. Free solutions investigated

| Solution              | Free Domain | Trusted by browsers | Difficulty | Notes                                      |
|-----------------------|-------------|---------------------|------------|--------------------------------------------|
| Let’s Encrypt + DuckDNS | Yes        | Yes                 | Medium     | Recommended for this task                  |
| ZeroSSL               | Limited    | Yes                 | Medium     | Alternative to Let’s Encrypt               |
| Cloudflare            | Yes        | Yes                 | Medium     | Requires Cloudflare account                |
| ngrok / localtunnel   | Temporary  | Yes                 | Easy       | Temporary public URL (not permanent domain)|
| Self-signed (OpenSSL) | No         | No                  | Easy       | Not valid for this task                    |

**Chosen solution for this practice:**  
**DuckDNS (free dynamic DNS) + Let’s Encrypt (free trusted certificates)**

---

## 3. Create a free domain with DAWXXX

1. Go to [https://www.duckdns.org](https://www.duckdns.org)
2. Sign in with Google / GitHub / etc.
3. Create a new subdomain that includes your initials, for example:

```
dawitb.duckdns.org
```

(Replace `itb` with your real initials)

4. Point the domain to your public IP (or the IP of your VirtualBox machine if you have port forwarding).

![Screenshot of DuckDNS showing the created domain dawXXX.duckdns.org](img/01_duckdns_domain.png)

---

## 4. Install Certbot (Let’s Encrypt client) on the Linux server

```bash
sudo apt update
sudo apt install certbot python3-certbot-apache -y
```

![Terminal showing successful installation of certbot](img/02_install_certbot.png)


---

## 5. Obtain the free trusted certificate

Make sure port 80 is open and accessible from the internet (or use DNS challenge if needed).

```bash
sudo certbot --apache -d dawitb.duckdns.org
```

Follow the interactive questions:
- Enter your email
- Agree to terms
- Choose whether to redirect HTTP to HTTPS (recommended: Yes)

![Terminal showing Certbot successfully obtained and installed the certificate](img/03_certbot_success.png)

Certbot will automatically:
- Create the certificate
- Configure the Apache VirtualHost
- Set up automatic renewal

---

## 6. Verify the certificate

```bash
sudo certbot certificates
```

You should see something like:

```
Certificate Name: dawitb.duckdns.org
  Domains: dawitb.duckdns.org
  Expiry Date: ... (Valid)
  Certificate Path: /etc/letsencrypt/live/dawitb.duckdns.org/fullchain.pem
  Private Key Path: /etc/letsencrypt/live/dawitb.duckdns.org/privkey.pem
```

![Output of `certbot certificates` showing the valid Let’s Encrypt certificate](img/04_certbot_certificates.png)


---

## 7. Test from Windows browser

1. Open Chrome, Edge or Firefox on Windows.
2. Go to:

```
https://dawitb.duckdns.org
```

3. You should see:
   - The **padlock icon** (secure connection)
   - **No “Not secure” warning**
   - The certificate issued by **Let’s Encrypt**

![](img/05_browser_https_success.png)
*(Windows browser showing https://dawXXX.duckdns.org with the green/lock secure icon and no security warning)*

---

## 8. View certificate details (optional but recommended)

Click the padlock → Connection is secure → Certificate is valid.

You should see:
- Issued by: Let’s Encrypt
- Issued to: dawXXX.duckdns.org

![](img/06_certificate_details_letsencrypt.png)
*(Certificate details window showing Let’s Encrypt as the issuer)*

---

## 9. Automatic renewal

Let’s Encrypt certificates last 90 days. Certbot installs a systemd timer to renew them automatically.

Test renewal with:

```bash
sudo certbot renew --dry-run
```

![](img/07_certbot_renew_dryrun.png)
*(Successful dry-run of certificate renewal)*

---

## 10. Summary of what was done

| Step | Action                                      | Result                                      |
|------|---------------------------------------------|---------------------------------------------|
| 1    | Created free domain on DuckDNS              | dawXXX.duckdns.org                          |
| 2    | Installed Certbot                           | Ready to request certificates               |
| 3    | Obtained Let’s Encrypt certificate          | Trusted certificate installed               |
| 4    | Apache automatically configured             | HTTPS working                               |
| 5    | Accessed from Windows browser               | Secure connection (no manual trust needed)  |

---

## 11. Conclusion

It is possible (and relatively easy) to obtain a free, publicly trusted certificate using Let’s Encrypt together with a free dynamic DNS service such as DuckDNS.  

Unlike the self-signed OpenSSL certificate used in the previous practice, this certificate is automatically trusted by Windows browsers, so users do not need to perform any manual trust action.

---

## How I completed this task

1. Created a free DuckDNS domain containing my initials (DAWXXX).
2. Installed Certbot on the Apache server.
3. Requested and installed a Let’s Encrypt certificate.
4. Verified the secure connection from a Windows browser.
5. Took the required screenshots and inserted them in the placeholders above.

**Domain used:** `dawXXX.duckdns.org`  
**Certificate Authority:** Let’s Encrypt  
**Result:** HTTPS works without any “Not secure” warning.
