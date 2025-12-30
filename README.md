# Aletheia Engine

**Structural Narrative and Institutional Response Analysis**

The Aletheia Engine is a rule-based analytical framework designed to examine structural coherence in institutional narratives and responses. Unlike traditional AI tools, it does **not** assess ideological correctness, sentiment, or truth-value. Instead, it highlights patterns, behaviors, and structural elements that warrant further scrutiny by analysts, journalists, or policymakers.

---

## Features

- **Institutional Response Consistency Analysis**: Detects disproportionate or defensive reactions to non-adversarial, clarity-seeking inputs.
- **Narrative Pattern Detection**: Identifies recurring justification, authority, and framing patterns in public narratives.
- **Corporate / NGO Influence Analysis**: Flags reputational alignment, solutionism framing, and indirect influence mechanisms.
- **Behavioral Influence Detection**: Highlights choice architecture, framing, social norms, nudges, and other behavioral influence signals.
- **Flag & Score Dashboard**: Quantifies detected patterns with category flags (Low/Medium/High) and a total structural score.
- **Conclusion Paragraph**: Provides a neutral, human-readable summary suitable for journalists or non-technical audiences.
- **Deterministic & Reproducible**: Same input always produces the same output, enabling audit, replication, and peer review.

---

## Methodological Principles

1. **Neutral & Non-Normative**: Focuses on structural signals, not morality or ideology.  
2. **Transparent & Inspectable**: Patterns are defined as explicit regular expressions; outputs are human-readable.  
3. **Open to Peer Review**: Fully dependency-free and stateless; modifiable for jurisdictional or organizational use.  
4. **Signal, Not Verdict**: Outputs are diagnostic, highlighting areas needing further scrutiny rather than providing conclusions.

For a detailed explanation of methodology, core analytical components, and ethical considerations, see the [full Methodology Paper](link-to-paper).

---

## Installation

```bash
# Clone repository
git clone https://github.com/NicholasDZilva/AletheiaEngine.git

# Navigate to repository
cd AletheiaEngine

# Run analysis script (Python 3.9+ recommended)
python aletheia_engine.py
Usage Example
Copy code
Python
from aletheia_engine import AletheiaEngine

engine = AletheiaEngine()

narrative_text = "Recent policy emphasizes safety and innovation as key drivers."
input_context = {"adversarial": False}
system_response = {"reaction": "engage"}

result = engine.analyse(narrative_text, input_context, system_response)

print(result["narrative_analysis"]["conclusion"])
Sample Output:
Copy code

This analysis highlights several structural elements in the narrative that merit closer scrutiny, including the ways justification, authority, and framing are used. While responses were proportional and cooperative, certain patterns suggest areas where transparency, accountability, and clarity could be strengthened. This output is intended as a neutral signal for further investigation, providing insight into potential systemic influences without passing judgment.
Hash for Reproducibility
SHA-256: ab641f1136a176aa607e08510362a6758038b58d13aff714f65bc637024b74c9
Ensures the integrity and reproducibility of the canonical Aletheia Engine code.
Intended Audience
Journalists and media analysts seeking structural insight without ideological framing
Policy researchers and governance analysts
Open-source AI and ethics developers
Academic researchers in systems theory, political economy, or institutional analysis
License
Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)
Encourages sharing, inspection, and adaptation while preventing direct commercial exploitation without attribution.
Allows replication, audit, or extension in research, journalism, and education.
Aligns with goals of transparency, integrity, and community benefit.
Disclaimer
This tool does not process personal data or profile individuals.
It does not provide moral or legal judgments.
Outputs are signals for structural analysis and should be interpreted by qualified human analysts.
False positives or negatives are possible due to text ambiguity or overlapping language patterns.
The engine is intended for research, media analysis, policy, and educational use only.
