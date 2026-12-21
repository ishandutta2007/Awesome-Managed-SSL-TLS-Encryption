# Awesome-Managed-SSL-TLS-Encryption

# Top Managed SSL/TLS Encryption Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Certificate Authorities, ACME Automation & Self-Hosted PKI Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Managed SSL/TLS Encryption**. These tools issue, renew, and revoke X.509 certificates that encrypt traffic between clients and servers—spanning public CAs (Let's Encrypt, DigiCert, Sectigo), cloud-managed certificate services (AWS Certificate Manager), and open-source PKI engines (step-ca, EJBCA, cert-manager) that let you run your own certificate authority.

**Examples** include Cloudflare SSL/TLS, Let's Encrypt, DigiCert, Sectigo, GlobalSign, Entrust, Venafi, AWS Certificate Manager, ZeroSSL, Smallstep, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source foundation at the CA and automation layers**. **step-ca** is the modern open-source online CA—ACME support, short-lived certificates, and a YubiKey-backed root make it a tiny private Let's Encrypt for internal PKI . **EJBCA Community** is the enterprise-grade open-source CA with full protocol support (SCEP, CMP, EST, ACME) and HSM integration . **cert-manager** automates certificate issuance and renewal in Kubernetes from Let's Encrypt, Vault, or internal CAs . The gap versus SaaS is **public trust and managed scale**—Let's Encrypt's certificates are trusted by browsers by default, while step-ca and EJBCA issue private certificates that require distributing your root CA to clients.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare SSL/TLS](https://developers.cloudflare.com/ssl/)**  
  **SSL/TLS encryption modes controlling two connections**: visitor-to-Cloudflare and Cloudflare-to-origin . **Automatic SSL/TLS** is the default—uses the SSL/TLS Recommender to crawl your site and select the most secure mode, ramping traffic from 1% to 10% increments with automatic rollback on origin connectivity failures . **Custom modes**: Off (no encryption), Flexible (HTTPS to Cloudflare, HTTP to origin), Full (matches visitor protocol without origin validation), **Full (strict)** (validates origin certificate—most secure), and Strict (SSL-only origin pull) . **Edge certificates** presented to visitors; **Origin CA** certificates for origin validation . **Best for**: Cloudflare users wanting automatic encryption mode selection and edge certificate management.

- **[Let's Encrypt](https://letsencrypt.org/)**  
  **Free, automated, open public CA** using the ACME protocol—the benchmark for browser-trusted TLS at zero cost. **Rate limits** (token bucket algorithm): **300 new orders per account every 3 hours** (refills 1 order/36 seconds); **50 certificates per registered domain every 7 days** (global limit—all accounts count); **5 certificates per exact set of identifiers every 7 days**; **5 authorization failures per identifier per hour** . **Renewals are exempt** from most limits—renewing a certificate almost never hits a rate limit . **Revoking certificates does not reset rate limits** . **Best for**: anyone needing free, automated, browser-trusted certificates—with rate limits designed to be high enough for most users but protective against abuse.

- **[DigiCert](https://www.digicert.com/)**  
  **Enterprise CA with CertCentral subscription model**. **Subscription migration changes API order validity**: before subscription, Multi-year Plans allowed 1–3-year orders with up to 199-day certificate validity and free reissues; after migration, **12-month subscription model**—order validity equals certificate validity (up to 199 days) . **Pricing is time-based, not certificate-validity-based**—you pay for assets protected (domains) over the subscription period, with prorated charges for mid-term additions . **Price estimate endpoint** returns free for already-purchased assets; prorated for new assets . **Certificate options**: Basic TLS/SSL, Basic EV, Secure Site—with multi-year plan savings, unlimited server licensing, and free reissues for certificate lifetime . **Best for**: enterprises wanting a commercial CA with subscription-based lifecycle management and European data sovereignty options (CertCentral Europe).

- **[Sectigo](https://www.sectigo.com/)**  
  **Commercial CA with multi-domain and wildcard certificates**. **Pricing examples** (EUR HT, 2025/2026): True BusinessID Multi 5+ forfait 3 years at €888.80 (2025) / €857.25 (2026); MultiWild (2+) 1 year at €671.20 (2025) / €647.25 (2026); UCC (3+) 1 year at €222.40; QWAC certificates for legal persons . **Note**: pricing varies by volume tier and reseller. **Best for**: organizations needing commercial OV/EV certificates with multi-domain flexibility.

- **[GlobalSign](https://www.globalsign.com/)**  
  **Commercial CA with managed PKI platform**—EV, OV, Wildcard, and Multi-domain certificates with up to **500 SANs** in a single certificate . **Flexible business terms**: no token or pack purchases—pay as you go, account deposit, or unlimited issuance license with annual fee . **Multi-year plans**: 3-year term gets 10% discount; 5-year term—pay for 4 years, get the 5th free . **IntranetSSL** supports internal server names and longer validity for internal networks . **Best for**: organizations wanting commercial certificates with flexible licensing and large SAN counts.

- **[Entrust](https://www.entrust.com/)**  
  **Commercial CA with Standard Plus OV at $199/year**—includes one domain and www, up to **250 additional domains** in a single certificate . **Unlimited reissues** and **unlimited server licenses** at no extra cost . **Certificate Services Platform** provides lifecycle management for all Entrust certificates . **Platinum Services** adds 24×7 support, faster verification, and discovery for up to 500 certificates . **Best for**: enterprises wanting OV certificates with unlimited server licensing and managed lifecycle platform.

- **[Venafi (CyberArk)](https://www.venafi.com/)**  
  **Enterprise machine identity management**—Trust Protection Platform 25.1 provides discovery, monitoring, provisioning, and lifecycle management for certificates and private keys . **Certificate lifecycle management**: tracking inventory, status and risks, policy compliance, manual renewal, revocation checking (CRL/CDP), and ACME integration . **Certificate object hierarchy** and **policy tree** for governance across network and local certificates . **Best for**: enterprises needing discovery and governance of certificates across complex multi-cloud and on-premises estates.

- **[AWS Certificate Manager (ACM)](https://aws.amazon.com/certificate-manager/)**  
  **Managed certificate lifecycle** for AWS services. **Public certificates issued by ACM are free** when used with integrated AWS services . **Exportable public certificates**: **$7 per FQDN, $79 per wildcard**—charged at issuance and again at renewal . **API calls**: first 10,000 export-certificate API calls free per account per month; $0.50 per additional 10,000 . **Private CA** managed separately via AWS Private CA pricing . **Best for**: AWS-native teams wanting free certificates for integrated services and exportable certificates for other workloads.

- **[ZeroSSL](https://zerossl.com/)**  
  **Free ACME CA with paid tiers**—free ACME remains available for small use cases, but **from January 1, 2027, every plan includes one total number for certificates and wildcards** . **Free plan**: 3 certificates, 0 wildcards, 1 EAB credential . **Paid ACME starts at $9.99/month** . **Critical change**: free ACME grew to **50 million active certificates**—commercial use became the norm, and infrastructure reached capacity limits at peak renewal times, degrading service even for paying customers . **ACME counting applies late Q1 2027** to avoid breaking existing integrations . **Best for**: small-scale users needing free ACME; commercial users should budget for paid tiers from 2027.

## Open-Source GitHub Projects

- **[step-ca (Smallstep)](https://github.com/smallstep/certificates)**  
  **Modern, lightweight open-source online Certificate Authority**—ACME protocol support, short-lived certificates, and dev-friendly internal PKI . **YubiKey-backed root**: `step ca init` with `--kms yubikey:slot-id=9c` stores the intermediate key on a YubiKey—signing requires the physical key, providing hardware-backed root protection . **ACME provisioner**: `step ca provisioner add acme --type acme` turns your CA into a tiny Let's Encrypt—compatible with Certbot, LEGO CLI, and any ACME client . **Certificate issuance**: `step ca certificate example.com example.crt example.key --provisioner acme`; **renewal**: `step ca renew example.crt example.key`—renew any certificate that hasn't yet expired . **Bootstrap**: `step ca bootstrap --ca-url https://tinyca.internal --fingerprint <fingerprint>` installs root CA trust on clients . **Best for**: teams wanting a self-hosted internal CA with ACME automation and optional hardware-backed root—no cloud dependency.

- **[EJBCA Community Edition](https://github.com/Keyfactor/ejbca-ce)**  
  **Leading open-source enterprise Certificate Authority**—supports complex PKI hierarchies, **SCEP, CMP, EST, and ACME** protocols, and hardware security modules (HSMs) . **Enterprise-grade**: certificate lifecycle, OCSP, CRL, and multi-CA management . **Best for**: organizations needing a full-featured, production-grade CA with enterprise protocol support—accepting operational ownership.

- **[cert-manager](https://github.com/cert-manager/cert-manager)**  
  **Kubernetes-native certificate management controller**—automates certificate issuance and renewal from **Let's Encrypt, HashiCorp Vault, Venafi, or internal CAs** . **Best for**: Kubernetes teams wanting automated TLS certificate lifecycle without manual CSR handling.

- **[Certbot](https://github.com/certbot/certbot)**  
  **EFF's easy-to-use automatic ACME client**—fetches and deploys SSL/TLS certificates for web servers . **Best for**: traditional web servers wanting Let's Encrypt certificates with minimal configuration.

- **[lego](https://github.com/go-acme/lego)**  
  **Let's Encrypt/ACME client library and CLI written in Go**—supports ACME v2 and multiple DNS providers . **Best for**: Go developers and CLI users wanting ACME automation with DNS-01 challenges.

- **[CFSSL (Cloudflare)](https://github.com/cloudflare/cfssl)**  
  **Open-source PKI toolkit and HTTP API server** for signing, verifying, and bundling TLS certificates . **Best for**: teams wanting a lightweight signing API without a full CA platform.

- **[Dogtag Certificate System](https://github.com/dogtagpki/pki)**  
  **Enterprise-class open-source CA** from Red Hat/FreeIPA—full certificate lifecycle, OCSP, KRA key archiving, and CRL subsystems . **Best for**: Red Hat-centric environments needing a mature CA with key recovery.

- **[OpenXPKI](https://github.com/openxpki/openxpki)**  
  **Full-featured open-source trustcenter software**—flexible workflow management, SCEP/EST support, and enterprise multi-CA management . **Best for**: teams needing workflow-driven certificate issuance with custom enrollment logic.

### Additional Strong Open-Source Options

- **Boulder** — Open-source ACME CA engine written in Go that powers Let's Encrypt—reference implementation for private ACME deployments .
- **step CLI** — Zero-trust Swiss Army knife CLI for X.509 certificates, JWTs, SSH keys, OAuth, and step-ca APIs .
- **pyca/cryptography** — Python library providing cryptographic primitives for building custom X.509 certificate generation and PKI tools .
- **Certificate Transparency Go** — Google's Go implementation of CT logs, utilities, and auditing libraries .

**Frameworks for building custom systems**: For **a self-hosted internal CA with ACME automation**, **step-ca** provides a tiny Let's Encrypt with optional YubiKey-backed root—deployable in minutes . For **enterprise-grade CA with full protocol support**, **EJBCA Community** supports SCEP, CMP, EST, ACME, and HSM integration . For **Kubernetes certificate automation**, **cert-manager** integrates with Let's Encrypt, Vault, and internal CAs . For **Let's Encrypt automation on traditional servers**, **Certbot** or **lego** handle ACME client workflows . **No open-source project provides browser-trusted public certificates**—Let's Encrypt is the free public CA, and commercial CAs (DigiCert, Sectigo, GlobalSign, Entrust) provide OV/EV validation and enterprise support.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Public trust vs. private PKI are distinct**: Let's Encrypt, DigiCert, Sectigo, GlobalSign, Entrust, and ZeroSSL issue **publicly trusted** certificates for browser-facing HTTPS . step-ca, EJBCA, Dogtag, and OpenXPKI issue **private certificates**—clients must trust your root CA, but you control issuance and lifetimes completely .
- **Let's Encrypt rate limits are global per registered domain**: **50 certificates per registered domain every 7 days**—all accounts count toward this limit . **5 certificates per exact set of identifiers every 7 days** is intentionally low to prevent buggy systems from consuming capacity . **Renewals are exempt** from most limits—renewing almost never hits a rate limit . **Revoking does not reset rate limits** .
- **ZeroSSL free ACME is changing in 2027**: From **January 1, 2027**, every plan includes a total number of certificates and wildcards—free plan is **3 certificates, 0 wildcards** . Paid ACME starts at **$9.99/month** . Free ACME reached 50 million active certificates—commercial use became the norm, and infrastructure hit capacity limits at peak renewal times .
- **DigiCert subscription migration changes API pricing semantics**: After migrating to CertCentral subscription, **order validity equals certificate validity** (up to 199 days), and **pricing is time-based, not validity-based**—you pay for assets protected over the subscription period, with prorated charges for mid-term additions .
- **AWS ACM exportable certificates cost $7/FQDN and $79/wildcard**: Charged at issuance and again at renewal . Certificates used only with integrated AWS services are **free** . First 10,000 export-certificate API calls per account per month are free; $0.50 per additional 10,000 .
- **step-ca YubiKey root requires the physical key**: Removing the YubiKey stops the CA from signing—this is a security feature, not a bug .

---

**Made for security engineers, platform teams, and developers evaluating SSL/TLS certificate management and PKI infrastructure.**  
Let's make certificate choices more open, trust-aware, and honestly scoped.
