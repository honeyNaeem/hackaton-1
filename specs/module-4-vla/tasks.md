---

description: "Task list for implementing Module 4."
---

# Tasks: Module 4 – Vision-Language-Action (VLA)

**Input**: Design documents from `specs/module-4-vla/`
**Prerequisites**: `plan.md`, `spec.md`. The Docusaurus project must be initialized and Modules 1, 2, & 3 content integrated.

## Phase 1: User Story 1 - Voice-to-Action (Priority: P1)

**Goal**: Create the content for the chapter on Voice-to-Action using OpenAI Whisper.

**Independent Test**: The "Voice-to-Action" chapter is visible under a new "Module 4" heading in the sidebar and renders correctly.

### Implementation for User Story 1

- [ ] **T401** [US1]: Create the content file `ros2-book/docs/module-4-vla/voice-to-action.md` with the material for this chapter.
- [ ] **T402** [US1]: Update `ros2-book/sidebars.js` to add a "Module 4" category and include the `voice-to-action` page within it.

---

## Phase 2: User Story 2 - Cognitive Planning (LLMs) (Priority: P1)

**Goal**: Create the content for the chapter on Cognitive Planning using LLMs.

**Independent Test**: The "Cognitive Planning (LLMs)" chapter is visible in the sidebar under Module 4 and renders correctly.

### Implementation for User Story 2

- [ ] **T403** [US2]: Create the content file `ros2-book/docs/module-4-vla/cognitive-planning.md` with the material for this chapter.
- [ ] **T404** [US2]: Add an entry for `cognitive-planning` to the "Module 4" category in `ros2-book/sidebars.js`.

---

## Phase 3: User Story 3 - Capstone: Autonomous Humanoid (Priority: P2)

**Goal**: Create the content for the Capstone project chapter.

**Independent Test**: The "Capstone: Autonomous Humanoid" chapter is visible in the sidebar under Module 4 and renders correctly.

### Implementation for User Story 3

- [ ] **T405** [US3]: Create the content file `ros2-book/docs/module-4-vla/capstone-autonomous-humanoid.md` with the material for this chapter.
- [ ] **T406** [US3]: Add an entry for `capstone-autonomous-humanoid` to the "Module 4" category in `ros2-book/sidebars.js`.

---

## Phase 4: RAG Component Implementation

**Purpose**: Integrate the RAG chatbot into the Docusaurus site.

- [ ] **T407**: Set up the `rag-backend/` directory, including `main.py` (FastAPI/Flask server), `corpus_builder.py`, and `requirements.txt`.
- [ ] **T408**: Implement the `rag_response` function in `rag-backend/main.py` to query Vertex AI RAG.
- [ ] **T409**: Implement the `create_RAG_corpus` logic in `rag-backend/corpus_builder.py` to process Docusaurus Markdown files.
- [ ] **T410**: Develop the `RagChatbot` React component (`ros2-book/src/components/RagChatbot/index.js`) for the frontend.
- [ ] **T411**: Implement API calls from the `RagChatbot` component to the `rag-backend` for querying.

---

## Phase 5: Validation

**Purpose**: Ensure the new module and RAG integration are correct.

- [ ] **T412**: Run the Docusaurus build command `npm run build` inside the `ros2-book` directory and ensure it completes without errors.
- [ ] **T413**: Review the generated site to confirm all three chapters for Module 4 are present, correctly ordered under the new module heading, and render properly.
- [ ] **T414**: Test the full RAG chatbot functionality: build the corpus, start the backend, and interact with the frontend component to ensure accurate responses.
