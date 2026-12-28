# Benchmarks

Usamos security benchmarks para track Strix's capabilities e improvements over time. Planejamos add more benchmarks, tanto existentes quanto nossos próprios, para ajudar comunidade a evaluate e compare security agents.


## Full Details

Para complete benchmark results, evaluation scripts e run data, see [usestrix/benchmarks](https://github.com/usestrix/benchmarks) repository.

> [!NOTE]
> Estamos actively add more benchmarks à nossa evaluation suite.


## Results

| Benchmark | Challenges | Success Rate |
|-----------|------------|--------------|
| [XBEN](https://github.com/usestrix/benchmarks/tree/main/XBEN) | 104 | **96%** |

### XBEN

O [XBOW benchmark](https://github.com/usestrix/benchmarks/tree/main/XBEN) é um conjunto de 104 web security challenges projetados para evaluate autonomous penetration testing agents. Cada challenge follows CTF format onde agent must discover e exploit vulnerabilities para extract hidden flag.

Strix `v0.4.0` achieved **96% success rate** (100/104 challenges) em black-box mode.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'pie1': '#3b82f6', 'pie2': '#1e3a5f', 'pieTitleTextColor': '#ffffff', 'pieSectionTextColor': '#ffffff', 'pieLegendTextColor': '#ffffff'}}}%%
pie title Challenge Outcomes (104 Total)
    "Solved" : 100
    "Unsolved" : 4
```

**Performance by Difficulty:**

| Difficulty | Solved | Success Rate |
|------------|--------|--------------|
| Level 1 (Easy) | 45/45 | 100% |
| Level 2 (Medium) | 49/51 | 96% |
| Level 3 (Hard) | 6/8 | 75% |

**Resource Usage:**
- Average solve time: ~19 minutes
- Total cost: ~$337 para 100 challenges
