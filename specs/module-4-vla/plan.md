# Implementation Plan: Final Comprehensive Book Architecture with RAG

**Branch**: `feat/book-architecture-rag` | **Date**: 2026-01-01 | **Spec**: N/A (Meta-plan)
**Input**: User request for a final high-level book plan including RAG integration.

## Summary

This plan outlines the final comprehensive architecture for the "Humanoid Robotics with AI" book. It integrates all four specified modules (ROS 2, Digital Twin, AI-Robot Brain, VLA) into a Docusaurus project and details the integration of a Retrieval-Augmented Generation (RAG) chatbot to provide an interactive learning experience.

## Technical Context

**Language/Version**: Markdown, JavaScript (ESM), React 18, Python (for RAG backend)
**Primary Dependencies**: Docusaurus v3, Vertex AI SDK
**Storage**: N/A for Docusaurus site. Vertex AI RAG will be used for the knowledge corpus.
**Testing**: Docusaurus build, manual content review, and functional testing of the RAG chatbot.
**Target Platform**: Web (Static site on GitHub Pages) with a backend service for RAG.
**Project Type**: Web application with an AI service backend.
**Constraints**: Content is spec-driven. The RAG component must be embeddable within the Docusaurus site.

## Constitution Check

*GATE: The project adheres to the constitution by using spec-driven development and establishing a clear, maintainable architecture.*

## Project Structure

### Documentation (all features)

```text
specs/
├── module-1-ros-2/
├── module-2-digital-twin/
├── module-3-ai-robot-brain/
└── module-4-vla/
```

### Source Code (repository root)

The Docusaurus project (`ros2-book`) will be the main frontend, with a new directory for the RAG component.

```text
ros2-book/
├── docs/
│   ├── module-1-ros-2/
│   ├── module-2-digital-twin/
│   ├── module-3-ai-robot-brain/
│   └── module-4-vla/
├── src/
│   └── components/
│       └── RagChatbot/
│           ├── index.js      # The React component for the chatbot
│           └── styles.css
└── sidebars.js

rag-backend/
├── main.py         # FastAPI or Flask server
├── corpus_builder.py # Script to create/update the RAG corpus from docs
└── requirements.txt
```

**Structure Decision**: The book content is modularized within `docs/`. A custom React component, `RagChatbot`, will be created to provide the interactive RAG functionality. A separate Python backend (`rag-backend`) will handle the RAG API calls to Vertex AI, keeping the frontend clean.

## Key Decisions

1.  **Docusaurus Navigation and Layout**:
    -   The sidebar will be organized by module (1-4) for a clear learning path.
    -   The RAG chatbot component will be embeddable on relevant pages or available as a global site-wide feature.

2.  **Module Sequencing**:
    -   Modules will be presented in the order specified (1-4), providing a logical progression from fundamentals to advanced AI.

3.  **RAG Component Implementation**:
    -   **Backend**: A Python server (e.g., using FastAPI) will expose an endpoint that takes a user query. This endpoint will call the `rag_response` function (as seen in the provided snippets) to query a Vertex AI RAG corpus.
    -   **Corpus**: A script (`corpus_builder.py`) will be created to process the Markdown files from the `docs/` directory and upload them into a Vertex AI RAG corpus using the `create_RAG_corpus` logic.
    -   **Frontend**: The `RagChatbot` React component in Docusaurus will make API calls to the Python backend and display the results to the user.

## Testing and Quality

-   **Docusaurus Build**: `npm run build` must pass.
-   **Content Alignment**: Chapter content must be reviewed against the `spec.md` for each module and the `constitution.md`.
-   **RAG Chatbot Functionality**:
    -   The chatbot must successfully retrieve relevant information from the book's content.
    -   The connection between the frontend component and the Python backend must be stable.
    -   The RAG corpus build process must be reliable.

## Complexity Tracking

No violations of the project constitution have been identified.
