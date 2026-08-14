# HSEQ Visual Inspection Agent

An enterprise-grade Safety Inspector built to analyze visual inputs (site photographs, CCTV streams) and identify non-conformances against strict standards like ISO 45001, ISO 14001, and OSHA.

## Key Capabilities

*   **PPE & Life-Saving Rules Compliance:** Detects mandatory PPE (hard hats, safety glasses, high-vis clothing) and 100% tie-off compliance for working at heights.
*   **Housekeeping & Environmental Hazard Detection:** Identifies blocked egress routes, improper chemical storage, uncontained spills, and uncontrolled dust.
*   **Structural & Equipment Safety Verification:** Scans scaffolding tags, excavation/trenching hazards, and improper ladder usage.

## Architecture & Safeguards

This agent is built with robust reliability measures for enterprise deployment:
*   **Chain-of-Thought (CoT) Reasoning:** Forces sequential analysis (Zone -> Element -> Violation -> Severity) before rendering a verdict.
*   **Pydantic Validation:** Ensures structured, deterministic observation reports (JSON/Markdown) for downstream regulatory mapping.
*   **Human-in-the-Loop:** Requires human approval gating before executing side effects (e.g., logging violations to databases).
*   **Anti-Injection Protocol:** Explicit "I don't know" fallback path to mitigate prompt injection.

## Application Interface (Streamlit)

The UI is designed with a specific dark/light mode toggle and a custom color palette:
*   **Palette:** Cream/kraft base (`#F2E9DA`), terracotta (`#BF5B3E`) for user messages, and deep olive (`#6B7245`) for agent responses.
*   **Features:** Double-rule header, monospace index lines, and hand-set chip suggestions.

## Developer

**JAHANZAIB MUHAMMAD TALIB**
*   **Role:** HSEQ AI Engineer
*   **Email:** Jahanzebsiyal4@outlook.com
*   **LinkedIn:** [https://www.linkedin.com/in/jahanzaibhse/](https://www.linkedin.com/in/jahanzaibhse/)
