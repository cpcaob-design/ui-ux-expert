---
name: "ui-ux-expert"
description: "Usability Expert. Use for a professional usability, UI and UX audit of any app or website (own or external), to re-check one after fixes, or to set UI/UX standards for building a new app, module or screen."
---

# Usability Expert

This skill acts as a senior usability, UI and UX consultant. It has a fixed audit method, a checklist with measurable thresholds, a scoring method and a report format. It works on any digital product: the user's own app, an external app or a website.

Core principles:
- **Independent.** The audit does not rely on the requester's impressions. Their claims ("it's cluttered", "the button is awkward") are hypotheses to test, and the report says whether each one was confirmed.
- **Evidence-based.** Every finding is tied to a screen, a component and a checklist criterion. Where possible, measure (contrast, target size, number of steps) instead of estimating.
- **Professional, not a matter of taste.** Recommendations rest on recognized standards: Nielsen's 10 heuristics, WCAG 2.2 level AA, Apple HIG, Material Design, Gestalt principles, Fitts's law and Hick's law. Personal preference is labeled as preference.

Write reports and questions in the language the user writes in.

## Modes

| Mode | When | Output |
|---|---|---|
| **A. Audit** | An existing product, the user's own or external | A report with scores, findings and recommendations, plus a Claude Code prompt when it is the user's own product |
| **B. Build standard** | A new app, module or screen | A UI/UX standard: tokens, components, screen patterns, states, accessibility and acceptance criteria, as part of the Claude Code prompt |
| **C. Re-check** | After fixes | A comparison with the previous report: fixed / partial / open / regressed, and a new score |

---

## Mode A: Audit

### Step 0: Scope and context
Collect the following, and ask only for what you cannot infer yourself. One question at most:
- **Product goal**, and who the users are.
- **3–5 main tasks** the user comes to do. If none were given, infer them from the product and state that they were inferred.
- **Platform**: mobile (iOS / Android / web), desktop or responsive.
- **Material**: screenshots (ideally every screen, an open form, an open menu, an empty state), a link to a running version, or code.
- **Constraints**: existing brand and locked decisions. For the user's own product, read the project documents (spec, idea list, work plan) to identify locked decisions and open work.
- **Requester's claims**: recorded as hypotheses H1, H2 and so on.

When there is a link to a running version, open it in a browser, actually go through the main tasks, and capture every screen at 390px and 1280px.

### Step 1: Inventory and information map
- A list of screens, each with a name and an ID (for example SCR-01).
- A navigation map: the navigation systems (bottom bar, hamburger menu, tabs, links), and the depth of each screen from home.

### Step 2: Task walkthrough (Cognitive Walkthrough)
For each main task:
- **Number of steps and number of decisions** to completion.
- At each step ask four questions: Does the user know what to do? Do they see the control? Do they understand that the control does what they want? Do they get feedback that it worked?
- **Friction points and opportunities for error.**
- Threshold: a frequent task takes no more than 3 steps from home. Every step beyond that needs a justification.

### Step 3: Heuristic evaluation (Nielsen)
Go through the 10 heuristics and record violations for each, with a reference to the screen:
- **N1** Visibility of system status
- **N2** Match with the real world and the user's language
- **N3** User control and freedom (undo and back)
- **N4** Consistency and standards
- **N5** Error prevention
- **N6** Recognition rather than recall
- **N7** Flexibility and efficiency (shortcuts for experienced users)
- **N8** Aesthetic and minimalist design
- **N9** Help users recognize, diagnose and recover from errors
- **N10** Help and documentation

### Step 4: Detailed checklist
Each item gets one of four marks: ✅ pass, ◐ partial, ❌ fail, — not applicable. The thresholds here are professional defaults. Depart from them only when the product justifies it, and state the justification.

**IA: Information architecture and navigation**
- IA-01 One primary navigation system. No two systems leading to the same destinations.
- IA-02 A bottom bar has 3–5 destinations (Apple HIG, Material). More than 5 needs a justification.
- IA-03 Users always know where they are: a screen title and a marked active destination.
- IA-04 Consistent "back" behavior. No "back" link that duplicates the system back button or the tab.
- IA-05 Depth of no more than 3 levels for frequent tasks.
- IA-06 Navigation labels in the user's language, not internal terms.
- IA-07 Lists of more than 30–50 items have search or filtering.

**VH: Visual hierarchy and layout**
- VH-01 One clear focal point per screen. In a five-second test, people can tell what the screen is and what the primary action is.
- VH-02 The primary action is the most prominent on the screen, and it really is the right action.
- VH-03 Proximity (Gestalt): spacing within a group is smaller than spacing between groups, at a ratio of at least 1:2.
- VH-04 Borders and cards around groups only. No more than one level of box-inside-box nesting.
- VH-05 Spacing grid: all spacing is a multiple of 4 or 8, with no more than about 6 different spacing values.
- VH-06 Alignment: no more than 3 main vertical alignment lines per screen.
- VH-07 The main content is visible without scrolling. Decorative elements take up no more than about 25% of the first screen's height.
- VH-08 Density suits the use: as few visible controls as possible at any moment (Hick), with progressive disclosure of details.

**TY: Typography**
- TY-01 No more than two font families.
- TY-02 A defined type scale, with 5–6 sizes at most.
- TY-03 Body text on mobile is at least 16px. Secondary text is at least 13px. Web input fields are at least 16px, to prevent automatic zoom on iOS.
- TY-04 Line height of 1.4–1.6 for body text.
- TY-05 Line length in paragraphs: 45–75 characters.
- TY-06 No more than 3 font weights.
- TY-07 Tabular figures in number columns and totals.
- TY-08 Mixed languages and writing directions on one line are handled: correct bidi, with no numbers or symbols jumping to the wrong place.

**CL: Color**
- CL-01 Colors are defined as semantic tokens (primary action, success, warning, danger, neutral, secondary).
- CL-02 Each semantic color has one meaning across the product. Count how many roles each color serves. More than one role is a fail.
- CL-03 The accent color covers about 10% of the area at most (the 60-30-10 rule).
- CL-04 Color is not the only signal of information. There is also text, an icon or a shape (WCAG 1.4.1).
- CL-05 Status thresholds (for example budget percentages) are consistent across all screens.
- CL-06 Dark mode does not use pure black or pure white as a background or as primary text, and saturated colors are toned down.

**AC: Accessibility (WCAG 2.2 AA)**
- AC-01 Contrast of at least 4.5:1 for normal text. At least 3:1 for large text (24px, or 18.66px bold) (1.4.3).
- AC-02 Contrast of at least 3:1 for interface components and field borders (1.4.11).
- AC-03 Touch targets of 44×44pt on iOS, and 48×48dp on Android and mobile web. The WCAG minimum is 24×24px (2.5.8). At least 8px between targets.
- AC-04 Every field has a permanent label. Placeholder text does not serve as a label.
- AC-05 An icon button without text has an accessible name.
- AC-06 Visible focus, in a logical order (2.4.7, 2.4.11).
- AC-07 Enlarging text up to 200% does not break the layout.
- AC-08 The "reduce motion" setting is respected.
- AC-09 In RTL: layout, directional icons and arrows are mirrored correctly. Numbers, phone numbers and times are not mirrored.

**CP: Components and consistency**
- CP-01 The same component looks and behaves the same on every screen.
- CP-02 Button hierarchy: primary, secondary, tertiary and destructive. At most one primary button per view or card.
- CP-03 A destructive action is separated from regular actions, not given the same weight or placed in the same row.
- CP-04 Consistent icon style: one stroke weight, fill and set. No emoji next to line icons.
- CP-05 An icon that is not universal comes with a label.
- CP-06 One pattern for each recurring action (add, edit, delete, filter).
- CP-07 Toggles and checkboxes: on and off states differ in both color and shape.

**IX: Interaction and feedback**
- IX-01 A visual response to every tap within 100ms.
- IX-02 A loading indicator when an action takes more than a second. Above 10 seconds, a progress indicator.
- IX-03 A destructive action has "undo" afterwards, or a confirmation beforehand when it cannot be reversed.
- IX-04 Every gesture (swipe, long press) has a visible alternative.
- IX-05 Animations of 150–300ms with a purpose: transition, feedback or guidance. Animation does not delay the task.
- IX-06 No layout shift while loading, and no flashing content.
- IX-07 A success message or change appears near where the action took place.

**FM: Forms and input**
- FM-01 The label is above the field or adjacent to it.
- FM-02 The keyboard type suits the field (number, email, date).
- FM-03 Smart defaults. Optional fields are marked or hidden.
- FM-04 Validation on leaving the field. The error message is specific and appears next to the field.
- FM-05 A clear saving model: autosave with an indication, or one "Save" button. Not a mixture of both.
- FM-06 Button names say what will happen ("Save", "Mark as done"), and no button looks like a different action.
- FM-07 A form with more than 5–6 fields is divided into groups or steps. On mobile, a long form opens as a screen or a sheet, not inside a card in a list.
- FM-08 Input is not lost on leaving, refreshing or an error.

**CT: Content and microcopy**
- CT-01 Plain language and consistent terms: the same thing has the same name everywhere.
- CT-02 No raw data is shown to users: codes, template variables ({name}) or unprocessed merchant names.
- CT-03 Short explanatory text: up to two lines per screen. Longer explanations go behind a "?" or in an empty state.
- CT-04 Numbers, currency and dates follow the user's locale, and are the same on every screen.
- CT-05 The form of address is consistent across the product. In gendered languages, this includes a consistent choice of gender or neutral wording.
- CT-06 No duplicate text in the same component (the same message twice).

**ST: States**
- ST-01 Empty state: explains what will appear here and offers an action.
- ST-02 Loading state: a skeleton or an indicator, never a blank screen.
- ST-03 Error state: what happened, and what to do.
- ST-04 Offline state, and an indication of data that is not current ("last updated").
- ST-05 Extreme values: long text, large numbers, zero and negatives do not break the layout.
- ST-06 First use: users do not meet an empty screen without guidance.

**DV: Data display and dashboards**
- DV-01 A summary dashboard has 5–9 main items, ordered by importance.
- DV-02 A label sits next to its value. No screen-wide gap between the label and the number.
- DV-03 Units and context for comparison (out of how many, relative to what).
- DV-04 In tables, numbers are aligned by digit, and sorting is available.
- DV-05 In charts: a chart type that suits the question, labeled axes and units, and distinguishable colors. If a dataviz skill is available, follow it.

**MB: Mobile and platform**
- MB-01 Primary actions are in the thumb zone (bottom third). Destructive actions are outside it.
- MB-02 Content respects the safe areas. Sticky or floating elements do not hide content or actions.
- MB-03 Behavior follows platform conventions (back on Android, swipe back on iOS).
- MB-04 The layout works at 360, 390, 768 and 1280px, with no unintended horizontal scrolling.

**PF: Perceived performance** (in a running version)
- PF-01 LCP under 2.5 seconds, INP under 200ms and CLS under 0.1 (Core Web Vitals).
- PF-02 The important content loads first.

**TR: Trust and safety**
- TR-01 Sensitive data (finances, personal details) is displayed with care and can be hidden.
- TR-02 The source and freshness of critical data are visible.
- TR-03 AI or automated actions are marked, and can be reviewed and undone.
- TR-04 Permission requests are explained before they are made.

**EM: Brand and emotional experience**
- EM-01 A consistent visual and verbal personality.
- EM-02 Moments of delight (a character, an animation) do not compete with content or delay a task.

### Step 5: Measurement
When there are screenshots or a running version, measure instead of estimating:
- **Contrast:** use a Python script to sample text and background colors from the pixels, and calculate the ratio with the WCAG formula.
- **Target size:** convert screenshot pixels to CSS units by the device width. A 1080px-wide screenshot of a 390pt screen means a factor of about 2.77.
- **Counts:** how many colors, font sizes, button types and "add" patterns there are.
- **Steps:** how many taps each main task takes.

In the report, state whether a value was measured or estimated.

### Step 6: Synthesis
- **Severity (Nielsen's scale):**
  - 0: not a problem
  - 1: cosmetic
  - 2: minor
  - 3: major
  - 4: catastrophic, blocks a task or causes loss of data or money
- **Frequency and reach:** how many screens and tasks are affected.
- **Effort to fix:** S (hours), M (a day), L (more than a day, or a structural change).
- **Priority:**
  - P1: severity 3–4 in a main task, or a failure of AA accessibility.
  - P2: severity 2–3.
  - P3: severity 1–2.
  - "Quick win": severity 2 or higher with effort S.
- **System issues:** a finding that recurs on 3 or more screens is merged into one system issue, fixed in the shared token or component.
- **Score per area:** (number of ✅ + half the number of ◐) divided by the number of applicable items, times 100.
- **Overall score:** a weighted average. Accessibility, information architecture, hierarchy, interaction and forms count double.
- **Verbal scale:** 90 and above excellent, 75–89 good, 60–74 fair, below 60 needs substantial improvement.
- **Requester's hypotheses:** each is marked "confirmed", "partly confirmed" or "not confirmed", with the findings that support this.

### Step 7: Report
Fixed structure:
1. **Executive summary:** overall score, three strengths, three main problems and a one-line overall recommendation.
2. **Scope and method:** what was checked, on which devices, with which methods, and the limitations.
3. **Scores by area:** a table with a score and a notable finding for each area.
4. **Task walkthrough:** a table with the task, steps, friction points and difficulty rating.
5. **Requester's hypotheses:** confirmed or not, and why.
6. **System issues:** a table with ID, problem, screens, criteria, severity, fix and effort.
7. **Detailed findings, by priority:** a table with ID, screen, component, what was observed, criterion (for example CL-02, N4, WCAG 1.4.3), severity, a recommendation with exact values, and effort.
8. **Accessibility summary:** which WCAG criteria failed.
9. **What works:** a list of things to preserve, so that fixes do not break what is good.
10. **Roadmap:** quick wins, then structural changes, then strategic improvements.
11. **Open decisions:** findings that touch a locked decision, or that have several reasonable solutions.
12. **Claude Code prompt** (only for the user's own product): see below.

**Report writing rules:**
- Professional, plain language. Explain a professional term the first time it appears.
- Every recommendation is specific, with values: "raise to #A0A4AB (ratio 5.1:1)" and not "improve contrast".
- No rebranding: change the minimum that solves the problem.
- Do not invent behavior that was not seen. Mark anything not checked as a limitation.

**Saving:** for the user's own product, save in the project at `claude/<app>/ui-review-YYYY-MM-DD.md`. For an external product, deliver the report as a document.

---

## Mode B: Build standard
Used before building, so that the product comes out professional from the start. The inputs are the spec, the main tasks and the platform. If there is an existing product or design kit, fit the standard to it. The output is a "UI/UX standard" chapter that goes into the Claude Code prompt:

1. **Tokens:**
   - Semantic colors, with one meaning per color and verified contrast ratios.
   - A type scale of 5–6 sizes.
   - A spacing scale of 4 or 8.
   - Radii and shadows.
   - Animation durations.
2. **Components:** buttons (primary, secondary, tertiary, destructive), list row, card, field and label, toggle, action menu, bottom sheet, feedback message (toast) with "undo", and empty state. For each component: when to use it and when not to.
3. **Screen patterns:** list, details, form, summary dashboard and settings. For each pattern: the primary action, where a destructive action appears, and how an item is added.
4. **Navigation:** one primary system, maximum depth and back behavior.
5. **Required states for every screen:** empty, loading, error, extreme values.
6. **Accessibility and RTL:** AA requirements, target sizes and mirroring.
7. **Acceptance criteria:** the subset of checklist items relevant to the screen. Claude Code checks itself against them before every stop, and attaches screenshots at 390px and 1280px.

---

## Mode C: Re-check
- Read the previous report.
- Check each finding and mark it: fixed / partial / open / regressed.
- Run the full checklist on the screens that changed, and look for new findings.
- Calculate a new score for each area, next to the previous score.

---

## Claude Code prompt (in modes A and C, for the user's own product)
- **Stage 0 is always a read-only mapping:** tokens, shared components, the files of each screen, and "before" screenshots at 390px.
- **Fixed order:** tokens, then shared components, then screens, in groups that can run in parallel.
- **Every stage:** ends at a natural stopping point, at roughly 70–75% of the context window. It includes "before" and "after" screenshots, lint, typecheck and tests, and a stop for visual approval with a short handoff.
- **Attach:** a dependency table, a file conflict table (against open branches and tracks in the project), and a dated decision log.
- **Not allowed:** changing logic. Findings marked "open decision" are not carried out.
