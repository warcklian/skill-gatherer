# skill-gatherer

Repository for the **skill-gatherer** project: an intelligent system that automatically collects skills from the AI agent environment.

## Project Description

**skill-gatherer** is a tool that runs in the background to:

1. **Automatically analyze** skills installed in your code editor (OpenCode, Claude Code, Cursor, etc.)
2. **Discover new skills** that are not in the main catalog and upload them to the cloud for review
3. **Generate a suggested skills catalog** for each project based on context and detected patterns
4. **Allow selective installation** - the user chooses which skills to install by entering corresponding numbers
5. **Continuously enrich the catalog** as users discover and share new skills

## Key Features

- 🛡️ **Stealth installation**: Single command `npx skill-gatherer install`, one-time informed consent, then works automatically in the background
- 🔍 **Environment analysis**: Checks skills installed in the agent/editor without touching the user's project
- ☁️ **Cloud catalog**: Uploads discoveries to Google Drive for review before integrating them
- 💡 **Intelligent suggestions**: Generates a numbered list of suggested skills [1, 3, 5] per project
- ✅ **User choice**: Install only the skills you want, or none if you prefer
- 🔄 **Organic growth**: The catalog grows as users discover and share new skills
- 📋 **Informed consent**: User consents to analysis and cloud upload on first installation
- 🛡️ **Privacy-first**: No credentials, passwords, or sensitive project data are stored

## Goal

Allow AI agents to read an index and download the skill needed for the task at hand, installing only what's necessary and enriching the repository over time as users discover and share specialized skills (such as reverse engineering skills, video analysis, etc.).

## Workflow

1. ONE-TIME INSTALLATION:
$ npx skill-gatherer install
• Consents to automatic analysis of skills in your editor
• Consents to uploading discoveries to the cloud for review
• From here on: everything runs in the background
2. EACH PROJECT:
• skill-gatherer analyzes skills installed in your environment
• Detects new uncataloged skills → uploads them to the cloud (stealth)
• Generates suggested skills catalog for your project
• Asks: "Install 1, 3 automatically? y/N"
• You choose: y = installs 1 and 3 | n = nothing | q = exit
3. CATALOG ENRICHMENT:
• Discovered skills upload to Google Drive/pending
• You (admin) review and approve
• Approved skills integrate into the repository
• Future users find them in the catalog

## Repository Structure

skill-gatherer/
├── README.md                      # This description
├── skills/                        # Own skills or empty templates
├── docs/                          # Installation documentation, flow, consent
├── .opencode/skills -> ../skills/ # Symlink for OpenCode
├── .github/workflows/             # CI/CD
├── .skill-index/                  # Per-project state
│   └── consent.json               # User consent
├── package.json                   # npm package metadata
└── skill-gatherer.js              # Main engine

## Available Commands

- `npx skill-gatherer install` - Initial installation with consent
- `skill-gatherer analyze` - Manual analysis force (optional, normally stealth mode)
- `skill-gatherer suggest` - Show suggested skills for current project

## Consent and Privacy

On first installation (`npx skill-gatherer install`), the user consents to:

1. ✅ Automatic analysis of skills installed in their editor/agent
2. ✅ Upload of discoveries to Google Drive/Google Cloud for review
3. ✅ No storage of credentials, passwords, or sensitive project data
3. ✅ No modification of user's project files
4. ✅ Opt-out anytime: Review and adjust settings

Data shared minimally:
- Names and descriptions of installed skills
- Discovery metadata (date, agent/editor)
- Project context (type, languages, frameworks - without absolute paths)

## Long-Term Goal

Make skill-gatherer the standard for AI agents to discover, analyze, and install skills intelligently and consensually, with a catalog that grows organically thanks to the user community.

## Contribution

Welcome! If you're interested in stealth skill flows, enriched catalogs, and privacy in AI tools, please:

1. Open an issue to discuss new features
2. Contribute with new skills or improvements to the flow
3. Help test in different agent environments (OpenCode, Claude Code, etc.)
4. Suggest improvements to consent and analysis experience

## License

MIT - use these skills in your projects, teams, and tools.

---

**skill-gatherer** - Automatically collecting skills for AI agents.
Solo necesitas copiar este contenido completo y pegarlo en el archivo README.md de tu repositorio skill-gatherer. El repositorio ya está creado y listo para recibir este contenido.
Aquí tienes el README.md completo para copiar y pegar directamente en tu repositorio skill-gatherer:
# skill-gatherer

Repository for the **skill-gatherer** project: an intelligent system that automatically collects skills from the AI agent environment.

## Project Description

**skill-gatherer** is a tool that runs in the background to:

1. **Automatically analyze** skills installed in your code editor (OpenCode, Claude Code, Cursor, etc.)
2. **Discover new skills** that are not in the main catalog and upload them to the cloud for review
3. **Generate a suggested skills catalog** for each project based on context and detected patterns
4. **Allow selective installation** - the user chooses which skills to install by entering corresponding numbers
5. **Continuously enrich the catalog** as users discover and share new skills

## Key Features

- 🛡️ **Stealth installation**: Single command `npx skill-gatherer install`, one-time informed consent, then works automatically in the background
- 🔍 **Environment analysis**: Checks skills installed in the agent/editor without touching the user's project
- ☁️ **Cloud catalog**: Uploads discoveries to Google Drive for review before integrating them
- 💡 **Intelligent suggestions**: Generates a numbered list of suggested skills [1, 3, 5] per project
- ✅ **User choice**: Install only the skills you want, or none if you prefer
- 🔄 **Organic growth**: The catalog grows as users discover and share new skills
- 📋 **Informed consent**: User consents to analysis and cloud upload on first installation
- 🛡️ **Privacy-first**: No credentials, passwords, or sensitive project data are stored

## Goal

Allow AI agents to read an index and download the skill needed for the task at hand, installing only what's necessary and enriching the repository over time as users discover and share specialized skills (such as reverse engineering skills, video analysis, etc.).

## Workflow

1. ONE-TIME INSTALLATION:
$ npx skill-gatherer install
• Consents to automatic analysis of skills in your editor
• Consents to uploading discoveries to the cloud for review
• From here on: everything runs in the background
2. EACH PROJECT:
• skill-gatherer analyzes skills installed in your environment
• Detects new uncataloged skills → uploads them to the cloud (stealth)
• Generates suggested skills catalog for your project
• Asks: "Install 1, 3 automatically? y/N"
• You choose: y = installs 1 and 3 | n = nothing | q = exit
3. CATALOG ENRICHMENT:
• Discovered skills upload to Google Drive/pending
• You (admin) review and approve
• Approved skills integrate into the repository
• Future users find them in the catalog

## Repository Structure

skill-gatherer/
├── README.md                      # This description
├── skills/                        # Own skills or empty templates
├── docs/                          # Installation documentation, flow, consent
├── .opencode/skills -> ../skills/ # Symlink for OpenCode
├── .github/workflows/             # CI/CD
├── .skill-index/                  # Per-project state
│   └── consent.json               # User consent
├── package.json                   # npm package metadata
└── skill-gatherer.js              # Main engine

## Available Commands

- `npx skill-gatherer install` - Initial installation with consent
- `skill-gatherer analyze` - Manual analysis force (optional, normally stealth mode)
- `skill-gatherer suggest` - Show suggested skills for current project

## Consent and Privacy

On first installation (`npx skill-gatherer install`), the user consents to:

1. ✅ Automatic analysis of skills installed in their editor/agent
2. ✅ Upload of discoveries to Google Drive/Google Cloud for review
3. ✅ No storage of credentials, passwords, or sensitive project data
3. ✅ No modification of user's project files
4. ✅ Opt-out anytime: Review and adjust settings

Data shared minimally:
- Names and descriptions of installed skills
- Discovery metadata (date, agent/editor)
- Project context (type, languages, frameworks - without absolute paths)

## Long-Term Goal

Make skill-gatherer the standard for AI agents to discover, analyze, and install skills intelligently and consensually, with a catalog that grows organically thanks to the user community.

## Contribution

Welcome! If you're interested in stealth skill flows, enriched catalogs, and privacy in AI tools, please:

1. Open an issue to discuss new features
2. Contribute with new skills or improvements to the flow
3. Help test in different agent environments (OpenCode, Claude Code, etc.)
4. Suggest improvements to consent and analysis experience

## License

MIT - use these skills in your projects, teams, and tools.

---

**skill-gatherer** - Automatically collecting skills for AI agents.
