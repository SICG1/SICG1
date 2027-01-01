<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Watch, detect, respond. A calm field of marks: one of them is out of the ordinary and the others turn towards it.">
</picture>
</p>

I'm Sebastián Cifuentes. I lead cybersecurity operations at **Cut Security by Grupotech**, in Chile. I work on detection, SIEM with Wazuh, penetration testing, ISO&nbsp;27001 and the Chilean cybersecurity and data protection laws. I hold the [ISO&nbsp;27001 lead auditor certificate](https://www.credly.com/badges/2259de59-f49e-4657-a9c9-a1b1d7890532/public_url) of Capacitación USACH, Chile. I also fix bugs in security tools and report the vulnerabilities I find.

**Languages:** I speak Spanish and welcome messages and meetings in any language, supported by real-time speech and text translation models.

<p>
<a href="https://www.linkedin.com/in/sebastiansicg/"><img src="assets/linkedin.svg" height="48" alt="Connect with me on LinkedIn"></a>
</p>

### Security advisories and recognition

- **[ClaveÚnica SDK](https://github.com/digital-gob-cl/cu-sdk)**, the official library of the Chilean government to add the national digital identity login to a website. I sent two reports in private, and the team has published a change for every point in both. The full reports stay private for now.
  - First report, 26 December 2026: a cookie planted from another subdomain could leave a person inside a session that was not theirs, a request could stall Python servers, and the example hosts had two problems. [Version 0.2.0](https://github.com/digital-gob-cl/cu-sdk/blob/main/RELEASES.md#020) fixed them. I repeated my tests on that version, and what I reported is fixed.
  - Second report, 30 December 2026: I reviewed version 0.2.0 in full and sent 15 patches, tested on Linux, Windows and macOS, that fix what I found.
    - The most serious point was a software supply chain attack through an unclaimed package name, similar to dependency confusion ([MITRE ATT&CK T1195.001](https://attack.mitre.org/techniques/T1195/001/)). On macOS with Bun, whoever registered that name could run code inside the application: steal keys, accept false identities or encrypt files, as ransomware does ([T1486](https://attack.mitre.org/techniques/T1486/)). High severity, by my own estimate: CVSS 4.0 7.7 and CVSS 3.1 7.5. I showed the code execution in a lab with a harmless package. I did not run ransomware, and I know of no real case. 😉
    - A person who read an unused callback address, for example in a proxy log, could finish that login as someone else.
    - The team reserved the package name that same morning, and [version 0.2.1](https://github.com/digital-gob-cl/cu-sdk/blob/main/RELEASES.md#021), with a change for every point, came out that day.
  - [Version 0.2.2](https://github.com/digital-gob-cl/cu-sdk/blob/main/RELEASES.md#022), 31 December 2026, is the team's own hardening: another subdomain can no longer interrupt a login in progress, the client refuses an ID or a secret with control characters, and the text of a Python identity no longer shows the RUN or the names. It is the current version, so update to it if you use the SDK.
  - The team credits me in the notes of 0.2.0 and 0.2.1, and in its **[hall of fame](https://github.com/digital-gob-cl/cu-sdk/blob/main/SECURITY.md#sal%C3%B3n-de-la-fama)**.
- **[macOS Security Compliance Project](https://github.com/usnistgov/macos_security)**, from NIST: the SCAP content that checks a Mac against a benchmark used the recommended values instead of the ones that benchmark sets. With the DISA STIG for macOS 27, it accepted a limit of 6 failed login attempts, and that benchmark allows 3. It now uses the values and the severity of the selected benchmark. A NIST maintainer reviewed my fix, added the last two severities and merged it. [#915](https://github.com/usnistgov/macos_security/pull/915)
- **[Wapiti](https://github.com/wapiti-scanner/wapiti)**, a web vulnerability scanner: a scanned website could make a `curl` command in the report upload a local file from the computer of the person who runs it. I reported it in private, and it was fixed the same day. [GHSA-pc3p-rh7c-jj25](https://github.com/wapiti-scanner/wapiti/security/advisories/GHSA-pc3p-rh7c-jj25)

I have sent dozens of other reports in private to vendors and open source projects. I add each one here once its fix is public.

### Penetration testing and vulnerability research

More than 70 documented findings, 13 of them critical and more than 20 high. I count penetration tests and the vulnerabilities that a vendor or a project confirmed. Client names and details stay private.

- **Penetration tests**: 44 findings in external, internal, web and API tests. 13 critical, 14 high, 10 medium, 3 low and 4 informational.
- **What they include**: credentials in plain text, databases and admin consoles open to the internet, services without authentication, visible source code, and software with known vulnerabilities.
- **What the client receives**: an executive report and a technical one, with the evidence, the severity and the fix for each finding. When the client asks for it, I test again after the fixes.

### Merged contributions

As of 31 December 2026, 33 pull requests in 20 projects, counting the NIST one above:

- **[OWASP Web Security Testing Guide](https://github.com/OWASP/wstg)**, the reference for testing web applications. [#1912](https://github.com/OWASP/wstg/pull/1912) · [#1917](https://github.com/OWASP/wstg/pull/1917) · [#1920](https://github.com/OWASP/wstg/pull/1920) · [#1921](https://github.com/OWASP/wstg/pull/1921) · [#1922](https://github.com/OWASP/wstg/pull/1922)
  - SQL injection: payloads that current databases reject now work.
  - Malicious file uploads: the web shell, Java and ZIP examples run as written.
  - Client side: I ran the examples in Chromium, Firefox and WebKit, and fixed the ones that did nothing.
  - Rate limits: how variants of a path bypass them, and how to confirm it.
- **[CISO Assistant](https://github.com/intuitem/ciso-assistant-community)**, a governance, risk and compliance platform: a locked assessment no longer changes when it is synced to actions, and the Chilean Cybersecurity Framework Law (Law 21.663) is now a framework that anyone can assess against. [#5714](https://github.com/intuitem/ciso-assistant-community/pull/5714) · [#5715](https://github.com/intuitem/ciso-assistant-community/pull/5715)
- **[Vaultwarden](https://github.com/dani-garcia/vaultwarden)**, a password server: rate limits count an IPv6 /64 as one client, so changing address no longer resets them. [#8156](https://github.com/dani-garcia/vaultwarden/pull/8156)
- **[testssl.sh](https://github.com/testssl/testssl.sh)**, which checks TLS servers: the size of the ephemeral DH key counts for the rating again, and insecure redirects are found in more cases. [#3292](https://github.com/testssl/testssl.sh/pull/3292) · [#3293](https://github.com/testssl/testssl.sh/pull/3293)
- **[Nuclei templates](https://github.com/projectdiscovery/nuclei-templates)**: two templates that missed vulnerable servers, because of the case of a header, now match. [#18806](https://github.com/projectdiscovery/nuclei-templates/pull/18806)
- **[Artemis](https://github.com/CERT-Polska/Artemis)**, the scanner of CERT Polska: it now reads login forms correctly on pages that redirect, and a limit below one request per second no longer turns the limit off in port scanning and crawling. [#3808](https://github.com/CERT-Polska/Artemis/pull/3808) · [#3810](https://github.com/CERT-Polska/Artemis/pull/3810)
- **[Wapiti](https://github.com/wapiti-scanner/wapiti)**, a web vulnerability scanner: it no longer reports a missing `X-Frame-Options` when `frame-ancestors` already protects the page. [#974](https://github.com/wapiti-scanner/wapiti/pull/974)
- **[mitmproxy](https://github.com/mitmproxy/mitmproxy)**, an intercepting proxy for web traffic: the console now highlights the focused row in the flow list, and intercepted DNS flows get their color. [#8752](https://github.com/mitmproxy/mitmproxy/pull/8752)
- **[PayloadsAllTheThings](https://github.com/swisskyrepo/PayloadsAllTheThings)**, a reference of payloads for web testing: the Python payloads that called a function that does not exist now run. [#899](https://github.com/swisskyrepo/PayloadsAllTheThings/pull/899)
- **[ForensicArtifacts](https://github.com/ForensicArtifacts/artifacts)**, definitions of digital evidence: the Windows paths of Firefox and Symantec are correct. [#704](https://github.com/ForensicArtifacts/artifacts/pull/704)
- **[pefile](https://github.com/erocarrera/pefile)**, which reads Windows executables: `dump_dict()` now includes the forwarded libraries of bound imports. [#757](https://github.com/erocarrera/pefile/pull/757)
- **[ARTEX](https://github.com/BaaRai/ARTEX)**, an AI penetration testing system: live streams no longer skip events and end when the server stops, the next model profile is tried when a request is too large, the server takes its port before it opens the data stores, settings keep unsaved input, and idle tasks make fewer database queries. [#2293](https://github.com/BaaRai/ARTEX/pull/2293) · [#2294](https://github.com/BaaRai/ARTEX/pull/2294) · [#2295](https://github.com/BaaRai/ARTEX/pull/2295) · [#2297](https://github.com/BaaRai/ARTEX/pull/2297) · [#2298](https://github.com/BaaRai/ARTEX/pull/2298) · [#2299](https://github.com/BaaRai/ARTEX/pull/2299)
- **[Alderson](https://github.com/divergentlabsxyz/alderson)**, a security sidecar: it did not start with the pinned version of ONNX Runtime, so I updated it. [#2](https://github.com/divergentlabsxyz/alderson/pull/2)
- **[DefectDojo](https://github.com/DefectDojo/django-DefectDojo)**, a vulnerability management platform: a report exports only the findings of the page it was opened from. [#17333](https://github.com/DefectDojo/django-DefectDojo/pull/17333)
- **[MISP taxonomies](https://github.com/MISP/misp-taxonomies)**, shared labels for threat intelligence: a label in the NIS2 taxonomy is corrected. [#371](https://github.com/MISP/misp-taxonomies/pull/371)
- Developer tools: **[folium](https://github.com/python-visualization/folium)** escapes the dates of its timeline slider ([#2526](https://github.com/python-visualization/folium/pull/2526)) and can send request headers with its map tiles ([#2499](https://github.com/python-visualization/folium/pull/2499)), **[hadolint](https://github.com/hadolint/hadolint/pull/1316)** skips names that a shell cannot use as variables, **[mcp-proxy](https://github.com/punkpeye/mcp-proxy/pull/145)** has README examples that run, and **[Buzz](https://github.com/chidiwilliams/buzz/pull/1776)** has a corrected Spanish translation.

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

These pull requests are open and waiting for the maintainers. This is a selection of [all of them](https://github.com/search?q=author%3ASICG1+is%3Apr+is%3Aopen&type=pullrequests).

**Detection and response**

- **[Sigma](https://github.com/SigmaHQ/sigma)**: 14 rules match the doubled percent sign that Sysmon writes, and the AeDebug persistence rule matches the debugger command line. [#6862](https://github.com/SigmaHQ/sigma/pull/6862) · [#6864](https://github.com/SigmaHQ/sigma/pull/6864)
- **[MISP](https://github.com/MISP/MISP)**: Suricata rules for file names load and match, and URLs with a bracketed `://` are read. [#11454](https://github.com/MISP/MISP/pull/11454) · [#11455](https://github.com/MISP/MISP/pull/11455)
- **[OWASP ModSecurity](https://github.com/owasp-modsecurity/ModSecurity)**: excluding `XML` from a rule removes its XML targets. [#3866](https://github.com/owasp-modsecurity/ModSecurity/pull/3866)
- **[ClamAV](https://github.com/Cisco-Talos/clamav)**: reading short octal escapes in PDF strings. [#2031](https://github.com/Cisco-Talos/clamav/pull/2031)

**Testing and scanning**

- **[Nuclei templates](https://github.com/projectdiscovery/nuclei-templates)**: two CRLF injection templates that never matched now do. [#18815](https://github.com/projectdiscovery/nuclei-templates/pull/18815)
- **[Artemis](https://github.com/CERT-Polska/Artemis)**, the scanner of CERT Polska: support for the current version of `humble`. [#3809](https://github.com/CERT-Polska/Artemis/pull/3809)
- **[DependencyCheck](https://github.com/dependency-check/DependencyCheck)**: package versions that come from MSBuild properties, imported files or central package management are read, so the vulnerable .NET packages of those projects show up in the report. [#9041](https://github.com/dependency-check/DependencyCheck/pull/9041)
- **[OWASP pytm](https://github.com/OWASP/pytm)**, threat modeling as code: findings are escaped in reports, and elements out of scope are gray again. [#422](https://github.com/OWASP/pytm/pull/422) · [#423](https://github.com/OWASP/pytm/pull/423)

**Compliance and hardening**

- **[macOS Security Compliance Project](https://github.com/usnistgov/macos_security)**, from NIST: complete preference files. [#914](https://github.com/usnistgov/macos_security/pull/914)

**Developer tools**

- **Anthropic**: the action that reads long pull request threads, the Python Agent SDK, the cookbooks and the sandbox runtime. [#2250](https://github.com/anthropics/claude-code-action/pull/2250) · [#1757](https://github.com/anthropics/claude-agent-sdk-python/pull/1757) · [#1100](https://github.com/anthropics/claude-cookbooks/pull/1100) · [#1101](https://github.com/anthropics/claude-cookbooks/pull/1101) · [#972](https://github.com/anthropics/sandbox-runtime/pull/972)
- **[npm](https://github.com/npm/cli/pull/10561)**, **[Jest](https://github.com/jestjs/jest/pull/16785)**, **[TruffleHog](https://github.com/trufflesecurity/trufflehog/pull/5774)**, **[bat](https://github.com/sharkdp/bat/pull/4350)** and **[MDN in Spanish](https://github.com/mdn/translated-content/pull/41590)**.

### Reported issues

In **[Claude Code](https://github.com/anthropics/claude-code)**, each one with the steps to reproduce it:

- On Windows, Python scripts that print accented characters stop with an error in the Bash tool. [#120484](https://github.com/anthropics/claude-code/issues/120484)
- On Windows, file searches find nothing when the pattern has a folder and a backslash. [#120485](https://github.com/anthropics/claude-code/issues/120485)
- On Windows, a nested `AGENTS.md` is skipped when the drive letter changes case. [#120492](https://github.com/anthropics/claude-code/issues/120492)
- Two of the example settings files fail validation, so all of their protections are ignored. [#120486](https://github.com/anthropics/claude-code/issues/120486)
- Documentation: status line examples that print nothing on Windows, and background subagent reports that get lost. [#120488](https://github.com/anthropics/claude-code/issues/120488) · [#120493](https://github.com/anthropics/claude-code/issues/120493)

### Rapid response kits

**[cutsecurity-respuesta-rapida](https://github.com/SICG1/cutsecurity-respuesta-rapida)** helps you check your systems when a vulnerability starts being exploited. Each kit has a read-only checker, detection rules and a guide in Spanish.

### Training and competitions

- **ANCI National Cybersecurity Exercise 2026**, from the Chilean cybersecurity agency: 22nd of 321 teams, competing alone. [Certificate](https://hackrocks.com/certs/bad56563-f310-49b9-8f4f-309f3764d2bf)
- **CTF Llaitún 2026**: 10th of 177 active players, with a special mention as the best team of one person.
- **Courses and certifications, 2026**: Wazuh for Security Engineers, Fortinet NSE 1, Kaspersky Industrial CyberSecurity, and the ANCI course on incident response.
- **Degree**: higher technician in cybersecurity (AIEP, 2025), passed with highest distinction. I am studying cybersecurity engineering.
- **Member** of ASICI and of the Foro Nacional de Ciberseguridad.

### Contact

The best way to reach me is [LinkedIn](https://www.linkedin.com/in/sebastiansicg/). I am also on [X](https://x.com/sebastiansicg). I speak Spanish, and messages in English are welcome. For company services, visit [cutsecurity.cl](https://cutsecurity.cl).
