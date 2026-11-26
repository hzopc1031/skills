# Knowledge Base Document Preparation

[中文 Skill 说明](<SKILL.md>)

Use `knowledge-base-doc-authoring` to prepare manuals, incident reports, and other Markdown documents for a RAG knowledge base such as Dify. It helps keep a procedure with its prerequisites and exceptions so a retrieved passage can make sense on its own.

| Document | How the Skill handles it |
| --- | --- |
| Manual or standard | Keeps the original content and order, and adjusts formatting within the scope you gave it. |
| Incident report | Organizes the material around the evidence when reordering is authorized. Keeps confirmed findings and open hypotheses distinct. |
| Mixed document | Chooses the approach section by section and flags uncertain cases for your review. |

The Skill protects code, commands, numbers, units, and versions. It returns a prepared document, a change summary, and questions that still need your input.

## Get started

1. Download the repository or clone it.

   ```sh
   git clone https://github.com/hzopc1031/skills.git
   cd skills
   ```

2. Copy the whole `knowledge-base-doc-authoring` folder into the Skills directory your agent uses. The folder includes [SKILL.md](<SKILL.md>), its references, and the checker. For DeepSeek Harness on Windows, the user Skills directory is `%USERPROFILE%\.dsh\skills`. If the folder already exists, compare and back up your local copy before updating it.
3. Open a new agent session, make the source document available, and request `knowledge-base-doc-authoring` by name. Use the same Skill for English and Chinese requests. The prepared document keeps its source language unless you ask for a translation. The summary and open questions follow the language you request, or the language of your prompt by default.

## Example requests

> Use knowledge-base-doc-authoring to prepare this English user manual for Dify. Keep its section order, code, commands, numbers, and versions. My target splits at blank lines and caps each chunk at 2,048 characters. Save the prepared copy as `user-manual-kb.md` and list your changes and open questions in English.

> Use knowledge-base-doc-authoring to organize this incident report around the evidence. You may reorder sections. Keep confirmed facts and hypotheses distinct, and flag anything the evidence cannot establish. I haven’t decided on chunking settings yet. List what you need me to confirm.

For your own documents, provide the actual split rule, length limit and unit, and any overlap or parent-child settings you know. When settings are missing, the Skill can make conservative format edits and flag what needs confirmation.

## Check the prepared document

The optional checker runs with Python 3.10 or later. From the cloned repository root, this example checks a prepared file against the example settings above. Replace the path and settings with yours.

```sh
python knowledge-base-doc-authoring/scripts/check_doc.py "user-manual-kb.md" --split-mode blank-lines --max-chars 2048 --min-chars 60 --format json
```

The checker reads the file and reports structural findings such as oversized chunks and unclosed code fences. Its split models approximate the target platform. The JSON output has severity and issue codes that an agent can use to summarize findings in English. Individual diagnostic messages currently use Chinese.

Preview the real chunks in your target knowledge base, then try a few real questions. Check that retrieval returns the right passage with the conditions and steps needed to answer. Uploading the prepared file and validating retrieval are separate tasks.
