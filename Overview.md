![](https://raw.githubusercontent.com/hackffm/SpaceShuttle/master/doc/wiki_images/mermaid-diagram-20220330221148.svg)
![](https://viewer.diagrams.net/?tags=%7B%7D&highlight=0000ff&edit=_blank&layers=1&nav=1&title=overview.drawio#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fhackffm%2FSpaceShuttle%2Fmaster%2Fdoc%2Fwiki_images%2Foverview.drawio)
[Mermaid live](https://mermaid.live/edit#pako:eNp1kT9vgzAQxb_KyXNIC2oXBiTAtENDGwWaDiaDgaNYDX9kbEUo5LvXUWCpUk9nvd_53T2fSdGVSFzyLXlfQ0qzFszxWcx_UOZ8QIjfEniN3mED9vrxAJZlTZ9JMEHAdnzoc5RyhK043BqDqw5TpGqULaoJQrbUMJyEKuoZDP-ClH2JSsCu0wrlf1B0z9O32bY7oYReDzXkWqmuBeNVwyaiZuC15YE_o_PNYfFH8hKlywuOMfJgcp72ZpDQZjR8oCE87-_rzqzbzgIEfmoSEy3kXJnxx2tM3g33HbIiDcqGi9LkfL42ZMRs1GBGXFOWWHF9VBnJ2otBdV9yhVEpVCeJW_HjgCvCteqSsS2Iq6TGBaKCm29rZuryC4_EjQM)
```mermaid
graph TD
    A[Makerbase MKS GEN L 1.0] ---|USB| B[Raspberry Pi]
    B --- |Ethernet| C[Ethernet switch]
    C --- |Ethernet| D[Wifi Router]
    C --- |Ethernet| E[Raspberry Pi]
    A1[Power push button with LED] -.-> A
    A -.-> A2[MOSFET]
    A2 --> |24V| DC1[DC/DC 5V]
    A2 --> |24V| DC2[DC/DC 12V]
    BAT[Main battery] -->|24V| A2
```