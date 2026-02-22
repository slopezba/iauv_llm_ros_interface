# Enhanced I-AUV Manipulation – LLM ROS Interface

This repository provides the complete system prompt, command schema, and interaction examples used in the paper:

Enhanced I-AUV Manipulation Capabilities using Multi-Camera Perception and LLM-Based Interaction

To be published in:
Journal of Ocean Engineering – Special Issue AUV2026

## Purpose
This repository enables reproducibility of the LLM-based natural language interface used to control an Intervention Autonomous Underwater Vehicle (I-AUV).

Natural Language → LLM Agent → ROS Commands → Robot Control Stack

The interface outputs:
- valid ROS Noetic commands
- or `false` for unsupported or unsafe instructions.
