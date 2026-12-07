# SOC Analyst Academy

A responsive, static SOC learning and practice site designed for GitHub Pages.

## Contents

- **10,000 multiple-choice questions** across SOC foundations, Linux, Windows, networking, logs, SIEM, Wazuh, Suricata, endpoint security, incident response, detection engineering, identity, cloud, web security and evidence handling.
- **9,000 command-centred questions** built around the 125-command handbook. Commands appear directly in question stems and are assessed in investigation context.
- Answer feedback, explanations, incorrect-answer review, topic and difficulty filters, sequential or shuffled practice.
- Searchable command handbook with copyable commands.
- Local progress tracking and JSON export.

## Question-bank design note

The original 1,000-question foundation is retained. The expanded bank adds 9,000 command-centred items (72 assessment framings for each of 125 handbook commands). These test command purpose and appropriate SOC use in varied contexts. They are structured practice variations, not 9,000 unrelated real-world incident narratives. Use the handbook and official tool documentation to verify version-specific syntax before running commands.

## Run locally

Open `index.html` in a browser. No build step, package manager, backend, account or external API is required.

## Deploy or update GitHub Pages

Commit and push the project files to the repository's `main` branch. GitHub Pages should be configured to deploy from `main` and `/ (root)`.

## Progress and privacy

Progress is stored in the current browser's local storage. It does **not** automatically sync between devices or browsers. Use the Export progress button to save a JSON copy. No account or remote tracking is implemented.

## Safety and accuracy

Commands are educational examples. Review placeholders, privileges, operating-system version and change-control requirements before execution. Prefer read-only triage first, preserve evidence, and do not run destructive or containment actions without authorisation and impact assessment. A detection is not proof of compromise.
