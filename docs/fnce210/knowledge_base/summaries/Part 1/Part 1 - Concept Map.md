# Part 1 Concept Map (Mermaid)

```mermaid
graph TD
  %% Top-level chapters
  A[Ch1: Globalization & the MNC]
  B[Ch2: International Monetary System]
  C[Ch3: Balance of Payments]
  D[Ch4: Corporate Governance]

  %% Ch1 details
  A --> A1[Expanded Opportunity Set]
  A --> A2[FX & Political Risk]
  A --> A3[Market Imperfections]
  A --> A4[MNC Treasury: Multi-Currency Operations]

  %% Ch2 details
  B --> B1[Exchange-Rate Regimes]
  B1 --> B1a[Gold Standard]
  B1 --> B1b[Bretton Woods]
  B1 --> B1c[Managed/Free Float]
  B --> B2[IMF/Policy Coordination]
  B --> B3[EU/Euro Integration]

  %% Ch3 details
  C --> C1[Current Account (CA)]
  C --> C2[Capital Account]
  C --> C3[Financial Account (FA)]
  C --> C4[Official Reserves & SD]
  C --> C5[J-Curve: Depreciation Dynamics]
  C --> C6[S-I & Fiscal Link to CA]

  %% Ch4 details
  D --> D1[Agency Problem]
  D --> D2[Investor Protection & Law]
  D --> D3[Monitoring Mechanisms]
  D3 --> D3a[Boards & Incentives]
  D3 --> D3b[Debt Discipline]
  D3 --> D3c[Takeovers]
  D3 --> D3d[Cross-Listing]

  %% Core inter-chapter flows
  A -->|globalization increases exposure to| B
  A -->|cross-border flows appear in| C
  A -->|requires alignment with| D

  B -->|regimes & crises drive| C
  B -->|FX volatility creates| A2
  B -->|integration lowers frictions for| A1

  C -->|CA deficit financed by| C3
  C -->|persistent imbalances pressure| B1c
  C -->|signals macro risk that tests| D

  D -->|strong governance lowers| A2
  D -->|legal protection improves access to| C3
  D -->|cross-listing imports standards to| D2

  %% Specific causal chains
  C1 -->|deficit implies| C3
  C5 -->|short-run TB worsens| C1
  C6 -->|BCA = (S - I) + (T - G)| C1

  B1c -->|FX shocks| A4
  D3d -->|global investor base| C3
  D1 -->|expropriation risk| A3

  %% Learning pathway
  LP1(WHY: Ch1) --> LP2(CONTEXT: Ch2) --> LP3(MEASUREMENT: Ch3) --> LP4(EXECUTION: Ch4)

  %% Styling
  classDef chapter fill:#eef,stroke:#88f,stroke-width:1px;
  class A,B,C,D chapter;

  classDef detail fill:#f9f9f9,stroke:#bbb,stroke-width:1px;
  class A1,A2,A3,A4,B1,B1a,B1b,B1c,B2,B3,C1,C2,C3,C4,C5,C6,D1,D2,D3,D3a,D3b,D3c,D3d,LP1,LP2,LP3,LP4 detail;
```
