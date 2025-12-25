<!--
Sync Impact Report:
- Version change: 0.0.0 → 1.0.0
- List of modified principles: None (Initial Creation)
- Added sections: Core Principles, Design Specifications, Technical Architecture, Governance
- Removed sections: None
- Templates requiring updates: None (Initial Creation)
- Follow-up TODOs: None
-->
# Arjun Sharma's Professional Portfolio Website Constitution

## Core Principles

### I. Atomic Design Methodology
This project MUST follow Brad Frost's Atomic Design methodology. The UI is broken down into a hierarchy of five distinct stages:
1.  **Atoms:** The smallest functional units (e.g., Button, Input, Label).
2.  **Molecules:** Simple groups of atoms forming a functional unit (e.g., Search Form, Social Links).
3.  **Organisms:** Complex UI components composed of molecules and/or atoms (e.g., Navbar, Project Card).
4.  **Templates:** Page-level layouts that structure organisms.
5.  **Pages:** Templates populated with real content and data.

### II. Component-Based Architecture
The entire UI MUST be built as a collection of reusable, self-contained components.
-   **Reusability:** Components like `Button` or `Card` should be designed for use in multiple contexts.
-   **Consistency:** A unified design language is maintained by reusing components.
-   **Scalability:** New features are added by creating new components or composing existing ones.
-   **Maintainability:** Changes to a component are reflected everywhere it is used.

### III. Testability and Documentation (NON-NEGOTIABLE)
-   **TDD-like approach:** While not strictly TDD, components should be developed and tested in isolation.
-   **Storybook:** Every Atom and Molecule MUST have a corresponding Storybook story for documentation, visual testing, and development.
-   **Unit Testing:** Critical components, especially those with complex logic (hooks, utils), SHOULD be unit-tested.

### IV. Modern and Performant Tech Stack
The project MUST adhere to the prescribed technology stack to ensure performance, type safety, and a modern development experience.
-   **Framework:** React 19
-   **Language:** TypeScript 5.7+
-   **Styling:** TailwindCSS 4.1+ with DaisyUI 5+
-   **Build Tool:** Vite 8+
-   **Animation:** GSAP 3.12+

### V. Responsive and Accessible Design
The website MUST be fully responsive and accessible to all users.
-   **Mobile-First:** Design and development must prioritize the mobile experience.
-   **Breakpoints:** Adhere to the defined responsive breakpoints (Mobile, Tablet, Desktop, Wide).
-   **Accessibility:** Target WCAG 2.1 AA compliance, ensuring semantic HTML, keyboard navigation, and ARIA attributes where necessary.

## Design Specifications

The visual identity of the portfolio is professional, modern, and consistent.
-   **Primary Color Scheme:** Professional Blue (`#3B82F6`) with gradient accents.
-   **Typography:** Headings with 'Inter', body with 'Inter', and code with 'Fira Code'.
-   **Component Library:** DaisyUI 5.0 provides the base for styled components.
-   **Animation:** GSAP is used for all complex animations, including smooth scrolling, hover effects, and reveals.

## Technical Architecture

The architecture is defined by the Atomic Design structure and the chosen tech stack.
-   **Folder Structure:** The `src` directory MUST be organized according to Atomic Design principles (`components/atoms`, `components/molecules`, etc.), with separate folders for `data`, `hooks`, `styles`, and `utils`.
-   **State Management:** For this project, component state and props are sufficient. Global state management is not required.
-   **Data:** All project, skill, and experience data MUST be managed in dedicated files within the `src/data` directory.

## Governance
This constitution is the single source of truth for project standards. All development and review processes must adhere to it.
-   **Development Workflow:** Development proceeds from Atoms to Molecules, then to Organisms, Templates, and finally Pages.
-   **Code Reviews:** All pull requests MUST be reviewed for compliance with the principles outlined in this constitution. The PRD serves as the guide for features.
-   **Versioning:** The project version will follow MAJOR.MINOR.PATCH semantics. This constitution is also versioned. Amendments require updating the version and the `Last Amended` date.

**Version**: 1.0.0 | **Ratified**: 2025-12-25 | **Last Amended**: 2025-12-25