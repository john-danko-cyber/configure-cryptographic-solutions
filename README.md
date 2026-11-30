# Configure Cryptographic Solutions

A CompTIA Security+ course lab (3.3.14 Applied Live Lab: Configure Cryptographic Solutions) completed in a provided virtual environment. I deployed the Structureality enterprise root certificate to a Debian host, checked a TLS certificate chain, requested a web server certificate, enabled EFS on a folder, and published a SHA-256 hash for a software download.

## Summary

Acting as an administrator for the Structureality lab network, I configured cryptographic controls on several lab computers: ADMIN, NODE (Debian), PC, and the intranet web server.

On ADMIN I opened the local computer Certificates console (certlm), exported the Structureality LLC Enterprise Root CA certificate from Trusted Root Certification Authorities as Base-64 encoded X.509, and saved it as `structureality-root.crt`. I used WinSCP to copy that file to `/tmp` on NODE, then ran `sudo cp /tmp/structureality-root.crt /usr/local/share/ca-certificates/` and `sudo update-ca-certificates`, which reported "1 added, 0 removed; done."

To check that NODE would trust a site issued by that CA, I used `openssl s_client` to connect to tickets.structureality.com. The output showed a certificate chain for CN=tickets.structureality.com issued by Structureality LLC Enterprise Root CA. On ADMIN I started a Wireshark capture with the capture filter `port 443 && host 10.1.16.2` so I could watch the traffic to that host on port 443.

On PC I requested a machine certificate through certificate enrollment. On the Subject tab I set the common name to CN=dev.structureality.com and added a DNS subject alternative name for dev.structureality.com. The lab required the Web Server (Secure) template from AD CS.

On ADMIN I created `C:\CREDS` and, in Advanced Attributes, turned on Encrypt contents to secure data so new files in that folder would be protected with EFS. I then created a New Text Document in the folder.

On the intranet web server I hashed the published installer with `Get-FileHash C:\inetpub\wwwroot\wazuh-agent-4.14.0-1.msi -Algorithm SHA256`. The SHA-256 value was `9A981846041BD289125C35ABA5921FFCB6444D4C3C19326CB17AE37A684BFD6E`. I updated `C:\inetpub\wwwroot\index.php` so the download link pointed to `wazuh-agent-4.14.0-1.msi` and the page showed that hash, then confirmed the change on the published User Portal at updates.ad.structureality.com.

## My Role

I completed this hands-on in CompTIA's lab on November 30, 2026. I exported and deployed a root CA certificate, reviewed a TLS certificate chain, requested a web server certificate with a DNS SAN, enabled EFS on a folder, and published a SHA-256 hash next to a software download. ADMIN, NODE, PC, the intranet server, and the Structureality names in this write-up are part of the course lab, not a real workplace or my own network. The write-up is my own.

## Evidence

### Export the enterprise root CA

On ADMIN I opened certlm, went to Certificates (Local Computer), Trusted Root Certification Authorities, Certificates, and selected Structureality LLC Enterprise Root CA. I right-clicked it and chose All Tasks, then Export.

![certlm Trusted Root Certification Authorities, with All Tasks, Export selected on Structureality LLC Enterprise Root CA](screenshots/01-certlm-export-menu.png)

### Base-64 encoded X.509

In the Certificate Export Wizard I chose Base-64 encoded X.509 (.CER) as the export format.

![Certificate Export Wizard Export File Format page with Base-64 encoded X.509 selected](screenshots/02-export-base64.png)

### Save as structureality-root.crt

I saved the certificate in Documents with the file name `structureality-root.crt`, so the file would use a .crt extension that the Linux trust store expects.

![Save As dialog with the file name structureality-root.crt and type Base64 Encoded X.509](screenshots/03-save-as-crt.png)

### Export successful

The wizard reported that the export was successful. The settings showed Export Keys set to No and the file format Base64 Encoded X.509 (*.cer). The file path starts with `C:\Users\Jaime\`, which matches the Documents folder I used in the previous step.

![Certificate Export Wizard completion page with a dialog stating The export was successful](screenshots/04-export-successful.png)

### Copy the certificate to NODE with WinSCP

I used WinSCP to upload the certificate to NODE. The upload dialog shows the remote path `/tmp/structureality-root.crt`, with the transfer type set to Binary.

![WinSCP upload dialog targeting /tmp/structureality-root.crt on the remote host](screenshots/05-winscp-upload-tmp.png)

### Install the root certificate on NODE

On NODE I copied the file into the local CA directory and updated the trust store:

```
sudo cp /tmp/structureality-root.crt /usr/local/share/ca-certificates/
sudo update-ca-certificates
```

`update-ca-certificates` reported "1 added, 0 removed; done."

![NODE terminal showing sudo cp into /usr/local/share/ca-certificates and update-ca-certificates reporting 1 added](screenshots/06-update-ca-certificates.png)

### Certificate chain for tickets.structureality.com

I used `openssl s_client` on NODE to connect to tickets.structureality.com. The output showed CONNECTED and this certificate chain: the leaf certificate has CN=tickets.structureality.com, Organization Structureality LLC, OU=MIS, and a location of Chicago, Illinois. The issuer is Structureality LLC Enterprise Root CA. The public key is RSA 2048-bit, the signature algorithm is RSA-SHA256, and the certificate is valid from December 30, 2025, to December 28, 2034 (times shown in GMT).

![openssl s_client output showing the tickets.structureality.com certificate chain issued by Structureality LLC Enterprise Root CA](screenshots/07-openssl-s-client-chain.png)

### Wireshark capture filter

On ADMIN I opened Wireshark and set the capture filter to `port 443 && host 10.1.16.2` so the capture would be limited to TLS traffic to that host.

![Wireshark start page with the capture filter port 443 && host 10.1.16.2](screenshots/08-wireshark-capture-filter.png)

### Capture started

I started the capture on the Ethernet interface. The window title shows Capturing from Ethernet (port 443 && host 10.1.16.2), and the status bar shows a live capture in progress.

![Wireshark live capture started on Ethernet with the port 443 and host 10.1.16.2 filter](screenshots/09-wireshark-capture-started.png)

### Web server certificate subject and SAN

On the PC computer I requested a certificate through enrollment. The lab required the Web Server (Secure) template. In Certificate Properties, on the Subject tab, I set the subject common name to CN=dev.structureality.com and added a DNS subject alternative name for dev.structureality.com.

![Certificate Properties Subject tab with CN=dev.structureality.com and a DNS SAN of dev.structureality.com](screenshots/10-web-server-cn-and-san.png)

### Create C:\CREDS

Back on ADMIN I created the `C:\CREDS` folder. File Explorer shows it on Local Disk (C:), dated 11/30/2026 12:15 PM.

![File Explorer on Local Disk C: with the new CREDS folder selected](screenshots/11-efs-creds-folder.png)

### Enable EFS on C:\CREDS

I opened the folder's Advanced Attributes and checked Encrypt contents to secure data, so new files in `C:\CREDS` would be encrypted with EFS.

![Advanced Attributes dialog for CREDS with Encrypt contents to secure data checked](screenshots/12-efs-encrypt-contents.png)

### New file in the encrypted folder

I created a New Text Document in `C:\CREDS`, dated 11/30/2026 12:17 PM, so a new file would be created in the folder after EFS was turned on.

![File Explorer view of C:\CREDS showing a New Text Document dated 11/30/2026 12:17 PM](screenshots/13-efs-new-text-document.png)

### Update the published hash in index.php

I computed the installer hash in PowerShell with:

```
Get-FileHash C:\inetpub\wwwroot\wazuh-agent-4.14.0-1.msi -Algorithm SHA256
```

The SHA-256 value was `9A981846041BD289125C35ABA5921FFCB6444D4C3C19326CB17AE37A684BFD6E`. I do not have a screenshot of that command. In Notepad++ I edited `C:\inetpub\wwwroot\index.php` so lines 68 and 69 point to `wazuh-agent-4.14.0-1.msi` and show that hash, with a note to verify the file before executing it.

![Notepad++ editing C:\inetpub\wwwroot\index.php, with the Wazuh agent download link and SHA-256 hash updated](screenshots/14-index-php-edited.png)

### Confirm the hash on the published page

I opened the Structureality User Portal at updates.ad.structureality.com. The page now shows the Wazuh IDS download instruction, the link, and the same SHA-256 hash: `9A981846041BD289125C35ABA5921FFCB6444D4C3C19326CB17AE37A684BFD6E`.

![Structureality User Portal page at updates.ad.structureality.com showing the updated Wazuh agent SHA-256 hash](screenshots/15-published-page.png)

## Skills Demonstrated

- Exporting a root CA certificate from the Windows Certificates console as Base-64 encoded X.509
- Copying a certificate to a Linux host with WinSCP and installing it with update-ca-certificates
- Reviewing a TLS server certificate chain with openssl s_client
- Setting a Wireshark capture filter for HTTPS traffic to a specific host
- Requesting a web server certificate and setting both a common name and a DNS subject alternative name
- Enabling Encrypting File System (EFS) on a Windows folder
- Computing a SHA-256 file hash with PowerShell Get-FileHash and publishing it next to a download link

## Key Concepts

- A root CA certificate is a trust anchor. Installing it in a host's trust store, such as with update-ca-certificates on Linux, lets that host validate certificates issued by the CA.
- openssl s_client shows the certificate chain a TLS server presents, including the subject, issuer, key type, and validity period.
- A web server certificate should match the name clients use to reach the site. The common name identifies the subject, and a DNS subject alternative name (SAN) is the name used for hostname checking.
- EFS encrypts files on a Windows volume so their contents stay protected on disk. Turning on Encrypt contents to secure data on a folder applies that protection to files created in the folder.
- A published SHA-256 hash lets users verify that a downloaded file, such as an installer, has not been changed. Get-FileHash computes that digest in PowerShell.

## Tools Used

- Certificates MMC (certlm) and Certificate Export Wizard
- WinSCP
- Linux shell on NODE (cp, update-ca-certificates)
- OpenSSL (openssl s_client)
- Wireshark
- Certificate enrollment and Certificate Properties
- File Explorer (Advanced Attributes, EFS)
- PowerShell (Get-FileHash)
- Notepad++
- Web browser
- ADMIN, NODE, PC, and intranet (MS) lab virtual machines

## Disclaimer

This is a CompTIA Security+ course lab in a provided virtual environment. ADMIN, NODE, PC, the intranet server, Structureality LLC, and the Structureality host and user names are part of the training lab. The screenshots and write-up document my own work in that lab; they do not represent a real production network or employer.
