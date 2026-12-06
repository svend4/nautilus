# ⬡ Nautilus Portal v1.2

**Unified Knowledge Integration Engine for Multi-Repository Ecosystems**

> *Not merger—compatibility. As Office Suite reads `.docx`, `.pdf`, `.xlsx` without merging them, Nautilus reads all ecosystem repositories, discovers connections, and builds a unified view.*

---

## 📋 Table of Contents

- [Overview](#overview)
- [Philosophy](#philosophy)
- [Architecture](#architecture)
- [Quick Start](#quick-start)
- [REST API Reference](#rest-api-reference)
- [Adapters & Integration](#adapters--integration)
- [Bridge System](#bridge-system)
- [Q6 Coordinate System](#q6-coordinate-system)
- [Analysis Tools](#analysis-tools)
- [Contributing](#contributing)
- [FAQ](#faq)
- [Roadmap](#roadmap)

---

## 🎯 Overview

**Nautilus Portal** is a **unified knowledge integration engine** designed to work with heterogeneous repositories across the svend4 ecosystem. Rather than forcing all repositories into a single format, Nautilus reads **13+ repositories** in their native formats—`.info1`, `.pro2`, `.meta`, `.data2`, GraphRAG, legal documents, etc.—and builds a **unified semantic graph** while preserving each repository's integrity.

### Key Statistics (v1.2)

| Metric | Value |
|--------|-------|
| **Python LOC** | 8,733 |
| **Repositories Indexed** | 13 |
| **Adapters** | 14 (native + extensible) |
| **Cross-Links** | 317 (all validated) |
| **Bridge Types** | 33 (typed semantic relations) |
| **TF-IDF Documents** | 207 |
| **REST API Endpoints** | 12 |
| **Test Coverage** | 60 tests (all passing) |
| **Type Safety** | mypy clean (zero errors) |
| **External Dependencies** | 0 |

### Core Concept: Q6 Space

Every concept in Nautilus has a coordinate in **Q6-space**—a 6-dimensional binary hypercube (64 vertices):

```
Q6-coordinate example: "110001"
        ↓
Q6-distance (Hamming) = semantic similarity
```

This space corresponds to:
- **I Ching hexagrams** (classical Chinese philosophy)
- **Wolfram's cellular automata classes** (CA-classification)
- **Computational complexity classes** (P, NP, etc.)

---

## 💡 Philosophy

### Problem: Repository Fragmentation

Modern knowledge systems (Wikipedia, LinkedIn, internal wikis) suffer from:

1. **Data silos**: Each system has its own format, can't talk to others
2. **Duplicate effort**: Same knowledge written in 5 places differently
3. **Link rot**: Connections break when systems update
4. **Search problems**: Can't search across repositories effectively
5. **Semantic confusion**: Same concept called different names in different systems

### Nautilus Solution: Interoperability Without Merging

Nautilus doesn't force repositories to merge. Instead:

1. **Each repository maintains its native format** (.info1, .pro2, SQL, GraphRAG, etc.)
2. **Lightweight adapters** translate format → standard `PortalEntry` protocol
3. **Bridge graph** captures semantic relationships across repositories
4. **Q6 coordinates** enable geometric similarity search
5. **Unified API** exposes all repositories through single query interface

**Benefits:**
- Each team can use their favorite format
- No lock-in to centralized schema
- Evolutionary: add repositories incrementally
- Resilient: if one system breaks, others continue working

---

## 🏗️ Architecture

### System Diagram

```
info1  pro2  meta  data2  data7  graphrag  daten22  legal  continuum  ai_research
  │      │      │      │       │        │         │       │          │
  └──────┴──────┴──────┴───────┴────────┴─────────┴───────┴──────────┘
                                        │
                           ⬡ Nautilus Portal v1.2
                    ┌───────────────────┼──────────────────┐
                    │                   │                  │
        BaseAdapter │        PortalEntry │        BridgeRegistry
        (14 types)  │        (unified    │        (33 rel types)
                    │         format)    │
        ┌──────────┴──────────────┴──────────┐
        │                                     │
     📱 CLI Portal              🌐 REST API        💻 HTML Portal
    portal.py --query          api.py :8080       --serve :8000
   Text output + ranking      JSON responses      Interactive SPA
```

### Core Components

#### 1. **BaseAdapter** (Extensible Protocol)

Every repository gets an adapter implementing `BaseAdapter`:

```python
class BaseAdapter(ABC):
    name: str                           # "info1", "pro2", etc.
    
    def fetch(self, query: str) -> list[PortalEntry]:
        """Find entries matching query."""
        
    def describe(self) -> dict:
        """Format metadata, stats."""
        
    def validate(self, entry: PortalEntry) -> bool:
        """Check entry integrity."""
```

**14 Adapters Included:**
- Native: `info1`, `pro2`, `meta`, `data2`, `data7`, `infosystems`, `ai_agents`, `graphrag`, `daten22`, `legal`, `continuum`, `ai_research`
- Extensible: `auto.py` (auto-detect), `obsidian.py`, `arxiv.py`, `github_topic.py`, `jsonl.py`, `conversation.py`

#### 2. **PortalEntry** (Unified Format)

```python
@dataclass
class PortalEntry:
    id: str                    # Unique ID across portal
    title: str                 # Human-readable title
    source: str                # "svend4/pro2" etc.
    format_type: str           # "concept", "document", "graph", etc.
    content: str               # Main content
    metadata: dict             # Format-specific metadata
    links: list[str]           # Cross-references to other entries
    q6: str = ""              # Optional Q6 coordinate (6 binary digits)
    score: float = 0.0        # Relevance score (0–1)
```

#### 3. **BridgeRegistry** (Semantic Graph)

Links entries across repositories using **typed relationships**:

```python
class BridgeRegistry:
    bridges: list[Bridge]
    
    # 33 relationship types:
    # - analogy: "X is to Y as A is to B"
    # - derivation: "B follows from A"
    # - projection: "A projected onto different domain is B"
    # - embedding: "A as special case of B"
    # - isomorphism: "A and B structurally identical"
    # + transitive composition
```

**Example Bridge:**
```
info1:concept:learning ─[analogy]─> pro2:q6:110100
     (learning)             (complexity)
   
Via: "Learning adapts behavior → complex system evolving"
```

#### 4. **Annotation System** (Protocol 3)

Community-maintained metadata:

```python
class Annotation:
    target: str                # PortalEntry ID
    creator: str               # Author
    type: str                  # "review", "flag", "enhancement", "conflict"
    content: str               # Comment text
    timestamp: datetime
    severity: Literal["info", "warning", "critical"]  # For flags
    resolved: bool
```

---

## ⚡ Quick Start

### Installation

```bash
git clone https://github.com/svend4/nautilus
cd nautilus
python3 -m pip install -r requirements.txt  # Empty in v1.2 (zero deps)
```

### CLI Usage

**Simple Concept Search:**
```bash
python portal.py --query "синтез"
# Output: Ranked list of concepts matching "synthesis"
```

**Web Portal (Interactive):**
```bash
python portal.py --serve
# Open: http://localhost:8000
# → Live search, graph visualization, Q6 map
```

**REST API:**
```bash
python api.py
# Listens on http://localhost:8080
# Try: http://localhost:8080/api/query?q=синтез&ranked=1
```

**Analysis Tools:**
```bash
python health_check.py           # Overall ecosystem health (0–100)
python validate_links.py         # Check 317 cross-links
python gap_detection.py          # Find gaps in Q6 coverage
python tfidf_search.py "запрос"  # Semantic search
python cluster.py --radius 1     # Cluster by Q6 distance
```

### Docker

```bash
docker compose up portal api
# Portal: http://localhost:8000
# API: http://localhost:8080
```

---

## 🔌 REST API Reference

### Endpoints

#### **Query with Ranking**
```
GET /api/query?q=синтез&ranked=1
```
- Input: Search string, optional ranking flag
- Output: List of `PortalEntry` objects, optionally ranked by relevance
- Example: Find all concepts related to "synthesis"

#### **Health Check**
```
GET /api/health
```
- Output: `{"score": 85, "adapters": [...], "bridges": {...}}`
- Checks all 14 adapters, validates Q6 coverage, confirms links

#### **Link Validation**
```
GET /api/links
```
- Output: Validation report (317 total, 0 broken in v1.2)
- Checks all cross-references for consistency

#### **Q6 Neighbors (Hamming Distance)**
```
GET /api/neighbors?q6=110001&dist=1
```
- Input: Q6 coordinate, distance (1–6)
- Output: Concepts within Hamming distance N
- Use case: Find semantically nearby concepts

#### **Bridge Graph Traversal**
```
GET /api/bridge?id=pro2:bidir&hops=2
```
- Input: Entry ID, hop count
- Output: Graph of connections up to N hops away
- Use case: See how concept X relates to Y through intermediate concepts

#### **Q6-Based Conflict Detection**
```
GET /api/bridge_conflicts
```
- Output: Protocol 3 flags where bridges disagree
- Use case: Find inconsistencies needing human review

#### **Annotation System**
```
GET /api/annotations?target=<id>
POST /api/annotations
```
- Get/add annotations (reviews, flags) to entries
- Supports collaborative curation

#### **Metrics (Prometheus)**
```
GET /metrics
```
- Output: Prometheus text-format metrics
- Includes: query latency, adapter health, bridge stats

### Full OpenAPI Spec

See [`openapi.yaml`](openapi.yaml) for detailed schema.

---

## 🔗 Adapters & Integration

### How to Add a Repository

**Option A: Minimal (5 minutes)**

Create `nautilus.json` in repository root:
```json
{
  "name": "my-repo",
  "format": "my-format",
  "native_unit": "document",
  "compatibility": 1,
  "q6": "010100",
  "source": "https://github.com/user/my-repo"
}
```

**Option B: Custom Adapter (Full Control)**

```python
# adapters/my_repo.py
from adapters.base import BaseAdapter, PortalEntry

class MyRepoAdapter(BaseAdapter):
    name = "my-repo"
    
    def fetch(self, query: str) -> list[PortalEntry]:
        # Read from your repository format
        entries = []
        for doc in self.load_documents():
            if query.lower() in doc['content']:
                entries.append(PortalEntry(
                    id=f"my-repo:{doc['id']}",
                    title=doc['title'],
                    source="svend4/my-repo",
                    format_type="document",
                    content=doc['content'],
                    q6=doc.get('q6', ''),
                    links=doc.get('links', [])
                ))
        return entries
    
    def describe(self) -> dict:
        return {
            "format": "my-format",
            "native_unit": "document",
            "count": len(self.load_documents()),
            "q6_coverage": self.analyze_q6()
        }

# Register in portal.py:
# ADAPTERS = [..., MyRepoAdapter()]
```

### Built-in Adapters

| Adapter | Input | Purpose |
|---------|-------|---------|
| **info1** | `.info1` Markdown | Documents with −4..+4 alpha levels |
| **pro2** | `.pro2` YAML/JSON | Concepts, graph structure |
| **meta** | `.meta` YAML | 256 CA-rules + I Ching hexagrams |
| **data2** | `.data2` JSON | 310+ volumes of unified theory |
| **graphrag** | JSON + GraphRAG | Knowledge graph + community detection |
| **auto** | `nautilus.json` | Auto-detect format |
| **obsidian** | `.md` vault | Local Obsidian notes |
| **arxiv** | arXiv API | Academic papers (cached 12h) |
| **jsonl** | `.jsonl` files | Generic JSON-line format |

---

## 🌉 Bridge System

### Concept: Typed Semantic Relationships

Bridges express how concepts in different repositories relate:

```
info1:learning ─[embedding]─> pro2:q6:110100
     ("learning")        (computational complexity 110100)

Bridge: "Learning process embeds within computational hierarchy"
Type: embedding (special case relationship)
Strength: strong (confidence 0.9)
Verifier: AI verifier + human vote
```

### 33 Bridge Types

**Fundamental:**
- `identity`: Same concept, different names/formats
- `analogy`: X:Y :: A:B relationship
- `derivation`: B logically follows from A
- `projection`: A from one domain → A' in another domain
- `embedding`: A as special case of B
- `isomorphism`: A and B structurally identical

**Composite:**
- `transitive_closure`: Chains of relationships
- `invert`: Reverse relationship direction
- `compose`: Bridge(A→B) + Bridge(B→C) = Bridge(A→C)

### Bridge Algebra v2.0

Bridges compose:
```python
# Given: A ─[derivation]─> B  and  B ─[projection]─> C
# Then:  A ─[compose(derivation, projection)]─> C
#
# Operations:
bridge1.compose(bridge2)        # Chain bridges
bridge1.transitive_closure()    # Expand full graph
bridge1.invert()                # Reverse direction
```

### Conflict Detection (Protocol 3)

When two bridges disagree on a connection:

```
Bridge 1: "pro2:q6:110001" ─[isomorphism]─ "meta:hexagram:0xAB"
Bridge 2: "pro2:q6:110001" ─[analogy]─ "meta:hexagram:0xAB"

→ Flag: CONFLICT_TYPE_MISMATCH
→ Severity: warning
→ Needs review: human vote to decide
```

---

## 🧮 Q6 Coordinate System

### Concept

**Q6-space** = 6-dimensional binary hypercube:
- 64 total vertices (2^6)
- Coordinate = 6 binary digits (e.g., "110001")
- Distance = Hamming distance (how many bits differ)

```
"000000" (all 0)
  ↓
"000001", "000010", "000100", etc. (Hamming distance 1)
  ↓
"110001", "101010", etc.
  ↓
"111111" (all 1)
```

### Semantic Mapping

**I Ching Correspondence:**
- 64 hexagrams ↔ 64 Q6 vertices
- Classical "Book of Changes" classifies all situations

**Wolfram CA Correspondence:**
- 256 elementary cellular automata → grouped into 64 classes
- Classification by behavior patterns

**Domain-Specific Mapping:**
- Each domain (AI, biology, physics, etc.) gets Q6-interpretations
- Learning: "010100" = exploratory + structured
- Synthesis: "110010" = combining + creating

### Usage in Nautilus

**Similarity Search:**
```
query: "quantum computing"
result_q6: "101100"

Find neighbors:
  Hamming dist 1: "101101", "101110", "111100" ← very similar
  Hamming dist 2: "111101", "001100" ← moderately similar
  Hamming dist 3+: → less similar
```

**Interactive Q6 Map:**
```
Open q6_map.html in browser
→ Visualize 6D hypercube as 2D map (dimensionality reduction)
→ Hover on vertex to see concepts at that coordinate
→ Heatmap shows concept density per coordinate
```

---

## 🔧 Analysis Tools

### Health Check

```bash
python health_check.py
```

**Output:**
```
⬡ Nautilus Ecosystem Health Report v1.2
─────────────────────────────────────────
Overall Score:                   85/100 ✅
Adapter Health:                  13/13 ✅
Bridge Integrity:                33/33 🔗
Q6 Coverage:                     58/64 (90%) 🎯
Link Validation:                 317/317 ✅
Semantic Conflicts:              2 ⚠️ (review needed)
TF-IDF Freshness:                207 docs
Last Sync:                       1h ago

Recommendations:
  - 6 Q6 vertices under-represented (gap_detection.py)
  - 2 bridge conflicts flagged (Protocol 3)
```

### Gap Detection

```bash
python gap_detection.py
```

**Output:**
```
Q6 Coverage Analysis (BFS from populated vertices)
─────────────────────────────────────────────────
Covered:        58/64 (91%)
Gaps:           6/64 (9%)
  - 010000: No concepts
  - 101000: No concepts
  - 110000: No concepts
  ...

Recommendation: Create concepts for high-connectivity vertices
```

### TF-IDF Semantic Search

```bash
python tfidf_search.py "квантовые вычисления"
```

**Output:**
```
Top results for "квантовые вычисления":
1. data2:volume:042  "Quantum mechanics in ETD" (score: 0.94)
2. ai_research:paper:quantum_ml  "ML for quantum systems" (score: 0.87)
3. pro2:concept:superposition  "Quantum superposition" (score: 0.81)
```

### Clustering by Q6-Proximity

```bash
python cluster.py --radius 1
```

**Output:**
```
Cluster 1 (center: 110001):  5 concepts
  - pro2:complexity:NP
  - info1:decision-making
  - meta:hexagram:0xAB
  - ai_research:planning
  - data7:transformation

Cluster 2 (center: 101010):  7 concepts
  ...
```

---

## 🤝 Contributing

### Adding New Repositories

1. **Create adapter** or `nautilus.json` (see Integration section)
2. **Register** in `portal.py` and `nautilus.json` registry
3. **Define bridges** to existing concepts
4. **Test** with `python health_check.py`
5. **Submit PR** with documentation

### Contributing Bridges

1. **Identify connection**: Concept A from repo1, concept B from repo2
2. **Choose bridge type**: analogy, derivation, projection, etc.
3. **Document**: Explain relationship in a note or pull request
4. **Test**: Run conflict detection to ensure consistency
5. **Annotation**: Add via `/api/annotations` or directly

### Contributing Annotations

```bash
# Add review annotation
curl -X POST http://localhost:8080/api/annotations \
  -H "Content-Type: application/json" \
  -d '{
    "target": "pro2:concept:learning",
    "creator": "you",
    "type": "review",
    "content": "Consider adding connection to AI agents",
    "severity": "info"
  }'
```

---

## ❓ FAQ

**Q: Why use Q6-space instead of normal semantic embeddings?**
A: Q6 is interpretable, connects to classical philosophy (I Ching), and matches cellular automata theory. Also deterministic (no floating-point precision issues).

**Q: Does Nautilus require all repositories to adopt Q6?**
A: No. Adapters can emit Q6 or leave it empty. Portal still works. Q6 is optional optimization.

**Q: What happens if a repository format changes?**
A: Adapter gets updated. No impact on other repositories (loose coupling).

**Q: How do you handle conflicting information across repos?**
A: Protocol 3 flags it. Human reviewers resolve via annotations. Conflict visible in `/api/bridge_conflicts`.

**Q: Can I use Nautilus for my own knowledge system?**
A: Yes! Nautilus is format-agnostic. Create adapters for your repos, define bridges, run analysis tools.

**Q: Is there a performance cost to adding many repositories?**
A: Minimal if adapters are efficient. TF-IDF search is O(documents), bridge traversal is O(edges). Current config: sub-second queries for 207 docs + 33 bridges.

**Q: How do I ensure Q6 coordinates are consistent?**
A: See `gap_detection.py` and Protocol 3 conflict flags. Recommend team discussion on Q6 mapping before broad adoption.

---

## 🗺️ Roadmap

### v1.3 (Q2 2026)
- GraphRAG native support (better community detection)
- Embedding-based search (hybrid with TF-IDF)
- Annotation voting/consensus
- Mobile app for browsing

### v2.0 (Q4 2026)
- Multi-language support (English, Russian, Chinese)
- Federated Nautilus (instances talk to each other)
- Pluggable LLM for bridge suggestion
- Real-time sync across instances

### v2.5+ (2027+)
- Knowledge marketplace (buy/sell concept maps)
- Autonomous bridge discovery (AI-driven)
- Interactive Q6 exploration with AR
- Integration with academic citation networks

---

## 📄 Documentation Files

| File | Purpose |
|------|---------|
| `docs/STATUS_v1.2.md` | Technical status, metrics |
| `docs/CONCEPTUAL_STAGE.md` | Conceptual maturity analysis |
| `docs/BRIDGE_STATUS.md` | Bridge algebra details |
| `docs/ANNOTATION_SYSTEM.md` | Protocol 3 specification |
| `docs/ADAPTER_ROADMAP.md` | Adapter development plan |
| `INTEGRATION.md` | Integration guide |
| `PORTAL-PROTOCOL.md` | Formal protocol spec |
| `openapi.yaml` | REST API specification |

---

## 🏆 Project Statistics

| Aspect | v1.1 | v1.2 |
|--------|------|------|
| Python LOC | 6,782 | 8,733 ⬆️ |
| Adapters | 13 | 14 ⬆️ |
| Bridges | 0 | 33 🆕 |
| Cross-links | 187 | 317 ⬆️ |
| API Endpoints | 7 | 12 ⬆️ |
| Test Pass Rate | 100% | 100% ✅ |
| mypy Errors | 0 | 0 ✅ |
| External Deps | 0 | 0 ✅ |

---

**Last Updated:** v1.2 Release  
**Repository:** https://github.com/svend4/nautilus  
**License:** Apache 2.0  
**Status:** Production-ready, actively maintained
