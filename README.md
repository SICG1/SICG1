<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Watch, detect, respond. A calm field of marks: one of them is out of the ordinary and the others turn towards it.">
</picture>
</p>

I'm Sebastián Cifuentes. I lead cybersecurity operations at **Cut Security by Grupotech**, in Chile. I work on detection, SIEM with Wazuh, penetration testing, ISO&nbsp;27001 and the Chilean cybersecurity and data protection laws. I also fix bugs in open source security tools and report the vulnerabilities I find.

<p>
<a href="https://www.linkedin.com/in/sebastiansicg/"><img src="assets/linkedin.svg" height="48" alt="Connect with me on LinkedIn"></a>
</p>

### Security advisories

- **[Wapiti](https://github.com/wapiti-scanner/wapiti)**, a web vulnerability scanner: a scanned website could make a `curl` command in the report upload a local file from the computer of the person who runs it. I reported it in private, and it was fixed the same day. [GHSA-pc3p-rh7c-jj25](https://github.com/wapiti-scanner/wapiti/security/advisories/GHSA-pc3p-rh7c-jj25)

Other reports are in private review with their maintainers. I add them here once a fix is public.

### Merged contributions

- **[mitmproxy](https://github.com/mitmproxy/mitmproxy)**, an intercepting proxy for web traffic: the console now highlights the focused row in the flow list, and intercepted DNS flows get their color. [#8752](https://github.com/mitmproxy/mitmproxy/pull/8752)
- **[OWASP Web Security Testing Guide](https://github.com/OWASP/wstg)**: I fixed and extended the test for rate limits that can be bypassed with variants of the path. [#1912](https://github.com/OWASP/wstg/pull/1912) · [#1917](https://github.com/OWASP/wstg/pull/1917)
- **[pefile](https://github.com/erocarrera/pefile)**, which reads Windows executables: `dump_dict()` now includes the forwarded libraries of bound imports. [#757](https://github.com/erocarrera/pefile/pull/757)
- **[ARTEX](https://github.com/BaaRai/ARTEX)**, an AI penetration testing system: live streams no longer skip events, the server takes its port before it opens the data stores, settings keep unsaved input, and idle tasks make fewer database queries. [#2295](https://github.com/BaaRai/ARTEX/pull/2295) · [#2293](https://github.com/BaaRai/ARTEX/pull/2293) · [#2297](https://github.com/BaaRai/ARTEX/pull/2297) · [#2298](https://github.com/BaaRai/ARTEX/pull/2298)
- **[Alderson](https://github.com/divergentlabsxyz/alderson)**, a security sidecar: it did not start with the pinned version of ONNX Runtime, so I updated it. [#2](https://github.com/divergentlabsxyz/alderson/pull/2)

<details>
<summary><b>See the mitmproxy change, before and after</b></summary>
<p></p>

Before, only two arrows marked the focused row:

<img src="assets/mitmproxy-before.png" width="100%" alt="The flow list of mitmproxy. Two arrows in the first column are the only sign of the focused row.">

After, the whole row has its own background:

<img src="assets/mitmproxy-after.png" width="100%" alt="The same flow list. The focused row now has a dark gray background.">

</details>

<details>
<summary><b>See the rate limit test in one picture</b></summary>
<p></p>
<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/rate-limit-dark.svg">
  <img src="assets/rate-limit-light.svg" width="480" alt="Two rows of 30 requests. With the same path, 5 pass. With 30 different forms of that path, all 30 pass.">
</picture>
</p>

Each bar is one request: solid if it passed, hollow if the limit blocked it. I ran the test on a local nginx, and it is part of [#1917](https://github.com/OWASP/wstg/pull/1917). When the path was normalized before counting, all 30 were blocked, because the limit was already used up.
</details>

### In review

These pull requests are open and waiting for the maintainers:

- **[CISO Assistant](https://github.com/intuitem/ciso-assistant-community)**, a governance, risk and compliance platform: the Chilean Cybersecurity Framework Law (Law 21.663) as a framework that anyone can assess against, and a fix for locked assessments. [#5715](https://github.com/intuitem/ciso-assistant-community/pull/5715) · [#5714](https://github.com/intuitem/ciso-assistant-community/pull/5714)
- **[Artemis](https://github.com/CERT-Polska/Artemis)**, the scanner of CERT Polska: request limits below one per second, support for the current version of `humble`, and login forms on pages that redirect. [#3808](https://github.com/CERT-Polska/Artemis/pull/3808) · [#3809](https://github.com/CERT-Polska/Artemis/pull/3809) · [#3810](https://github.com/CERT-Polska/Artemis/pull/3810)
- **[ClamAV](https://github.com/Cisco-Talos/clamav)**, the antivirus engine: reading short octal escapes in PDF strings. [#2031](https://github.com/Cisco-Talos/clamav/pull/2031)
- **[testssl.sh](https://github.com/testssl/testssl.sh)**, a TLS checker: the size of the ephemeral DH key counts for the rating again, and insecure redirects are found in more cases. [#3292](https://github.com/testssl/testssl.sh/pull/3292) · [#3293](https://github.com/testssl/testssl.sh/pull/3293)
- **[Vaultwarden](https://github.com/dani-garcia/vaultwarden)**, a password server: rate limits count an IPv6 /64 as one client. [#8156](https://github.com/dani-garcia/vaultwarden/pull/8156)
- **[DefectDojo](https://github.com/DefectDojo/django-DefectDojo)**, vulnerability management: a report exports only the findings of the page it was opened from. [#17333](https://github.com/DefectDojo/django-DefectDojo/pull/17333)
- Also in **[Jest](https://github.com/jestjs/jest/pull/16785)**, **[TruffleHog](https://github.com/trufflesecurity/trufflehog/pull/5774)**, **[hadolint](https://github.com/hadolint/hadolint/pull/1316)**, **[MISP taxonomies](https://github.com/MISP/misp-taxonomies/pull/371)**, **[Wapiti](https://github.com/wapiti-scanner/wapiti/pull/974)** and [others](https://github.com/search?q=author%3ASICG1+is%3Apr+is%3Aopen&type=pullrequests).

### Rapid response kits

**[cutsecurity-respuesta-rapida](https://github.com/SICG1/cutsecurity-respuesta-rapida)** helps you check your systems when a vulnerability starts being exploited. Each kit has a read-only checker, detection rules and a guide in Spanish.

### Contact

The best way to reach me is [LinkedIn](https://www.linkedin.com/in/sebastiansicg/). I speak Spanish, and messages in English are welcome. For company services, visit [cutsecurity.cl](https://cutsecurity.cl).
