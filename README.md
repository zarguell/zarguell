# Zach Arguelles

Cybersecurity engineer in Washington, DC. I work across vulnerability research, detection and threat intelligence, exposure and lifecycle management, and AI/agentic security tooling, and I build public tools across Python, TypeScript, Go, and Cloudflare Workers.

## Capabilities

- **Vulnerability research across native, managed, and web layers.** Reconstructs patches, reproduces bugs, and maps detection coverage across C/C++/asm runtimes, HTTP/2, classic ASP.NET, and Ruby. Representative work: [Java4Shell](https://www.arguelles.me/blog/java4shell/) (OpenJDK patch reconstruction and Intel SDE repro) and [NemesIIS](https://www.arguelles.me/blog/nemesiis/) (ASP.NET request walkthrough and log-coverage analysis). More on the [blog](https://www.arguelles.me/blog/).
- **Detection engineering and threat intelligence.** Builds and operates [Tia N. List](https://zarguell.github.io/tia-n-list/) ([source](https://github.com/zarguell/tia-n-list)): hourly story ingestion and timelines, KEV deadline board and enrichment, vendor patch trackers, ATT&CK coverage, Sigma/SPL/KQL/YARA detections, and daily STIX snapshots, driven by an agent harness behind a static site generator.
- **Exposure and vulnerability lifecycle management.** Built [EOL Tracker](https://zarguell.github.io/eoltracker/) ([source](https://github.com/zarguell/eoltracker)), a live catalog publishing JSON, Atom/RSS/iCal, and OpenEoX feeds with provenance on every milestone. Maintains [STIGUI](https://zarguell.github.io/stigui/) ([source](https://github.com/zarguell/stigui)), a browser-based DISA STIG viewer and checklist editor with CKL/CKLB import/export, eMASS legacy CKL export, release diffs, and STIG, CIS, and CISA baseline libraries (maintained fork).
- **AI and agentic security tooling.** Statically analyzed the [ARTEX AI pentest framework](https://www.arguelles.me/blog/artex-ai-pentesting/): surviving copies and forks, a removed authorization guard, a backdoored Docker image, and defender hunts. Built [Polyglot](https://github.com/zarguell/polyglot), a secure application starter (FastAPI, Postgres, OIDC SSO, RBAC, background worker) with an agent-oriented development workflow and tests.
- **Application security tooling and cross-stack shipping.** Built [php2shell-scanner](https://github.com/zarguell/php2shell-scanner), a non-destructive detector for CVE-2026-109618/109619 with version fingerprinting, a session-write oracle, a Docker lab, and a test suite. Built [Phish Monger](https://phishmonger.useast01.workers.dev/) ([source](https://github.com/zarguell/phishmonger)), a client-side phishing training app (React/TypeScript, Tauri, Cloudflare Workers) with MITRE ATT&CK technique mapping and NIST Phish Scale scoring. Works across Python, TypeScript, Go, and Cloudflare Workers.

## Prototypes and experiments

- **[open-easm](https://github.com/zarguell/open-easm)** and **[openexposuremanagement](https://github.com/zarguell/openexposuremanagement)** are early prototypes, not production-ready platforms or adopted products.
- The rest of my repos include homelab automation, small apps, and non-security experiments.

## Contact

- Web: [arguelles.me](https://www.arguelles.me/) · [Blog](https://www.arguelles.me/blog/) · [RSS](https://www.arguelles.me/rss.xml)
- LinkedIn: [linkedin.com/in/zarguell](https://www.linkedin.com/in/zarguell/)
