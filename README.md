# Boring but useful AI

Practical, repeatable AI workflows for routine work.

## TimeBack — the gift of time

Created by Adrian Dunkley. TimeBack helps people document the repetitive data pulls and report preparation they want automated. It interviews the requester, builds a business and data requirements brief, records validation and access needs, and estimates the hours that could be returned to staff.

| Platform | File |
| --- | --- |
| Claude | [Claude instructions](platforms/timeback/CLAUDE.md) |
| ChatGPT / GPT | [ChatGPT instructions](platforms/timeback/CHATGPT.md) |
| Gemini | [Gemini instructions](platforms/timeback/GEMINI.md) |
| Native Agent Skills | [TimeBack SKILL.md](skills/timeback/SKILL.md) |

### Use it

Copy the full platform-specific Markdown instructions into a supported chat or dedicated assistant/project instructions. In the next message, say: **Start TimeBack.** Describe one repetitive data task.

For native skill-capable environments, use the `skills/timeback/` folder as the portable skill. Claude supports custom skill bundles; ChatGPT/Codex and compatible Gemini skill environments use the same Agent Skills format. Check the product's official guidance and your workspace permissions; availability varies. Gemini app users can copy the Gemini instructions when creating a Gem. For ChatGPT, a dedicated project or a new chat is also an option.

The three platform files are self-contained copies of the same workflow; the canonical version is `skills/timeback/SKILL.md`.

### Example request

> Every Monday I export the previous week's service requests, filter for unresolved items and copy five columns into a spreadsheet. I want that delivered before 09:00. I spend about 30 minutes per week doing this.

TimeBack asks for remaining requirements, documents unknowns and prepares an assessment-ready request when the user has confirmed the details. It does not connect to a source system, extract data, implement automation or approve access. No live credentials or sensitive records should be pasted into the skill or committed to this public repository.

### Platform documentation

- [Claude Agent Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
- [OpenAI Skills](https://developers.openai.com/plugins/concepts/skills)
- [Gemini Gems](https://support.google.com/gemini/answer/15146780)
- [Gemini CLI Agent Skills documentation](https://geminicli.com/docs/cli/skills/)

See [LICENSE](LICENSE).
