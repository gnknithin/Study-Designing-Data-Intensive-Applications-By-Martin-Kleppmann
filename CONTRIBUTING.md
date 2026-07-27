# Contributing to DDIA Study Guide

Welcome! This repository is dedicated to transparent, step-by-step deconstructions of concepts from *Designing Data-Intensive Applications* by Martin Kleppmann.

## ⚙️ Branching Model

We follow a strict Git flow to keep history clean and searchable:

* **`main`**: Published, stable baseline corresponding to completed chapter reviews.
* **`dev`**: Active integration branch where all work is staged.
* **`chXX-name`**: Short-lived feature branches for specific chapter drafting (e.g., `ch01-foundations`).
* **`issue-XX-description`**: Feature branches off `dev` created to address community discussions or fixes.

## 💬 How to Contribute or Start a Discussion

1. **Ask a question or report an issue:** Open an [Issue](../../issues) describing the concept, diagram, or code example you want to discuss.
2. **Propose changes:** 
   * Fork the repo and checkout a branch off `dev`: `git checkout -b issue-<number>-<description> origin/dev`
   * Make your edits following our `.editorconfig` rules.
   * Format commit messages using the Angular convention: `type(scope): subject` (e.g., `docs(ch01): clarify p99 tail latency definition`).
   * Submit a Pull Request targeting the **`dev`** branch.