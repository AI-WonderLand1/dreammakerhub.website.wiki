# 🌌 Ai-Wonderland: The Vision

Ai-Wonderland is a creative studio for building websites, apps, and 3D games. It integrates AI-driven generation with a high-performance 3D engine to allow for rapid, "local-first" development.

# 🛠 The Stack
3D Engine: High-performance rendering built on PlayCanvas and WebGL.

Visual Editor: A custom-built visual editor (inspired by the flexibility of Framer) for designing interfaces and scenes.

AI Orchestration: Backend logic for managing autonomous personas (Alice, Rick, etc.) to assist in the development lifecycle.

Infrastructure: Self-hosted workflow utilizing Oracle Cloud Infrastructure (OCI) and Docker for isolated workspace runtimes.

Workspace Setup
💻 Development Environment
The project is optimized for development on a Chromebook using the Linux (Crostini) environment.

Data Portability: Project files are often stored on external USB flash drives to ensure work can move between machines without cloud lock-in.

Deployment: Managed via Coder and Terraform for consistent environment spinning.


# Project Health
🚨 Current Status
The project is currently in a Stability Phase. We are actively:

Clearing 1,500+ CodeQL findings to ensure enterprise-grade reliability.

Fixing critical Null Pointer and Constant Assignment errors in core services like SupabaseProvider.

Transitioning from legacy VPS hosting to a unified OCI architecture.