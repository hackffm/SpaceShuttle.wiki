

```mermaid
graph TD
    A[Makerbase MKS GEN L 1.0] -->|USB| B[Raspberry Pi]
    B --> |Ethernet| C[Ethernet switch]
    C --> |Ethernet| D[Wifi Router]
    C --> |Ethernet| E[Raspberry Pi]
    A1[Power push button with LED] --> A
    A --> A2[MOSFET]
```