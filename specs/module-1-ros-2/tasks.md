---

description: "Task list for setting up the Docusaurus book project."
---

# Tasks: Book Project Setup (Module 1)

**Input**: Design documents from `specs/module-1-ros-2/`
**Prerequisites**: `plan.md`, `spec.md`

## Phase 1: Project Initialization

**Purpose**: Create the Docusaurus project structure.

- [ ] **T001**: Initialize the Docusaurus project by running `npx create-docusaurus@latest ros2-book classic` in the project root.
- [ ] **T002**: Verify the new site runs locally by navigating into `ros2-book` and running `npm start`.

---

## Phase 2: Initial Configuration

**Purpose**: Configure the Docusaurus project for the book.

- [ ] **T003**: Modify `ros2-book/docusaurus.config.js` to set the `title` to "Humanoid Robotics with AI", `projectName` to "humanoid-robotics-ai-book", and a relevant `tagline`.
- [ ] **T004**: Clean up the default example content by deleting the `ros2-book/blog` directory and the example files in `ros2-book/docs`.
- [ ] **T005**: Update the `sidebars.js` file to an empty state, ready for new content.
- [ ] **T006**: Replace the content of `src/pages/index.js` with a basic landing page for the book.

---

## Phase 3: User Story 1 - ROS 2 Core Concepts (Priority: P1) 🎯 MVP

**Goal**: Create the content for the first chapter, explaining ROS 2 core concepts.

**Independent Test**: The "ROS 2 Core Concepts" chapter is visible in the sidebar and renders correctly in the browser.

### Implementation for User Story 1

- [ ] **T007** [US1]: Create the content file `ros2-book/docs/ros-core-concepts.md` with the material for this chapter.
- [ ] **T008** [US1]: Add an entry for `ros-core-concepts` to `ros2-book/sidebars.js` to make it appear in navigation.

---

## Phase 4: User Story 2 - Python Agents with rclpy (Priority: P1)

**Goal**: Create the content for the chapter on using Python with ROS 2.

**Independent Test**: The "Python Agents" chapter is visible in the sidebar and renders correctly.

### Implementation for User Story 2

- [ ] **T009** [US2]: Create the content file `ros2-book/docs/python-agents.md` with the material for this chapter.
- [ ] **T010** [US2]: Add an entry for `python-agents` to `ros2-book/sidebars.js`.

---

## Phase 5: User Story 3 - Humanoid Modeling with URDF (Priority: P2)

**Goal**: Create the content for the chapter on URDF.

**Independent Test**: The "URDF Modeling" chapter is visible in the sidebar and renders correctly.

### Implementation for User Story 3

- [ ] **T011** [US3]: Create the content file `ros2-book/docs/urdf-modeling.md` with the material for this chapter.
- [ ] **T012** [US3]: Add an entry for `urdf-modeling` to `ros2-book/sidebars.js`.

---

## Phase 6: Validation

**Purpose**: Ensure the initial book setup is complete and working.

- [ ] **T013**: Run the Docusaurus build command `npm run build` inside the `ros2-book` directory and ensure it completes without errors.
- [ ] **T014**: Review the generated site to confirm all three chapters for Module 1 are present, correctly ordered, and render properly.
