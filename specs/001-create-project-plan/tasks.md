# Tasks: Create Arjun Sharma's Professional Portfolio Website

**Input**: Design documents from `specs/001-create-project-plan/`

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [x] T001 Initialize Vite + React + TypeScript project: `npm create vite@latest portfolio-2025 -- --template react-ts`
- [ ] T002 [P] Install dependencies: `npm install react@19 react-dom@19 gsap @gsap/react react-icons lucide-react react-hook-form @hookform/resolvers yup @emailjs/browser`
- [ ] T003 [P] Install dev dependencies: `npm install -D tailwindcss@4.1 postcss autoprefixer daisyui@5 @types/react @types/react-dom eslint @typescript-eslint/parser @typescript-eslint/eslint-plugin prettier eslint-plugin-prettier storybook @storybook/react @storybook/react-vite @storybook/addon-essentials`
- [ ] T004 [P] Configure TailwindCSS in `tailwind.config.js`
- [ ] T005 [P] Setup Storybook: `npx storybook@latest init`
- [ ] T006 Create Atomic Design folder structure in `src/`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

- [ ] T007 Implement PWA support using `vite-plugin-pwa` as per `research.md`
- [ ] T008 [P] Create basic data structures in `src/data/` from `data-model.md`
- [ ] T009 [P] Set up basic theme and global styles in `src/styles/globals.css`

---

## Phase 3: User Story 1 - Build the Portfolio Website (Priority: P1) 🎯 MVP

**Goal**: Build the core portfolio website with all the sections as per the PRD.

**Independent Test**: The deployed website should be viewable in a browser and all sections should be present.

### Implementation for User Story 1

#### Atoms
- [ ] T010 [P] [US1] Create `Button` component in `src/components/atoms/Button/`
- [ ] T011 [P] [US1] Create `Icon` component in `src/components/atoms/Icon/`
- [ ] T012 [P] [US1] Create `Typography` component in `src/components/atoms/Typography/`
- [ ] T013 [P] [US1] Create `Input` component in `src/components/atoms/Input/`
- [ ] T014 [P] [US1] Create `Badge` component in `src/components/atoms/Badge/`
- [ ] T015 [P] [US1] Create `Card` component in `src/components/atoms/Card/`

#### Molecules
- [ ] T016 [P] [US1] Create `SkillCard` component in `src/components/molecules/SkillCard/`
- [ ] T017 [P] [US1] Create `SocialLinks` component in `src/components/molecules/SocialLinks/`
- [ ] T018 [P] [US1] Create `ProjectTag` component in `src/components/molecules/ProjectTag/`
- [ ] T019 [P] [US1] Create `FormField` component in `src/components/molecules/FormField/`
- [ ] T020 [P] [US1] Create `NavItem` component in `src/components/molecules/NavItem/`
- [ ] T021 [P] [US1] Create `ThemeToggle` component in `src/components/molecules/ThemeToggle/`

#### Organisms
- [ ] T022 [US1] Implement `Navbar` component in `src/components/organisms/Navbar/`
- [ ] T023 [US1] Implement `Hero` section in `src/components/organisms/Hero/`
- [ ] T024 [US1] Implement `About` section in `src/components/organisms/About/`
- [ ] T025 [US1] Implement `SkillsGrid` in `src/components/organisms/SkillsGrid/`
- [ ] T026 [US1] Implement `ProjectCard` in `src/components/organisms/ProjectCard/`
- [ ] T027 [US1] Implement `Timeline` in `src/components/organisms/Timeline/`
- [ ] T028 [US1] Implement `ContactForm` in `src/components/organisms/ContactForm/`
- [ ] T029 [US1] Implement `Footer` in `src/components/organisms/Footer/`

#### Templates & Pages
- [ ] T030 [US1] Create `HomeTemplate` in `src/components/templates/HomeTemplate/`
- [ ] T031 [US1] Create `HomePage` in `src/pages/HomePage/` and assemble all organisms.

---

## Phase 4: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [ ] T032 [P] Write Storybook stories for all Atoms and Molecules.
- [ ] T033 Code cleanup and refactoring.
- [ ] T034 Performance optimization across all sections.
- [ ] T035 [P] Add unit tests for critical hooks or utility functions.
- [ ] T036 Run quickstart.md validation.

---

## Dependencies & Execution Order

- **Setup (Phase 1)** must be completed before any other phase.
- **Foundational (Phase 2)** depends on Setup and blocks User Story 1.
- **User Story 1 (Phase 3)** depends on Foundational.
  - Within User Story 1: Atoms → Molecules → Organisms → Templates → Pages.
- **Polish (Phase 4)** depends on all previous phases.

## Parallel Opportunities

- Within Phase 1, dependency installation and configuration can be done in parallel.
- Within User Story 1, the creation of individual Atom and Molecule components can be done in parallel.
- Within the Polish phase, writing Storybook stories and unit tests can be done in parallel with other polish tasks.

## Implementation Strategy

1.  Complete Phase 1: Setup.
2.  Complete Phase 2: Foundational.
3.  Complete Phase 3: User Story 1, building components from the smallest (Atoms) to the largest (Pages).
4.  Complete Phase 4: Polish.
5.  Deploy the website.
