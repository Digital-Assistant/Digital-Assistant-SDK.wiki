### **Manual: The Agent-Driven Development Lifecycle (ADLC) - A Framework for Enterprise Teams**

**Foreword: From Assistants to Agents - The Next Paradigm in Software Engineering**

*   The Evolution of AI in Development: Beyond Code Completion
*   Defining the "Coding Agent" vs. the "Coding Assistant"
*   Purpose of This Manual: A Systematic Approach to Adoption and Scaling
*   Intended Audience: Architects, Technical Managers, and Senior Developers

---

**Part 1: Foundational Principles**

**Chapter 1: Introduction to the Agent-Driven Development Lifecycle (ADLC)**
*   1.1. The Traditional SDLC vs. the ADLC
*   1.2. Core Principles of the ADLC: Orchestration, Augmentation, and Automation
*   1.3. The Shifting Role of the Developer: From Producer to Supervisor and Orchestrator
*   1.4. Key Performance Indicators (KPIs) for Success in the ADLC

**Chapter 2: Preparing the Terrain: Creating a "Constitution" for Coding Agents**
*   2.1. The Necessity of Explicit Guidance for Deterministic Outcomes
*   2.2. **`conventions.md`**: Enforcing Code Quality and Standards
    *   2.2.1. Defining Naming Conventions, Formatting, and Style
    *   2.2.2. Specifying Architectural Patterns (e.g., Layered, Hexagonal)
*   2.3. **`contributions.md`**: Guiding Interaction with the Codebase
    *   2.3.1. Rules for Git Branching, Commits, and Pull Requests
    *   2.3.2. Guidelines for Tests, Error Handling, and Logging
*   2.4. **`agents.md`**: The Master Prompt and Operational Guide
    *   2.4.1. Defining the Agent's Persona, Goals, and Constraints
    *   2.4.2. Linking to Other Guideline Files for Comprehensive Context
*   2.5. Versioning and Maintaining Your "Constitution" Files

---

**Part 2: The ADLC in Practice: A Phased Approach**

**Chapter 3: Phase 1 - AI-Augmented Requirement and Architectural Design**
*   3.1. Leveraging Foundational LLMs (e.g., Gemini 2.5 Pro) for Upstream Clarity
*   3.2. Technique: Fine-Tuning and Elaborating Business Requirements
*   3.3. Technique: Translating Refined Requirements into Technical Architecture
    *   3.3.1. Generating System Design Documents
    *   3.3.2. Creating Diagrams using Text-to-Diagram Tooling (e.g., Mermaid.js, PlantUML)
    *   3.3.3. Defining API Contracts and Data Models

**Chapter 4: Phase 2 - Decomposing Work for Coding Agents**
*   4.1. The Art of the "Agent-Ready" Task
*   4.2. Translating Architecture into Epics and User Stories with AI Assistance
*   4.3. The Critical Step: Generating Granular, Atomic Tasks for Agents
    *   4.3.1. Characteristics of an Effective Agent Task: Clear Scope, Inputs, and Acceptance Criteria
    *   4.3.2. Prompting Strategies for Generating Actionable Task Lists
    *   4.3.3. Example: From a User Story ("User can update their profile") to Agent-Ready Tasks

**Chapter 5: Phase 3 - Executing and Supervising Agent-Driven Development**
*   5.1. An Overview of Modern Coding Agents (Gemini-CLI, Sourcegraph AMP, etc.)
*   5.2. The Developer's Workflow as an Agent Supervisor
    *   5.2.1. Initiating the Agent with a Task and Context
    *   5.2.2. The Iterative Loop: Review, Feedback, and Correction
    *   5.2.3. Techniques for Debugging and Guiding Agents
*   5.3. Human-in-the-Loop: Best Practices for Reviewing AI-Generated Code
*   5.4. Integrating Agent Output: From Agent Workspace to Mainline Branch

---

**Part 3: Evaluation, Governance, and Scaling**

**Chapter 6: A Framework for Evaluating and Selecting Coding Agents**
*   6.1. Defining Your Evaluation Criteria
    *   6.1.1. Code Quality, Correctness, and Idiomatic Style
    *   6.1.2. Autonomy and Problem-Solving Capability
    *   6.1.3. Speed, Cost, and Integration with Existing Toolchains
*   6.2. Designing a Pilot Project or "Bake-Off"
*   6.3. Quantitative and Qualitative Measurement Techniques
*   6.4. Creating an Agent Evaluation Scorecard (Template Included)

**Chapter 7: Enterprise Governance, Security, and Best Practices**
*   7.1. Managing Intellectual Property and Code Ownership
*   7.2. Security Implications: Auditing for Vulnerabilities in AI-Generated Code
*   7.3. Data Privacy and Context Management: Preventing Sensitive Information Leakage
*   7.4. Change Management: Training Teams and Adapting Engineering Culture

**Chapter 8: Conclusion - The Future of Software Development**
*   8.1. Summary of the Agent-Driven Development Lifecycle
*   8.2. Scaling the ADLC Across an Organization
*   8.3. Future Outlook: Towards Fully Autonomous Development Teams

---

**Appendices**
*   **Appendix A:** Template for `agents.md`, `conventions.md`, and `contributions.md`
*   **Appendix B:** A Library of Master Prompts for Requirements, Architecture, and Task Generation
*   **Appendix C:** Case Study: Real-World Implementation (Adapted from your provided link)
*   **Appendix D:** Glossary of Terms