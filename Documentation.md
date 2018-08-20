## Definition files
### Usage

A definition file contains the setup of an ebook. Use one ore more of them, the latter overrides the former:

    node index.js definitions/1.yml definitions/2.yml ...

Note: `definitions/defaults.yml` is always included (first).

### Syntax

Definition files are in [YAML format](https://en.wikipedia.org/wiki/YAML).

#### Keys
##### shortname

Example:

    shortname: my-favourite-blog

This is how the EPUB file will be named (without suffix).

##### metadata

Example:

    metadata:
      dc:
        title: My favourite blog
        creator: My nice author
        language: en-US

An object creating the EPUB metadata. This will create:

    <dc:title>My favourite blog</dc:title>
    <dc:creator>My nice author</dc:creator>
    <dc:language>en-US</dc:language>
