# Golden master project to write ci compliant diploma thesis documents

## Introduction

Documents should be placed into `src/main/asciidoc`.

## Necessary adaption steps

- configure filename in pom.xml
- build via invocation of maven wrapper (`./mvnw`), no goal needed, because of default configuration
- generated document(s) will be available in `target/asciidoc/pdf`

## Theme

* https://github.com/asciidoctor/asciidoctor-pdf/blob/v2.3.x/data/themes/base-theme.yml
* https://github.com/asciidoctor/asciidoctor-pdf/blob/v2.3.x/data/themes/default-theme.yml

Description of the theme keys: https://docs.asciidoctor.org/pdf-converter/latest/theme/extends/ and following pages...
