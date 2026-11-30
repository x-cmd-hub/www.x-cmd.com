---
url: /mod/speckit/cookbook-1.md
---

# x speckit: Let Specifications Drive AI, Efficiently Build High-Quality Software

Spec kit is an open-source toolkit designed to help developers build high-quality software faster through the "Spec-Driven Development" (SDD) methodology. In traditional development models, code is the core, while specifications are often shelved after coding begins. Spec kit changes this situation by elevating "specifications" to executable core artifacts that can directly generate working implementations. This allows developers to focus more on product scenarios and predictable outcomes rather than writing every line of code from scratch.

x speckit is an intelligent enhancement layer for Spec kit. It automatically detects whether you have Spec kit installed, and if not, automatically downloads and installs it based on your system environment.

## Initialize Project

To create a new project, run the `init` command:

```bash
x speckit init <project_name>
```

Replace `<project_name>` with your project name, and Spec kit will guide you to select AI Agents. Alternatively, you can omit the project name to initialize the project directly in the current directory:

```bash
x speckit init
```

After project initialization, directories such as `.specify/`, `templates/`, `specs/`, `scripts/`, and related templates will be generated. These templates will automatically inject a set of `/speckit.*` slash commands for AI tools to use.

## Interact with AI Agent

After starting the AI Agent in the project directory, you can guide AI tools for specification-driven development through `/speckit.*` commands.

### Set Project Rules

This is the starting point of the entire process, used to set unshakable, global principles and constraints for the project.

- **Command**: `/speckit.constitution`
- **Purpose**: Define the "laws" within the project scope—non-negotiable principles that the LLM must follow under any circumstances. For example, technology stack limitations, dependency management, file formats, etc.
- **Example Prompt**:

    ```bash
    /speckit.constitution This is a personal blog website that should remain lightweight and fast.
    All article content must be written in Markdown format.
    Website configuration or metadata (such as tags, categories) should be stored in JSON format.
    Large front-end frameworks (such as React, Vue) should not be introduced; prioritize native HTML, CSS, and JavaScript.
    ```

- **Output**: Generates a `constitution.md` file in the `.specify/memory/` directory containing the set core principles.

### Provide Project Requirements

Based on the constitution, we begin to describe the project's functional requirements in detail.

- **Command**: `/speckit.specify`
- **Purpose**: Based on the natural language description provided by the user, generate a structured specification document containing user stories, functional requirements, success criteria, etc. This document focuses entirely on functionality without involving technical implementation.
- **Example Prompt**:

    ```bash
    /speckit.specify I want to create a personal blog website.
    The homepage should display the latest 10 articles in list form, with each article showing title, summary, and publication date.
    Articles need to support tag functionality for easy categorization and filtering.
    The design style should be clean and modern, using a light theme, prioritizing reading experience.
    Clicking on article titles should navigate to the full text page, with related article recommendations under the same tags displayed at the bottom of the page.
    ```

- **Output**: Generates `spec.md` file as the core basis for all subsequent steps; also creates `checklists/requirements.md` file.

### Define Technical Details

When functional requirements are clear, technical implementation details can be planned.

- **Command**: `/speckit.plan`
- **Purpose**: Based on `spec.md` and the technical direction provided by the user, generate a detailed technical plan. This includes technology selection, file structure, data models, API contracts, etc.
- **Example Prompt**:

    ```bash
    /speckit.plan We will use a simple Node.js script to build this static website.
    Articles will be stored as Markdown files in the `content/posts/` directory.
    Write ten articles around the direction of yazi project source code analysis for testing.
    The build script needs to be able to read Markdown files and convert them to HTML.
    The final generated static files (HTML, CSS, JS) will be output to the `dist/` directory for direct deployment.
    ```

- **Output**: Generates `plan.md`, `research.md`, `data-model.md`, and `contracts/README.md`, specifically elaborating on the technical implementation plan.

### Generate Tasks

Break down the grand blueprint into specific tasks that the LLM can execute step by step.

- **Command**: `/speckit.tasks`
- **Purpose**: Synthesize all information from `constitution`, `spec.md`, and `plan.md` to generate an ordered, executable task list. This is the direct instruction set for the LLM to implement the project.
- **Output**: Generates `tasks.md` file, where tasks are grouped and sorted by user story to ensure logical implementation.

### Implementation

All preparations are complete; now begins the final coding implementation.

- **Command**: `/speckit.implement`
- **Purpose**: Instruct the LLM to strictly follow the task list in `tasks.md`, generating and modifying code step by step to complete the entire project.
- **Output**: Source code files of the project.
