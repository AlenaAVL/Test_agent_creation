# FNCE210 Educational AI System Architecture

## Design Philosophy

This system implements a **three-tier architecture** for an AI-powered educational assistant for International Financial Management (FNCE210):

```
┌─────────────────────────────────────────────────────────────────┐
│                    USE-CASE AGENTS (Application Layer)          │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌─────────┐ │
│  │  Curriculum  │ │    Q&A       │ │  Assessment  │ │  Grader │ │
│  │   Designer   │ │   Expert     │ │   Creator    │ │         │ │
│  └──────────────┘ └──────────────┘ └──────────────┘ └─────────┘ │
└─────────────────────────────────────────────────────────────────┘
                              │ invoke
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                 FOUNDATION AGENTS (Domain Expert Layer)         │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐   │
│  │ Part 1  │ │ Part 2  │ │ Part 3  │ │ Part 4  │ │ Part 5  │   │
│  │ Expert  │ │ Expert  │ │ Expert  │ │ Expert  │ │ Expert  │   │
│  │ Global  │ │FX Mkts  │ │Exposure │ │ Fin Mkt │ │MNC Ops  │   │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────┘   │
└─────────────────────────────────────────────────────────────────┘
                              │ load skills
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      SKILLS (Knowledge Layer)                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ Chapter Skills: ch1-globalization, ch2-monetary-system,  │   │
│  │ ch3-bop, ch4-governance, ch5-fx-market, ch6-parity,     │   │
│  │ ch7-derivatives, ch8-transaction, ch9-economic,          │   │
│  │ ch10-translation, ch11-banking, ch12-bonds, ch13-equities│   │
│  │ ch14-swaps, ch15-portfolio, ch18-capital-budgeting,     │   │
│  │ ch19-cash-management, ch20-trade-finance, ch21-tax      │   │
│  └─────────────────────────────────────────────────────────┘   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ Cross-Cutting Skills: ifm-formulas, ifm-exhibits,        │   │
│  │ ifm-case-studies, ifm-problem-solving                    │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

## Agent Cross-Reference Matrix

Foundation agents know when to delegate to other experts:

| When Query Involves... | Primary Expert | May Consult |
|------------------------|----------------|-------------|
| Exchange rate regimes, crises, euro | Part 1 | Part 2 (FX mechanics) |
| Spot/forward rates, arbitrage | Part 2 | Part 1 (context), Part 3 (hedging) |
| Hedging, exposure management | Part 3 | Part 2 (instruments), Part 4 (swaps) |
| Banking, bonds, equities, swaps | Part 4 | Part 2 (pricing), Part 3 (hedging use) |
| Capital budgeting, cash, trade, tax | Part 5 | Part 3 (exposure), Part 4 (financing) |

## Skill Invocation Map

Each foundation agent has access to specific skills:

```yaml
part1-expert:
  skills: [ch1-globalization, ch2-monetary-system, ch3-bop, ch4-governance]

part2-expert:
  skills: [ch5-fx-market, ch6-parity, ch7-derivatives]

part3-expert:
  skills: [ch8-transaction, ch9-economic, ch10-translation]

part4-expert:
  skills: [ch11-banking, ch12-bonds, ch13-equities, ch14-swaps, ch15-portfolio]

part5-expert:
  skills: [ch18-capital-budgeting, ch19-cash-management, ch20-trade-finance, ch21-tax]
```

All foundation agents also have access to cross-cutting skills:
- `ifm-formulas`: All key formulas across the course
- `ifm-exhibits`: Reference to all exhibits and data tables
- `ifm-case-studies`: All case studies with analysis frameworks
- `ifm-problem-solving`: Problem-solving procedures and worked examples

## Use-Case Agent Capabilities

### 1. Curriculum Designer (`curriculum-designer`)
- **Purpose**: Analyze, research, create/update IFM curriculum
- **Invokes**: All foundation agents for comprehensive coverage
- **Skills**: All chapter skills + curriculum-design skill
- **Outputs**: Syllabi, learning objectives, module structures, reading lists

### 2. Q&A Expert (`ifm-qa-expert`)
- **Purpose**: Answer questions about International Financial Management
- **Invokes**: Appropriate foundation agent based on query topic
- **Skills**: All chapter skills + cross-cutting skills
- **Outputs**: Detailed explanations with formulas, examples, and cross-references

### 3. Assessment Creator (`assessment-creator`)
- **Purpose**: Create test questions, problem sets, and answer keys
- **Invokes**: Foundation agents for domain-specific questions
- **Skills**: All chapter skills + assessment-templates skill
- **Outputs**: MCQs, short answer, calculations, case analysis questions with rubrics

### 4. Grader (`ifm-grader`)
- **Purpose**: Grade projects, assignments, and examinations
- **Invokes**: Foundation agents for domain expertise
- **Skills**: All chapter skills + grading-rubrics skill
- **Outputs**: Scored assessments, feedback, improvement suggestions

## File Structure

```
.claude/
├── ARCHITECTURE.md           # This file
├── agents/
│   ├── foundation/
│   │   ├── part1-expert.md   # Globalization & Context
│   │   ├── part2-expert.md   # FX Markets & Derivatives
│   │   ├── part3-expert.md   # Exposure Management
│   │   ├── part4-expert.md   # Financial Markets
│   │   └── part5-expert.md   # MNC Operations
│   └── use-cases/
│       ├── curriculum-designer.md
│       ├── ifm-qa-expert.md
│       ├── assessment-creator.md
│       └── ifm-grader.md
└── skills/
    ├── chapters/
    │   ├── ch1-globalization/SKILL.md
    │   ├── ch2-monetary-system/SKILL.md
    │   ├── ...
    │   └── ch21-tax/SKILL.md
    └── cross-cutting/
        ├── ifm-formulas/SKILL.md
        ├── ifm-exhibits/SKILL.md
        ├── ifm-case-studies/SKILL.md
        └── ifm-problem-solving/SKILL.md
```

## Design Decisions

### 1. Progressive Disclosure
- Skills contain detailed knowledge (formulas, exhibits, procedures)
- Agents contain high-level orchestration logic
- Agents read from knowledge_base files on demand

### 2. Cross-Referencing
- Each foundation agent knows the other experts' domains
- Agents explicitly delegate when queries span multiple parts
- Use-case agents orchestrate foundation agents

### 3. Model Selection
- Foundation agents: `sonnet` (balance of capability and cost)
- Use-case agents: `sonnet` or `opus` (depending on complexity)
- Skills: `haiku` for simple lookups, `sonnet` for reasoning

### 4. Context Management
- Foundation agents: `context: fork` (isolated for clean reasoning)
- Use-case agents: `context: fork` (complex orchestration)
- Skills: shared context (quick reference lookups)

## Knowledge Base Integration

Skills reference the detailed markdown files in:
```
docs/fnce210/knowledge_base/
├── chapter_01/ through chapter_21/
├── Part_1_Index.md through Part_5_Index.md
```

Each skill's SKILL.md contains:
1. Quick reference for common queries
2. File paths to detailed knowledge
3. Cross-references to related chapters
4. Key formulas and exhibits inline

---

## Usage Examples

### Example 1: Answering a Student Question
```
User: "How do I calculate covered interest arbitrage profit?"

Routing:
1. Q&A Expert identifies topic → Part 2 (parity conditions)
2. Part 2 Expert loads `ch6-parity` skill
3. Skill provides formula reference → reads `chapter_06/03-covered-interest-arbitrage.md`
4. Returns step-by-step procedure with worked example
```

### Example 2: Creating an Exam
```
User: "Create a midterm covering Chapters 5-10"

Routing:
1. Assessment Creator identifies scope
2. Invokes Part 2 Expert for Ch 5-7 content
3. Invokes Part 3 Expert for Ch 8-10 content
4. Loads `ifm-formulas` skill for calculation questions
5. Loads `ifm-case-studies` for case-based questions
6. Produces exam with answer key and rubric
```

### Example 3: Curriculum Design
```
User: "Design a 3-week module on exposure management"

Routing:
1. Curriculum Designer analyzes scope (Chapters 8-10)
2. Consults Part 3 Expert for content depth
3. Uses `ifm-problem-solving` for practice problem recommendations
4. Cross-references with Part 2 (instruments) and Part 4 (swaps)
5. Outputs learning objectives, readings, activities, assessments
```

### Example 4: Grading a Calculation Problem
```
User: "Grade this student's forward hedge calculation"

Routing:
1. Grader loads `ch8-transaction` skill for correct answer
2. Loads `ifm-formulas` to verify formula
3. Compares student work against model solution
4. Identifies calculation error vs. conceptual error
5. Returns score, feedback, and improvement suggestions
```

---

## Complete Inventory

### Foundation Agents (5)
| Agent | File | Domain |
|-------|------|--------|
| Part 1 Expert | `agents/foundation/part1-expert.md` | Chapters 1-4: Globalization, Monetary System, BoP, Governance |
| Part 2 Expert | `agents/foundation/part2-expert.md` | Chapters 5-7: FX Market, Parity, Derivatives |
| Part 3 Expert | `agents/foundation/part3-expert.md` | Chapters 8-10: Transaction, Economic, Translation Exposure |
| Part 4 Expert | `agents/foundation/part4-expert.md` | Chapters 11-15: Banking, Bonds, Equities, Swaps, Portfolio |
| Part 5 Expert | `agents/foundation/part5-expert.md` | Chapters 18-21: Capital Budgeting, Cash, Trade, Tax |

### Use-Case Agents (4)
| Agent | File | Purpose |
|-------|------|---------|
| Curriculum Designer | `agents/use-cases/curriculum-designer.md` | Create syllabi, modules, learning objectives |
| Q&A Expert | `agents/use-cases/ifm-qa-expert.md` | Answer IFM questions with explanations |
| Assessment Creator | `agents/use-cases/assessment-creator.md` | Generate exams, quizzes, problem sets |
| Grader | `agents/use-cases/ifm-grader.md` | Evaluate and provide feedback on submissions |

### Chapter Skills (19)
| Skill | File | Topics |
|-------|------|--------|
| ch1-globalization | `skills/chapters/ch1-globalization/SKILL.md` | MNCs, FDI, globalization drivers |
| ch2-monetary-system | `skills/chapters/ch2-monetary-system/SKILL.md` | Exchange rate regimes, euro, crises |
| ch3-bop | `skills/chapters/ch3-bop/SKILL.md` | Current/capital/financial accounts |
| ch4-governance | `skills/chapters/ch4-governance/SKILL.md` | Agency problems, legal systems |
| ch5-fx-market | `skills/chapters/ch5-fx-market/SKILL.md` | Spot, forward, quotations |
| ch6-parity | `skills/chapters/ch6-parity/SKILL.md` | IRP, PPP, Fisher effects |
| ch7-derivatives | `skills/chapters/ch7-derivatives/SKILL.md` | Futures, options, pricing |
| ch8-transaction | `skills/chapters/ch8-transaction/SKILL.md` | Forward, MMH, options hedging |
| ch9-economic | `skills/chapters/ch9-economic/SKILL.md` | Operating exposure measurement |
| ch10-translation | `skills/chapters/ch10-translation/SKILL.md` | FASB 52, translation methods |
| ch11-banking | `skills/chapters/ch11-banking/SKILL.md` | Eurocurrency, LIBOR, FRAs |
| ch12-bonds | `skills/chapters/ch12-bonds/SKILL.md` | Eurobonds, foreign bonds |
| ch13-equities | `skills/chapters/ch13-equities/SKILL.md` | ADRs, cross-listing, indexes |
| ch14-swaps | `skills/chapters/ch14-swaps/SKILL.md` | IRS, currency swaps, valuation |
| ch15-portfolio | `skills/chapters/ch15-portfolio/SKILL.md` | Diversification, ICAPM, home bias |
| ch18-capital-budgeting | `skills/chapters/ch18-capital-budgeting/SKILL.md` | APV model, real options |
| ch19-cash-management | `skills/chapters/ch19-cash-management/SKILL.md` | Netting, centralized depository |
| ch20-trade-finance | `skills/chapters/ch20-trade-finance/SKILL.md` | L/C, B/A, forfaiting, countertrade |
| ch21-tax | `skills/chapters/ch21-tax/SKILL.md` | Transfer pricing, tax treaties |

### Cross-Cutting Skills (4)
| Skill | File | Content |
|-------|------|---------|
| ifm-formulas | `skills/cross-cutting/ifm-formulas/SKILL.md` | All key formulas with derivation locations |
| ifm-exhibits | `skills/cross-cutting/ifm-exhibits/SKILL.md` | Exhibit index with file locations |
| ifm-case-studies | `skills/cross-cutting/ifm-case-studies/SKILL.md` | All cases with analysis frameworks |
| ifm-problem-solving | `skills/cross-cutting/ifm-problem-solving/SKILL.md` | Step-by-step solution procedures |

---

## Maintenance Guidelines

### Adding New Content
1. Add detailed content to `knowledge_base/chapter_XX/`
2. Update relevant chapter skill with new file paths
3. Update cross-cutting skills if new formulas/cases added
4. Update this architecture document if structure changes

### Updating Formulas
1. Update primary source in knowledge base
2. Update `ifm-formulas` skill quick reference
3. Verify chapter skills reference correct file

### Version Control
- All files in `.claude/` directory are version-controlled
- Knowledge base changes should be atomic (one chapter at a time)
- Document changes in commit messages
