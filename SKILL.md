---
name: excalidraw-diagram
description: |
  Transforms ideas, scripts, or documents into structured Excalidraw diagrams that 'argue visually.' Use this when you need to explain complex concepts through diagrams that mirror the logic of the subject matter. Use when user says: "create a diagram to explain", "argue visually", "build an Excalidraw diagram", "visualize this workflow".
source: "/tmp/excalidraw-skill-transcript.txt"
extracted: "2026-03-03"
---

# Excalidraw Diagram Generation And Visual Reasoning

## Core Rules

- Always ensure the visual structure mirrors the behavior or logic of the concept being explained.
- Prioritize 'visual arguments' where the layout and connections explain the concept even if text is removed.
- Use a consistent color palette and hierarchy of information to maintain brand and clarity.
- Ensure every diagram allows a viewer to learn something concrete and actionable.
- Implement a visual validation loop by rendering the diagram to a PNG and reviewing it for imperfections.
- Break complex diagrams into sections to avoid exceeding model output token limits.
- Iterate on the starting point with directed updates to fix janky arrows, layout issues, or color inconsistencies.

## When to Apply

- When a text-based explanation is insufficient for a visual learner.
- When you need to visualize workflows from source materials like scripts, PDFs, or code files.
- When creating educational content that requires a high degree of visual clarity.
- When the final output must be an editable JSON file compatible with Excalidraw or Obsidian.

## Anti-Patterns

- Don't create 'blocky' diagrams that rely solely on boxes and straight lines.
- Avoid accepting the first iteration of a diagram without visual self-validation.
- Don't attempt to generate massive, high-depth diagrams in a single token-heavy pass.
- Avoid using random or inconsistent colors that don't follow a predefined system.

## Workflow

1. Assess the depth of the diagram to decide between a single-pass or section-by-section build.
2. Map the necessary visual patterns, shapes, and labels required to represent the idea.
3. Generate the initial Excalidraw JSON file based on the mapped patterns.
4. Render the diagram and capture a visual snapshot (PNG) for review.
5. Critique the visual snapshot for hierarchy, flow, and specific imperfections.
6. Perform directed edits on the JSON file to refine the diagram based on the critique.
7. Iterate the validation loop until the visual structure effectively argues the concept.

## Examples

- A meta-diagram that explains the Excalidraw skill workflow itself through multiple iterations.
- A diagram generated from a YouTube script to help visualize the video's structure for production.
- A technical flow-chart that uses specific color palettes and section-based generation to stay within token limits.
