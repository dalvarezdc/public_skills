# Building Elite Claude Code Skills: The 1% Framework

This document outlines the high-performance architectural framework for building Claude Code skills, as discussed in the video "How to Use Claude Code Skills Like the 1%."

## 1. Core Philosophy: Progressive Disclosure
The secret to high-performance AI agents is **progressive disclosure**—providing the agent with only the relevant information at the exact moment it is needed. This avoids context bloat, improves speed, and increases the accuracy of skill activation.

## 2. Standard Directory Structure
Organize every skill into a self-contained directory. This modular approach ensures that processes, knowledge, and execution tools remain isolated, making debugging significantly easier.

```text
skill-name/
├── skill.md            # The "SOP" (Process & YAML front matter)
├── references/         # Knowledge base (markdown/text files)
└── scripts/            # Executable code (python/bash/js)



# public_skills
Compendium of skills that are usable by the public, targeted to create good implementation practices

Building Elite Claude Code Skills: The 1% Framework

This document outlines the high-performance architectural framework for building Claude Code skills, as discussed in the video "How to Use Claude Code Skills Like the 1%."

1. Core Philosophy: Progressive Disclosure
The secret to high-performance AI agents is progressive disclosure—providing the agent with only the relevant information at the exact moment it is needed. This avoids context bloat, improves speed, and increases the accuracy of skill activation.

2. Standard Directory Structure
Organize every skill into a self-contained directory. This modular approach ensures that processes, knowledge, and execution tools remain isolated, making debugging significantly easier.

```
skill-name/
├── skill.md            # The "SOP" (Process & YAML front matter)
├── references/         # Knowledge base (markdown/text files)
└── scripts/            # Executable code (python/bash/js)
```

3. Component Breakdown

A. The skill.md (The "Process")
This file acts as the Standard Operating Procedure (SOP) for the agent.

1. YAML Front Matter (The Summary): This is the only part the agent reads before deciding whether to activate the skill.
    * Name: Unique and descriptive.
    * Description: Must include trigger intent. Use: "Use when the user asks for [X] or needs [Y]."
2. The Body (The SOP): Provide concise, step-by-step instructions.
    * Follow the "Point, Don't Dump" rule: Do not include massive amounts of data here.
    * Explicitly tell the agent: "If [condition], refer to /references/file.md" or "If [action], execute /scripts/script.sh."

B. References (The "Knowledge")
Do not put static knowledge inside skill.md. Instead:
* Place detailed style guides, examples, and company context in the references/ folder.
* The skill.md should instruct the agent to "load" or "read" these files only when they become relevant to the task.

C. Scripts (The "Execution")
When the task requires actual compute power (e.g., API calls, image editing, file parsing):
* Create a script in the scripts/ folder.
* The skill.md should contain minimal instructions: "If [Condition X], run scripts/your-script.py with [Arguments]."

4. Best Practices for the 1%
* Curate, Don't Collect: Aim for a library of 20–30 highly refined, specific skills rather than hundreds of generic ones.
* Isolate Issues for Troubleshooting:
    * Follows wrong process? Edit skill.md.
    * Uses wrong information? Update references/.
    * Tool failure? Debug scripts/.
* Trigger Specificity: In the YAML description, list the exact user intents that should trigger the skill. Avoid ambiguity.
* Iterate: Treat every skill as a living system. Refine your documentation every time the agent makes a mistake to prevent repeat errors.
⸻Source: How to Use Claude Code Skills Like the 1% `https://www.youtube.com/watch?v=6-D3fg3JUL4`
