# Web App

React + TypeScript frontend for Aneura Flow.

## Canvas

- `WorkflowCanvas.tsx` — Root canvas component; wraps the React Flow instance, manages node/edge state
- `CanvasControls.tsx` — Zoom, fit-to-view, minimap, and snap-to-grid controls
- `ConnectionLine.tsx` — Custom animated edge renderer for block connections

## Blocks

- `BlockNode.tsx` — Base block node component; renders any block type with its handles, label, and status indicator
- `BlockLibrary.tsx` — Left sidebar panel listing all available block categories and draggable block entries
- `BlockRegistry.ts` — Declares every block type: category, display name, default parameters, and input/output handle schema

## Panels

- `PropertiesPanel.tsx` — Right sidebar; shows editable parameters for the currently selected block
- `OutputPanel.tsx` — Bottom panel; displays execution logs, errors, and result summaries after a run

## Toolbar

- `Toolbar.tsx` — Top bar with Run, Stop, Export (Python / Jupyter), Save, and global settings

## Visualization

- `VisualizationViewer.tsx` — Renders visualization outputs (topomaps, PCA plots, histograms, etc.) streamed back from the backend; can be embedded inline within a block node or in the output panel

## Store

- `workflowStore.ts` — Zustand store for the workflow graph: nodes, edges, and block parameter values
- `executionStore.ts` — Zustand store for run state: status, per-node progress, streamed results, and errors

## Lib

- `apiClient.ts` — HTTP + WebSocket/SSE client for communicating with the Python execution backend
- `workflowSerializer.ts` — Converts the workflow graph to the backend execution payload and to Python / Jupyter export
- `blockTypes.ts` — Shared TypeScript types and interfaces: `BlockDef`, `WorkflowNode`, `WorkflowEdge`, `ParamSchema`, `RunResult`
