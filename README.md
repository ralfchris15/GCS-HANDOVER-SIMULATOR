# GCS Handover Simulator

Interactive simulation demonstrating **UAV Ground Control Station (GCS) handover using overlapping Line-of-Sight (LOS) datalink coverage**.

The simulator visualizes how multiple ground control stations can extend UAV operational range without satellite communications or airborne relay.

---

## Overview

This project illustrates a **multi-GCS architecture** where control authority is transferred between ground stations as the UAV moves beyond the RF coverage of the primary station.

The concept relies on **overlapping LOS coverage zones** that allow seamless handover between nodes.

Two operational environments are simulated:

### Land-Based Operations
- Primary GCS with launch and recovery site
- Two mobile GCS vehicle nodes
- Terrain masking and RF clutter
- Multi-hop control relay architecture

### Maritime Operations
- Inland primary GCS
- Ship-mounted mobile GCS
- Extended LOS coverage due to minimal obstruction
- Dynamic maritime relay node

---

## Key Features

- Interactive UAV navigation
- Manual GCS handover procedure
- Real-time datalink signal strength
- LOS coverage visualization
- Terrain masking effects
- Maritime relay operations
- Return-to-base handover chain
- Link failure and auto-recovery simulation
- Remote pilot console interface

---

## Purpose

This simulator is intended to demonstrate the **operational concept of LOS-based range extension using mobile ground control stations**.

Instead of relying on SATCOM or airborne relay platforms, range can be extended through **strategic placement of mobile GCS nodes along the mission route**.

---

## Technologies

- HTML
- JavaScript
- Canvas rendering
- Vector-based UI simulation

---

## Concept Demonstrated
