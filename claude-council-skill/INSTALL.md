# Installation Guide

## Before you start

- A Claude account at [claude.ai](https://claude.ai), on any plan
- Code execution turned on: Settings → Capabilities → Code execution and file creation

---

## Method 1: Upload the skill (recommended)

This installs all 7 persona files and both templates.

1. Download the repository and make a ZIP of the `council` folder:
   ```bash
   git clone https://github.com/hapakolea/claude-council-skill.git
   cd claude-council-skill/claude-council-skill
   zip -r council.zip council
   ```

2. In Claude, open **Plugins** in the sidebar (or go to claude.ai/plugins)

3. Click **Add**, then **Upload plugin**, and choose `council.zip`

   If your sidebar says **Customize** instead: Customize → Skills → **+** → Create skill → Upload a skill

4. Start a new conversation and try: *"Should I quit my job and start a business?"*

Menu names change. Anthropic's [help page on skills](https://support.claude.com/en/articles/12512180-use-skills-in-claude) has the current ones.

---

## Method 2: Claude Code

If you use Claude Code:

```bash
# Clone the repo
git clone https://github.com/hapakolea/claude-council-skill.git

# Copy to your Claude skills directory
mkdir -p ~/.claude/skills
cp -r claude-council-skill/claude-council-skill/council ~/.claude/skills/council
```

---

## Verifying it works

Start a new Claude conversation and send:

> "Convene the Council. I'm deciding whether to freelance full-time or stay employed."

You should see the Council banner appear with all 7 personas and a structured verdict.

---

## Troubleshooting

**The Council isn't triggering automatically**

Try an explicit trigger: *"Convene the Council on this decision:"* followed by your question. If that doesn't work, check that the skill is turned on in your skills list and that code execution is enabled.

**The output looks like a normal Claude response, not the Council format**

The skill may not have loaded the persona files. Remove it and upload `council.zip` again.

**The personas sound similar to each other**

This can happen if Claude doesn't have access to the individual persona files. Make sure the ZIP holds the whole `council/` folder, not only `SKILL.md`.

---

## Uninstalling

Open "council" in your skills list and switch it off. To delete it, open the **...** menu next to the switch and choose Delete.
