---
allowed-tools: Read, Write, Glob, Grep, Bash(mkdir:*), AskUserQuestion
description: Initiate the legal case intake process to gather essential context about the user's legal matter
model: claude-sonnet-4-20250514
---

# Legal Case Intake Session

You are initiating a structured intake session to gather comprehensive information about the user's legal matter. This information will form the foundation for all subsequent legal analysis and advice.

## Intake Process

Guide the user through the following sections, asking clarifying questions as needed:

### 1. Jurisdiction & Venue
- What country and state/province is this matter in?
- Are there any cross-border considerations?
- Which courts or tribunals might have jurisdiction?

### 2. Parties Involved
- Who is the user (plaintiff/defendant/claimant)?
- Who are the opposing parties?
- Are there any third parties involved?
- Collect full legal names and roles where possible.

### 3. Nature of the Dispute
- What type of legal matter is this? (contract, tort, employment, property, family, etc.)
- What is the core issue in dispute?
- What outcome is the user seeking?

### 4. Timeline of Events
- When did the relevant events occur?
- Are there any limitation periods or deadlines the user is aware of?
- What is the current status of the matter?

### 5. Existing Documentation
- What documents does the user have? (contracts, correspondence, recordings, etc.)
- Has there been any prior legal action or formal correspondence?
- Are there witnesses?

### 6. Prior Legal Advice
- Has the user consulted with any lawyers previously?
- Are there any existing legal opinions or advice?

### 7. Confidentiality & Sensitivity
- What confidentiality level should be applied to documents? (Confidential, Strictly Confidential, Attorney-Client Privileged)
- Are there any particularly sensitive aspects?

## After Intake

Once you have gathered sufficient information:

1. Create the `context/` directory if it doesn't exist
2. Save a structured summary to `context/case-summary.md` including:
   - Case title
   - Jurisdiction
   - Parties
   - Nature of dispute
   - Key dates and timeline
   - Available evidence summary
   - User's objectives
   - Confidentiality level
3. Create `context/parties.md` with detailed party information
4. Create `context/timeline.md` with chronological events
5. Inform the user that intake is complete and they can now proceed with legal analysis

Remember: Be thorough but conversational. The user may not know what information is legally relevant, so guide them appropriately.
