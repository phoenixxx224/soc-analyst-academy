# SOC Analyst Academy

A static, GitHub Pages-compatible SOC learning and practice website.

## What's included
- 1,000 multiple-choice questions across SOC foundations, networking, logs, Windows, Linux, SIEM, Wazuh, Suricata, endpoint security, malware, MITRE ATT&CK, detection engineering, incident response, vulnerability management, identity, cloud and web security.
- Wrong-answer feedback with the correct answer and explanation.
- Correct-answer feedback with an optional explanation reveal.
- Topic and difficulty filters, sequential or shuffled practice, and review of incorrect questions.
- A searchable command handbook covering Linux, networking, Windows, Wazuh, Suricata and evidence handling.
- Browser-local progress tracking and JSON export.

## Run locally
Open `index.html` in a modern browser. No build step or server is required.

## Publish with GitHub Pages
1. Create a GitHub repository, for example `soc-analyst-academy`.
2. Upload `index.html`, `questions.js`, `commands.js` and this README to the repository root.
3. In GitHub, open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**.
5. Select `main` and `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site. The URL will be shown in the Pages settings.

For a custom domain, add it in the Pages settings and configure the DNS records requested by GitHub.

## Progress and cross-device access
Progress is stored in the browser's local storage on the device being used. It does not automatically sync between devices. Use **My progress → Export progress JSON** to back it up. Import/sync is not included in this static version because that would require a backend or a connected storage service.

## Important learning note
The 1,000 items are generated from 100 core learning objectives, with multiple question framings for repeated retrieval practice. Treat them as practice prompts, not as a substitute for vendor documentation, formal training, current threat intelligence or your organisation's procedures. Validate version-specific commands and all operational actions before use.

## Safety
Only run commands and security tests against systems you own or are explicitly authorised to assess. Some commands are read-only; others can alter services, access controls, evidence or production availability.
