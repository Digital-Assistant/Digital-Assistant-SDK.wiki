# Utility-First Framework Support — Recording & Playback Project Plan

## **Objective**
Enhance the recording and playback SDK to handle utility-first CSS frameworks (Tailwind, WindiCSS, UnoCSS), ensuring robust identification, recording, and playback of user interactions across responsive, class-heavy DOMs.

---

## **Phase 1: Utility-First Framework Detection**

**Goal:** Detect when the target web page uses a utility-first CSS framework.

| Task ID | Task Title | Description | Subtasks | Est. Time |
|----------|-------------|-------------|-----------|------------|
| 1.1 | Implement detection logic | Detect Tailwind, WindiCSS, or UnoCSS by inspecting `<link>`/`<style>` tags and identifying unique utility class patterns. | • Inspect HTML head for framework indicators<br>• Detect compiled CSS references<br>• Regex match class prefixes | 1 day |
| 1.2 | DOM Pattern Analysis | Analyze DOM structures to confirm framework presence. | • Extract and sample class lists<br>• Detect short utility-style class tokens (`px-4`, `text-sm`) | 0.5 days |
| 1.3 | Expose Public API | Provide `getDetectedFramework()` API returning detected framework type with caching. | • Integrate detection into SDK init<br>• Implement caching | 0.5 days |
| 1.4 | Framework Detection Caching | Cache framework detection results per session for reuse. | • Implement lightweight cache<br>• Optional invalidation | 0.5 days |

---

## **Phase 2: Utility-Aware Recording**

**Goal:** Capture and serialize user interactions accurately on utility-first pages.

| Task ID | Task Title | Description | Subtasks | Est. Time |
|----------|-------------|-------------|-----------|------------|
| 2.1 | DOM Serialization Enhancements | Extend recording logic to include normalized utility classes. | • Parse DOM & extract class list<br>• Remove prefixes (sm:, md:, hover:) | 1 day |
| 2.2 | Normalization Rules | Define normalization rules for class stability. | • Maintain lookup for class pattern mapping<br>• Configurable normalization | 0.5 days |
| 2.3 | Stable Identifier Preference | Use stable identifiers (`data-*`, `aria-*`) when available. | • Prioritize non-visual identifiers<br>• Fallback to structure-based selectors | 0.5 days |
| 2.4 | Framework Mode Toggle | Enable SDK config option for `utilityAwareMode`. | • Add flag in config schema | 0.5 days |

---

## **Phase 3: Utility-Aware Playback**

**Goal:** Re-identify and interact with recorded elements using normalized selectors and fuzzy matching.

| Task ID | Task Title | Description | Subtasks | Est. Time |
|----------|-------------|-------------|-----------|------------|
| 3.1 | Element Matching Logic | Implement logic to find elements using normalized utility classes. | • Use subset-based matching<br>• Apply 70% overlap threshold | 1 day |
| 3.2 | Fuzzy Matching Engine | Add fallback logic for partial matches or reordered classes. | • Use Levenshtein similarity or token overlap | 0.5 days |
| 3.3 | Framework-Specific Adapters | Handle unique framework quirks via adapters. | • Build adapters for Tailwind/WindiCSS/UnoCSS | 1 day |
| 3.4 | Error Logging and Recovery | Add logs for unmatched/ambiguous elements. | • Provide structured debug logging | 0.5 days |
| 3.5 | Playback Validation | Verify playback sequence consistency. | • Add retry for failed match events | 0.5 days |

---

## **Phase 4: Validation & Debugging**

**Goal:** Provide visibility, debugging tools, and validation support for SDK consumers.

| Task ID | Task Title | Description | Subtasks | Est. Time |
|----------|-------------|-------------|-----------|------------|
| 4.1 | Visual Overlay | Build overlay UI to highlight matched/unmatched elements. | • Implement semi-transparent overlay component | 1 day |
| 4.2 | Diagnostic Logging | Add detailed logs for detection confidence and match accuracy. | • Enable `debugUtilityMode` flag | 0.5 days |
| 4.3 | Internal Test Harness | Create demo test pages using Tailwind for QA. | • Build sample Tailwind pages<br>• Run playback tests | 1 day |
| 4.4 | Performance Optimization | Profile and optimize DOM traversal. | • Analyze large page performance | 0.5 days |

---

## **Total Estimated Duration**
**8–9 working days** (assuming existing SDK structure and test harness).

---

## **Deliverables**
- Framework detection utility module  
- Utility-aware recording enhancements  
- Playback re-identification engine  
- Developer debugging overlay and logging tools  
