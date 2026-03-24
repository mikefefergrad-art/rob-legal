[![Claude Code Repos Index](https://img.shields.io/badge/Claude%20Code-Repos%20Index-blue?style=flat-square&logo=github)](https://github.com/danielrosehill/Claude-Code-Repos-Index)

# Claude Code Lawyer

A template repository for using Claude Code as your AI-powered legal research assistant.

## Purpose

This template is designed to **empower** users with preliminary research and analysis about their legal position in any dispute. Clone this repository to get a ready-to-go workspace for organizing your legal matter and leveraging AI tools for initial case analysis.

> **Note**: This tool provides preliminary legal research and analysis. It is not a substitute for qualified legal counsel. Always consult with a licensed attorney for definitive legal advice.

## Getting Started

1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/Claude-Code-Lawyer.git my-legal-case
   cd my-legal-case
   ```

2. Start Claude Code in the repository directory

3. Run the intake command to begin:
   ```
   /intake
   ```

4. Follow the guided intake process to provide details about your legal matter

## Repository Structure

```
.
├── CLAUDE.md              # AI agent instructions and workflow
├── README.md              # This file
├── .claude/
│   ├── commands/
│   │   └── intake.md      # Intake slash command
│   └── agents/
│       └── intake.md      # Intake agent for structured interviews
├── context/               # Organized case context (created during intake)
├── user-input-context/    # Raw user-provided context
├── Evidence/              # Evidentiary materials (handled read-only)
└── from-ai/               # AI-generated outputs and analysis
```

## Features

### Structured Intake Process
The `/intake` command guides you through a comprehensive interview covering:
- Jurisdiction and venue
- Parties involved
- Nature of the dispute
- Timeline of events
- Available documentation and evidence
- Prior legal advice
- Confidentiality requirements

### Context Management
- **context/**: Organized, AI-structured case information
- **user-input-context/**: Drop raw documents and notes here for processing
- **Evidence/**: Store evidentiary materials (never modified by AI, only read)

### Document Generation
Generate professionally typeset legal documents and reports using TYPST, complete with:
- Proper legal formatting
- Confidentiality markings
- Page numbering

### Evidence Handling
- Audio transcription support for call recordings
- Read-only handling of evidentiary materials
- Documentation of evidence chain

## Workflow

1. **Intake**: Run `/intake` to establish case context
2. **Evidence**: Add materials to the `Evidence/` folder
3. **Analysis**: Request legal research and position analysis
4. **Documents**: Generate letters, summaries, and reports

## Confidentiality

All generated documents include confidentiality footers based on your specified level:
- Confidential
- Strictly Confidential
- Attorney-Client Privileged

## License

MIT License - Use and modify freely for your legal research needs.

---

*This template empowers individuals to understand their legal position through AI-assisted research. It is designed to complement, not replace, professional legal advice.*

---

For more Claude Code projects, visit my [Claude Code Repos Index](https://github.com/danielrosehill/Claude-Code-Repos-Index).
