# Crankshaft Angular Velocity Dynamics

**Advanced Torsional Dynamics for Combustion Optimisation — A Multi-Degree-of-Freedom Framework for Marine Diesel Applications**

[![Status](https://img.shields.io/badge/Status-Collaboration_Whitepaper-blue)]() [![Version](https://img.shields.io/badge/Version-1.1-green)]() [![License](https://img.shields.io/badge/License-MIT-blue)]()

> **v1.1 (2026-08):** corrected overstatement — the IMEP ±5% figure is now framed as a literature-established *target* (Taraza, SAE 2002-01-0331), not an achieved result; Wärtsilä's 2.5 g/kWh SFOC figure re-attributed to their ICC system; benefit claims marked as projections. See §10.2 Acknowledged Limitations: nothing here has been validated on a physical engine.

## What this is

A collaboration whitepaper proposing **cylinder-specific combustion pressure reconstruction from crankshaft angular velocity alone** on large marine diesels:

* High-resolution crank encoders (0.1–0.5° vs the 6° used in OBD-II misfire detection)
* Multi-Degree-of-Freedom lumped-parameter torsional model replacing the rigid-body assumption
* Extended Kalman Filter with explicit Jacobians solving the inverse problem (torque pulses → IMEP)
* Marine-specific handling of propeller load rejection and deterministic mechanical noise
* Target benefits: 2–4% SFOC reduction, 40–55% torsional vibration reduction [PROJECTED — see limitations]

**Honest positioning:** the accuracy target comes from published research (Taraza, SAE 2002-01-0331); commercial in-cylinder systems such as Wärtsilä's ICC already deliver measured ~2.5 g/kWh savings. This framework's untested claim is that an encoder-only MDOF-EKF approach can reach useful accuracy at a 10:1 cost advantage for V12/V16 platforms. No prototype exists; §8 defines the pilot study protocol that would test it.

## Status

* Nothing built or measured — this is a theoretical foundation plus a falsifiable pilot protocol (Bergen B33:45 / MTU 4000 class engines proposed)
* Seeking collaboration: marine diesel integrators, encoder manufacturers, classification societies
* Based on an original idea by Mark Nickleson

## Repository contents

* `crankshaft-angular-velocity-dynamics-final v1.0.pdf` / `.docx` — the whitepaper (v1.1 content)
* MIT licence

## Contact

Aaron Garcia ([aaron@garcia.ltd](mailto:aaron@garcia.ltd)), Independent Researcher.
