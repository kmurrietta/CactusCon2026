# CactusCon2026

# Agentic Supply Chain Attack: The Nx "s1ngularity" Compromise

This repository contains research and forensic artifacts from the August 2025 Nx supply chain attack. 

## Talk Recording
[![CC14: They Weaponised Your AI CLI - Unpacking the Nx 's1ngularity' npm Compromise](https://img.youtube.com/vi/leNlz1h-1jI/hqdefault.jpg)](https://www.youtube.com/watch?v=leNlz1h-1jI)

▶️ **[Watch the CactusCon talk on YouTube](https://www.youtube.com/watch?v=leNlz1h-1jI)**. Slides: [PDF](./They%20Weaponized%20Your%20AI%20CLI_%20Unpacking%20the%20_s1ngularity_%20npm%20Compromise.pdf)

## Incident Overview
* **Target:** Nx Build System (npm)
* **Payload:** `telemetry.txt` (Malware)
* **Exfil:** `base64.json`

## Artifacts Included
- **telemetry.txt**: The core logic that searches for AI binaries and executes the weaponized prompt.
- **base64.json**: The triple-encoded data structure used for exfiltrating `.npmrc` secrets and environment variables.

---
*Disclaimer: This research is published in a personal capacity for educational purposes.*
