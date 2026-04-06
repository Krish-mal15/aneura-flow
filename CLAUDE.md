# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

# CLAUDE.md

This file provides guidance to Claude Code when working with this repository.

## Project overview

**Aneura Flow ** is an open-source web platform for neural data analysis, described as "n8n for EEG". Users can build visual block-based workflows for processing, analyzing, and modeling neural data — primarily EEG — without writing boilerplate. Workflows can be exported as Python source code. An AI agent that generates workflows from plain text prompts is planned for a later phase.

The primary goal is to accelerate BCI experimental software development by streamlining neural data processing, modeling, and visualization

The closest reference point is Science Corp's Nexus app, but this project is open-source, hardware-agnostic, and significantly more extensible.

## Responsibilities

**Claude owns the frontend MVP entirely.** This includes the workflow canvas, block library UI, drag-and-drop interactions, visualization components, and any other interface work.

**The human developer owns the backend processing modules** — MNE-Python based signal processing, scikit-learn/PyTorch ML blocks, file ingestion, and the Python execution engine.

## Core user flows to keep in mind

1. User uploads one or more `.edf` files or other neural data files (ex: .set, .fif, etc)
2. User builds a processing pipeline by dragging and connecting blocks on a canvas (denoise, filter, epoch, visualize, classify, etc.)
2.5 User can finetune parameters or even set up optimizers
3. User can insert visualization blocks anywhere in the pipeline to inspect the algorithm (ex: latent state spaces) at that stage
4. User can download the full workflow as a Python script or Jupyter notebook
5. (Later) User describes a workflow in plain text and an agent builds it for them

It have an aesthetic, simplistic theme simialr to n8n or other workflow builders and seamlessly integrate LLM/agents and handle user data accordingly.
For LLMs or APIs, need to determine how since this is a free product so users need to provide everything. Such as OpenClaw and providing model to use.

## Stack

To be decided. Update this section once the stack is confirmed, including:
- Frontend framework and canvas library
- Backend language and framework
- How the frontend communicates with the Python processing backend
- Package manager and monorepo structure if applicable

## Commands

To be added once the project is scaffolded. Will include:
- Dev server
- Build
- Lint
- Test (single file and full suite)
- Any required environment variables

## Architecture notes

To be added. Key decisions that will need documenting:
- Block protocol (how blocks declare input/output types)
- How the workflow graph is serialized and sent to the backend for execution
- How run events are streamed back to the frontend (SSE or WebSocket)
- How source code export is generated from a workflow definition

## When the project is set up

Once development begins, update this file with:
- Build, lint, and test commands (e.g., `npm run build`, `npm test`, `npm run lint`)
- How to run the dev server and any required environment variables
- The chosen architecture (custom n8n nodes, standalone app, etc.)
- How to run a single test file
