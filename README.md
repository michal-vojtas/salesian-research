# Salesian Research

**[Download the complete Salesian & Don Bosco Research plugin (v0.2.3 ZIP)](https://raw.githubusercontent.com/michal-vojtas/salesian-research/main/downloads/Salesian-and-Don-Bosco-Research-v0.2.3.zip)**

The ZIP includes the plugin manifest, research instructions, source catalogue, and all 24 XML resources. After downloading, extract it and use your AI application's plugin import or installation controls if they support this package format.

## About

Salesian Research is a collection of plugins and tools that help people and AI agents work with the scholarly resources of [Salesian Online](https://www.salesian.online/).

Its first project, **Salesian & Don Bosco Research**, is a research assistant created by **Michal Vojtáš**, with the **Centro Studi Don Bosco** as its institution of reference. It supports study of Don Bosco, Salesian history and education, the Preventive System, spirituality, youth ministry, formation, and the Salesian Family.

The plugin uses a structured source catalogue, XML research texts, and citation instructions. It prioritizes primary sources for Don Bosco's own writings, distinguishes them from later interpretations, and links specific passages to the corresponding editions when page references are available. Browse the [source catalogue](SOURCE-CATALOGUE.md) for links to the original PDFs.

## Download for AI agents and scripts

The public HTTPS link above serves the ZIP directly. Agents and scripts with network access can retrieve it without a GitHub account. They can verify the downloaded file with the SHA-256 checksum below.

```sh
curl --fail --location --output Salesian-and-Don-Bosco-Research-v0.2.3.zip \
  https://raw.githubusercontent.com/michal-vojtas/salesian-research/main/downloads/Salesian-and-Don-Bosco-Research-v0.2.3.zip
```

SHA-256 `7a5f85bd351dca90255a627beaec5f204efbe3809a89065dec8ff9c43fb74e23`

## Contribute

Browse the [editable plugin files](plugins/salesian-don-bosco-research), including the manifests, research instructions, and XML sources. Fork this repository and open a pull request to propose improvements. Use [GitHub Issues](https://github.com/michal-vojtas/salesian-research/issues) for bug reports, citation corrections, and source suggestions. Include the edition, passage locator, or source link when reporting a bibliographic correction.

## License

The project's original files are available under the [GNU General Public License, version 3](LICENSE). Third-party editions and translations are subject to their own rights and permissions.
