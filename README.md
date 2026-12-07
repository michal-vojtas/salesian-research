# Salesian Research

**[Download the complete Salesian & Don Bosco Research plugin (v0.2.3 ZIP)](https://raw.githubusercontent.com/michal-vojtas/salesian-research/main/downloads/Salesian-and-Don-Bosco-Research-v0.2.3.zip)**

Open the download link in your web browser. You can also open the [ZIP on GitHub](https://github.com/michal-vojtas/salesian-research/blob/main/downloads/Salesian-and-Don-Bosco-Research-v0.2.3.zip) and use **Download raw file**. The ZIP includes the plugin manifest, research instructions, source catalogue, and all 24 XML resources.

### Import into ChatGPT

If your account or workspace offers **Upload plugin**, select the downloaded ZIP in that interface. For a manually uploaded plugin you have permission to edit, open its details and choose **Upload new version** when that option is available. If you're working with Plugin Creator and it asks for the archive, attach the downloaded ZIP to that conversation. A regular chat attachment provides a file for the conversation. Plugin installation requires the relevant plugin controls and permissions, which depend on your account and workspace. See [Plugins in ChatGPT](https://help.openai.com/en/articles/20001256-plugins-in-chatgpt).

## About

Salesian Research is a collection of plugins and tools that help people and AI agents work with the scholarly resources of [Salesian Online](https://www.salesian.online/).

Its first project, **Salesian & Don Bosco Research**, is a research assistant created by **Michal Vojtáš**, with the **Centro Studi Don Bosco** as its institution of reference. It supports study of Don Bosco, Salesian history and education, the Preventive System, spirituality, youth ministry, formation, and the Salesian Family.

The plugin uses a structured source catalogue, XML research texts, and citation instructions. It prioritizes primary sources for Don Bosco's own writings, distinguishes them from later interpretations, and links specific passages to the corresponding editions when page references are available. Browse the [source catalogue](SOURCE-CATALOGUE.md) for links to the original PDFs.

## Use directly by an AI agent

```text
Research my question using this three-step order: Firstly, open both the Salesian Research SKILL.md and the Source Catalogue: https://github.com/michal-vojtas/salesian-research/blob/main/plugins/salesian-don-bosco-research/skills/salesian-research/SKILL.md https://github.com/michal-vojtas/salesian-research/blob/main/SOURCE-CATALOGUE.md Apply the skill’s rules for selecting, interpreting, and citing sources. Use the catalogue to choose the most relevant editions, then read the actual passages in the repository’s XML files where accessible or in the linked PDFs. If these sources answer my question, stop here. Secondly, search the wider Salesian Online repository (https://www.salesian.online/) for any points still unresolved. Open the relevant records or PDFs and verify the evidence. Thirdly, search the wider web only for gaps that remain. Prefer official, archival, and scholarly sources. Answer in the language of my question. Distinguish primary sources from later interpretations. Cite only sources you consulted. Give the verified printed page, article, or letter number and link directly to the PDF passage when possible. Say if you could not verify the wording or locator.

My question: [Write your question here.]
```

## Contribute

Browse the [editable plugin files](plugins/salesian-don-bosco-research), including the manifests, research instructions, and XML sources. Fork this repository and open a pull request to propose improvements. Use [GitHub Issues](https://github.com/michal-vojtas/salesian-research/issues) for bug reports, citation corrections, and source suggestions. Include the edition, passage locator, or source link when reporting a bibliographic correction.

## License

The project's original files are available under the [GNU General Public License, version 3](LICENSE). Third-party editions and translations are subject to their own rights and permissions.
