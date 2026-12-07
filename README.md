# Salesian Research

**[Download the complete Salesian & Don Bosco Research plugin (v0.2.3 ZIP)](https://raw.githubusercontent.com/michal-vojtas/salesian-research/main/downloads/Salesian-and-Don-Bosco-Research-v0.2.3.zip)**

Open the download link in your web browser. You can also open the [ZIP on GitHub](https://github.com/michal-vojtas/salesian-research/blob/main/downloads/Salesian-and-Don-Bosco-Research-v0.2.3.zip) and use **Download raw file**. The ZIP includes the plugin manifest, research instructions, source catalogue, and all 24 XML resources.

### Import into ChatGPT

If your account or workspace offers **Upload plugin**, select the downloaded ZIP in that interface. For a manually uploaded plugin you have permission to edit, open its details and choose **Upload new version** when that option is available. If you're working with Plugin Creator and it asks for the archive, attach the downloaded ZIP to that conversation. A regular chat attachment provides a file for the conversation. Plugin installation requires the relevant plugin controls and permissions, which depend on your account and workspace. See [Plugins in ChatGPT](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt).

### Import into Claude

1. Download the [Salesian & Don Bosco Research v0.2.3 ZIP](https://raw.githubusercontent.com/michal-vojtas/salesian-research/main/downloads/Salesian-and-Don-Bosco-Research-v0.2.3.zip).
2. In [Claude](https://claude.ai/customize), open **Customize → Plugins**. In Claude Cowork, open **Cowork** first, then **Customize → Plugins**.
3. Open the **Add** menu and choose the custom plugin upload option. Select the downloaded ZIP and confirm the import.
4. In a new Claude chat or Cowork task, type `/` or select **+** and choose the **Salesian Research** skill.

Claude plugins are available on paid plans. See [Use plugins in Claude](https://support.claude.com/en/articles/13837440-use-plugins-in-claude).

## About

Salesian Research is a collection of plugins and tools that help people and AI agents work with the scholarly resources of [Salesian Online](https://www.salesian.online/).

Its first project, **Salesian & Don Bosco Research**, is a research assistant created by **Michal Vojtáš**, with the **Centro Studi Don Bosco** as its institution of reference. It supports study of Don Bosco, Salesian history and education, the Preventive System, spirituality, youth ministry, formation, and the Salesian Family.

The plugin uses a structured source catalogue, XML research texts, and citation instructions. It prioritizes primary sources for Don Bosco's own writings, distinguishes them from later interpretations, and links specific passages to the corresponding editions when page references are available. Browse the [source catalogue](SOURCE-CATALOGUE.md) for links to the original PDFs.

## Use directly by an AI agent

```text
My question: [Write your question here.]

Use Web Search to research my question in this order.

1. Read the Salesian Research skill and source catalogue first.

SKILL.md
https://github.com/michal-vojtas/salesian-research/blob/main/plugins/salesian-don-bosco-research/skills/salesian-research/SKILL.md
Plain-text fallback
https://raw.githubusercontent.com/michal-vojtas/salesian-research/main/plugins/salesian-don-bosco-research/skills/salesian-research/SKILL.md

SOURCE-CATALOGUE.md
https://github.com/michal-vojtas/salesian-research/blob/main/SOURCE-CATALOGUE.md
Plain-text fallback
https://raw.githubusercontent.com/michal-vojtas/salesian-research/main/SOURCE-CATALOGUE.md

Open both files individually. If a GitHub page shows only a title, snippet, or error, try its plain-text link. Apply the relevant rules from any skill text you can read. Use the catalogue to select the most relevant editions, then open and read the actual passages in their XML or linked PDF. If the XML is inaccessible, try the same edition's PDF before widening the search. Stop here if the sources answer the question.

If the skill is inaccessible, apply these core rules: prefer primary sources for what Don Bosco said or wrote, distinguish later scholarship and interpretation, and verify wording and locators before quoting. If the catalogue is inaccessible, try any relevant edition from this short fallback list before widening the search:
- Salesian Sources — https://www.salesian.online/wp-content/uploads/2026/12/Salesian-Sources.pdf
- Morand Wirth, Don Bosco and the Salesians — https://www.salesian.online/wp-content/uploads/2026/12/Wirth-Don-Bosco-and-the-Salesians.pdf
- Pietro Braido, Prevention, Not Repression — https://www.salesian.online/wp-content/uploads/2026/12/Braido-Prevention-not-Repression.pdf

2. Search the wider Salesian Online repository for unresolved points. Use site:salesian.online and open the relevant records or PDFs.

3. Search the wider web only for points still unresolved. Prefer official, archival, and scholarly sources.

Answer in the language of my question. Cite only texts you actually read. Give the author, title, edition, and verified printed page or article or letter number. Link directly to the PDF passage when you can verify the link. At the end, add one short source check saying whether you read SKILL.md and SOURCE-CATALOGUE.md, which catalogue edition and passage you actually consulted, and which fallback you used, if any. If a file or passage was inaccessible, say so plainly.
```

## Contribute

Browse the [editable plugin files](plugins/salesian-don-bosco-research), including the manifests, research instructions, and XML sources. Fork this repository and open a pull request to propose improvements. Use [GitHub Issues](https://github.com/michal-vojtas/salesian-research/issues) for bug reports, citation corrections, and source suggestions. Include the edition, passage locator, or source link when reporting a bibliographic correction.

## License

The project's original files are available under the [GNU General Public License, version 3](LICENSE). Third-party editions and translations are subject to their own rights and permissions.
