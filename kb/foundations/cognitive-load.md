# Cognitive Load in Interface Design

Every interface imposes a mental cost on the user. Cognitive load is the total amount of mental effort required to use it. The goal is not to remove all complexity -- it is to ensure users spend their mental effort on their task, not on figuring out the interface.

---

## The Three Types of Cognitive Load

| Type | Source | Your Job |
|------|--------|----------|
| **Intrinsic** | The task itself (filing taxes is inherently complex) | Cannot eliminate, can structure |
| **Extraneous** | Poor design (confusing labels, inconsistent patterns) | Eliminate entirely |
| **Germane** | Learning that sticks (building mental models) | Support and encourage |

Good design eliminates extraneous load, manages intrinsic load through structure, and supports germane load through consistency and progressive learning.

---

## 1. Hick's Law -- Fewer Choices, Faster Decisions

**The time to make a decision increases logarithmically with the number of options.**

This does not mean "remove all options." It means: at any single decision point, present only the choices that matter right now.

### Application

```html
<!-- GOOD: One clear primary action, one secondary escape -->
<div class="dialog-actions">
  <button class="btn-secondary">Cancel</button>
  <button class="btn-primary">Delete account</button>
</div>

<!-- BAD: Too many choices at a single decision point -->
<div class="dialog-actions">
  <button>Cancel</button>
  <button>Save as draft</button>
  <button>Delete account</button>
  <button>Deactivate instead</button>
  <button>Export data first</button>
  <button>Contact support</button>
</div>
```

### When to Reduce, When to Keep Options

| Scenario | Approach |
|----------|----------|
| User must act quickly (alerts, confirmations) | 2 options maximum |
| User is browsing (navigation, catalogs) | Categorize into 5-7 groups |
| User is an expert (developer tools, admin panels) | Keep options but organize into sections |
| User is new (onboarding, setup) | Progressive reveal, one step at a time |

### Navigation Item Count

Main navigation should have 5-7 top-level items. If you have more, group them:

```css
/* GOOD: 5 top-level nav items */
.main-nav {
  display: flex;
  gap: 4px;
}

.main-nav a {
  padding: 8px 16px;
  font-size: 0.9375rem;
  font-weight: 500;
  color: oklch(0.4 0 0);
  text-decoration: none;
  border-radius: 6px;
}

.main-nav a.active {
  background: oklch(0.94 0.03 250);
  color: oklch(0.35 0.12 250);
  font-weight: 600;
}
```

```html
<!-- GOOD: 5 items, clear active state -->
<nav class="main-nav">
  <a href="/dashboard" class="active">Dashboard</a>
  <a href="/projects">Projects</a>
  <a href="/team">Team</a>
  <a href="/reports">Reports</a>
  <a href="/settings">Settings</a>
</nav>

<!-- BAD: 11 items, no grouping -->
<nav class="main-nav">
  <a href="/dashboard">Dashboard</a>
  <a href="/projects">Projects</a>
  <a href="/tasks">Tasks</a>
  <a href="/team">Team</a>
  <a href="/messages">Messages</a>
  <a href="/calendar">Calendar</a>
  <a href="/reports">Reports</a>
  <a href="/analytics">Analytics</a>
  <a href="/billing">Billing</a>
  <a href="/integrations">Integrations</a>
  <a href="/settings">Settings</a>
</nav>
```

---

## 2. Miller's Law -- Chunking Information

**Working memory holds approximately 7 (plus or minus 2) items.** When content exceeds this, chunk it into meaningful groups.

### Application: Chunking Data

```css
/* Phone number: chunked into groups of 3-4 */
.phone-input-group {
  display: flex;
  gap: 8px;
  align-items: center;
}

.phone-input-group input {
  text-align: center;
  font-size: 1.125rem;
  letter-spacing: 0.05em;
  font-variant-numeric: tabular-nums;
}

.phone-input-group input.area-code {
  width: 60px;
}

.phone-input-group input.prefix {
  width: 60px;
}

.phone-input-group input.line {
  width: 72px;
}

.phone-input-group .separator {
  color: oklch(0.6 0 0);
  font-size: 1.25rem;
}
```

```html
<!-- GOOD: Chunked into digestible groups -->
<div class="phone-input-group">
  <span class="separator">(</span>
  <input class="area-code" maxlength="3" placeholder="555" />
  <span class="separator">)</span>
  <input class="prefix" maxlength="3" placeholder="123" />
  <span class="separator">-</span>
  <input class="line" maxlength="4" placeholder="4567" />
</div>

<!-- BAD: One long undifferentiated field -->
<input type="tel" placeholder="5551234567" maxlength="10" />
```

### Application: Chunking Settings

```html
<!-- GOOD: Settings organized into chunks of 3-5 -->
<section class="settings-group">
  <h3>Appearance</h3>
  <div class="setting">Theme: Light / Dark / System</div>
  <div class="setting">Font size: Small / Medium / Large</div>
  <div class="setting">Compact mode: On / Off</div>
</section>

<section class="settings-group">
  <h3>Notifications</h3>
  <div class="setting">Email alerts: On / Off</div>
  <div class="setting">Push notifications: On / Off</div>
  <div class="setting">Digest frequency: Daily / Weekly</div>
</section>

<!-- BAD: 15 settings in a flat list -->
```

**Rule:** If you have more than 7 items in a list, group them. If you have more than 5 groups, add a second level of organization (tabs, sections, or pages).

---

## 3. Recognition Over Recall

**Show options; do not make users remember them.** Recognition (seeing and choosing) is far less costly than recall (retrieving from memory).

### Application

```css
/* Command palette: type to filter, see matching results */
.command-palette {
  position: fixed;
  top: 20%;
  left: 50%;
  transform: translateX(-50%);
  width: 560px;
  background: oklch(0.99 0 0);
  border-radius: 12px;
  box-shadow: 0 8px 40px oklch(0 0 0 / 0.2);
  overflow: hidden;
  z-index: 200;
}

.command-palette input {
  width: 100%;
  padding: 16px 20px;
  border: none;
  font-size: 1rem;
  outline: none;
  border-bottom: 1px solid oklch(0.9 0 0);
}

.command-palette .results {
  max-height: 320px;
  overflow-y: auto;
}

.command-palette .result-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 20px;
  cursor: pointer;
}

.command-palette .result-item:hover,
.command-palette .result-item.selected {
  background: oklch(0.96 0.02 250);
}

.command-palette .shortcut {
  font-size: 0.8125rem;
  color: oklch(0.55 0 0);
  font-family: monospace;
}
```

```html
<div class="command-palette">
  <input placeholder="Type a command..." />
  <div class="results">
    <div class="result-item selected">
      <span>New project</span>
      <span class="shortcut">Ctrl+N</span>
    </div>
    <div class="result-item">
      <span>Open settings</span>
      <span class="shortcut">Ctrl+,</span>
    </div>
    <div class="result-item">
      <span>Toggle sidebar</span>
      <span class="shortcut">Ctrl+B</span>
    </div>
  </div>
</div>
```

Users see commands (recognition) rather than memorizing them (recall). The keyboard shortcuts are shown alongside each command -- learning happens passively.

### More Recognition Patterns

| Instead of... (recall) | Use... (recognition) |
|----------------------|---------------------|
| Empty text field with no guidance | Placeholder text, autocomplete, recent searches |
| Toolbar icons with no labels | Icon + text label, or tooltip on hover |
| "Enter date in YYYY-MM-DD format" | Date picker component |
| Blank form with "Fill in all fields" | Pre-populated defaults, inline examples |
| Error: "Invalid input" | Error: "Email must include @ symbol" |

---

## 4. Progressive Disclosure

**Show only what is needed now. Reveal complexity on demand.**

### Application: Tabs vs Dropdown vs Inline

When to use which pattern for managing complexity:

| Pattern | Use When | Cognitive Cost |
|---------|----------|---------------|
| **Tabs** | 2-5 peer categories, user switches frequently | Low -- all options visible, content swaps in place |
| **Dropdown/select** | 6+ options, user picks once | Medium -- options hidden until opened |
| **Accordion/details** | Mixed-importance content, FAQ-style | Low -- titles visible, content on demand |
| **Multi-page wizard** | Sequential steps, each depends on previous | Medium -- progress indicator needed |
| **Modal** | Focused sub-task, then return | High -- context switch, use sparingly |

```css
/* Tabs: for 2-5 peer categories */
.tab-bar {
  display: flex;
  border-bottom: 1px solid oklch(0.88 0 0);
  gap: 0;
}

.tab {
  padding: 10px 20px;
  font-size: 0.9375rem;
  font-weight: 500;
  color: oklch(0.5 0 0);
  border-bottom: 2px solid transparent;
  cursor: pointer;
  background: none;
  border-top: none;
  border-left: none;
  border-right: none;
}

.tab.active {
  color: oklch(0.3 0.12 250);
  border-bottom-color: oklch(0.45 0.18 250);
  font-weight: 600;
}

.tab-content {
  padding: 24px 0;
}
```

### When to Disclose More

```html
<!-- Level 1: Summary (always visible) -->
<div class="order-summary">
  <h3>Order #4521</h3>
  <p>3 items -- $127.00 -- Shipped</p>

  <!-- Level 2: Details (one click) -->
  <details>
    <summary>View items</summary>
    <ul>
      <li>Widget A -- $45.00</li>
      <li>Widget B -- $52.00</li>
      <li>Widget C -- $30.00</li>
    </ul>
  </details>

  <!-- Level 3: Deep detail (two clicks or separate page) -->
  <a href="/orders/4521/tracking">View tracking details</a>
</div>
```

---

## 5. Consistent Patterns

**When an interaction works the same way everywhere, users learn it once.** Inconsistency forces re-learning at every screen.

### Application

```css
/* Consistent interactive pattern: all clickable cards behave the same */
.interactive-card {
  background: oklch(0.99 0 0);
  border-radius: 8px;
  padding: 20px;
  cursor: pointer;
  border: 1px solid oklch(0.9 0 0);
  transition: box-shadow 0.15s ease, border-color 0.15s ease;
}

.interactive-card:hover {
  border-color: oklch(0.8 0 0);
  box-shadow: 0 2px 8px oklch(0 0 0 / 0.08);
}

.interactive-card:active {
  box-shadow: 0 1px 2px oklch(0 0 0 / 0.1);
}

/* SAME pattern for project cards, team cards, report cards.
   User learns hover=clickable once, applies everywhere. */
```

### Consistency Checklist

- Same action, same position (Save is always bottom-right, Cancel is always left of Save)
- Same interaction, same feedback (all deletions ask for confirmation)
- Same data type, same format (dates always "Mar 9, 2026", never mixed with "2026-03-09")
- Same component, same appearance (all dropdowns look the same app-wide)
- Same gesture, same result (swipe-left always archives, never sometimes deletes)

### Common Mistake

```css
/* Page A: Delete button is red, bottom-right */
.page-a .delete { background: red; float: right; }

/* Page B: Delete button is a text link, inline */
.page-b .delete { color: red; text-decoration: underline; }

/* Page C: Delete is an icon with no label */
.page-c .delete { background: none; }
/* Three different patterns for the same action.
   User must re-learn "how do I delete?" on every page. */
```

---

## 6. Sensible Defaults

**Pre-fill the common case.** Every field a user does not have to think about is cognitive load removed.

### Application

```html
<!-- GOOD: Defaults pre-selected for the common case -->
<form class="new-project">
  <label>Project name</label>
  <input type="text" placeholder="My Project" />

  <label>Visibility</label>
  <select>
    <option selected>Private</option>  <!-- Most users want private -->
    <option>Public</option>
  </select>

  <label>Template</label>
  <select>
    <option selected>Blank project</option>  <!-- Simplest option first -->
    <option>From import</option>
    <option>Marketing template</option>
  </select>

  <label>
    <input type="checkbox" checked />
    Enable notifications  <!-- Most users want this -->
  </label>
</form>

<!-- BAD: Every field starts empty -->
<form class="new-project">
  <label>Project name</label>
  <input type="text" />

  <label>Visibility</label>
  <select>
    <option value="">-- Select --</option>
    <option>Private</option>
    <option>Public</option>
  </select>
  <!-- Forces user to make a decision before they even know
       what the project is about -->
</form>
```

### Default Selection Rules

| Decision | Good Default | Reasoning |
|----------|-------------|-----------|
| Notification frequency | Weekly digest | Not too noisy, not silent |
| Privacy | Private | Safe default, user opts into exposure |
| Date range for reports | Last 30 days | Most common reporting period |
| Language | Browser/OS language | Respect system setting |
| Theme | System preference | `prefers-color-scheme` |
| Sort order | Most recent first | Users care about what is new |

---

## 7. Error Prevention Over Error Recovery

**Make it hard to make mistakes.** Every error message is evidence of a design failure.

### Application

```css
/* Disable impossible actions instead of showing errors after */
.btn-submit:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  pointer-events: none;
}

/* Inline validation as user types -- prevents errors at submit */
.input-field.valid {
  border-color: oklch(0.55 0.15 145);
}

.input-field.invalid {
  border-color: oklch(0.55 0.2 25);
}

.validation-message {
  font-size: 0.8125rem;
  margin-top: 4px;
  color: oklch(0.5 0.18 25);
}
```

```html
<!-- GOOD: Prevent errors with constraints -->
<label for="quantity">Quantity (1-100)</label>
<input id="quantity" type="number" min="1" max="100" value="1" />

<!-- GOOD: Confirm destructive actions -->
<button onclick="confirmDelete()">Delete project</button>

<!-- BAD: Free text for structured data -->
<label for="date">Date</label>
<input id="date" type="text" placeholder="Enter a date" />
<!-- Users will type "tomorrow", "3/9", "March 9th 2026",
     "09-03-2026" -- all of which need parsing and may fail. -->
```

### Prevention Patterns

| Error Type | Prevention Pattern |
|-----------|-------------------|
| Wrong format | Use constrained inputs (`type="email"`, `type="date"`, `type="number"`) |
| Out of range | Set `min`/`max` attributes, disable invalid options |
| Accidental deletion | Confirmation dialog, undo instead of confirm |
| Incomplete submission | Disable submit until required fields are valid |
| Duplicate entry | Check on blur, show "already exists" before submit |

---

## 8. Fitts's Law -- Size and Distance

**The time to reach a target is a function of its size and distance.** Important targets should be large and close to where the user's attention already is.

### Application

```css
/* Primary actions: large touch targets, prominent placement */
.btn-primary {
  min-height: 44px;      /* Minimum touch target */
  min-width: 120px;
  padding: 12px 24px;
  font-size: 1rem;
}

/* Destructive actions: smaller, requires deliberate effort */
.btn-danger-small {
  min-height: 36px;
  padding: 6px 12px;
  font-size: 0.8125rem;
}

/* FAB (floating action button): large, always reachable */
.fab {
  position: fixed;
  bottom: 24px;
  right: 24px;
  width: 56px;
  height: 56px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  box-shadow: 0 4px 12px oklch(0 0 0 / 0.15);
}
```

### Fitts's Law Rules

| Element | Sizing Guidance |
|---------|----------------|
| Primary action button | At least 44px tall, generous horizontal padding |
| Navigation links | At least 44px touch target (padding counts) |
| Close/dismiss buttons | At least 44x44px, positioned at expected location (top-right) |
| Toolbar icons | At least 36x36px with 8px spacing between |
| Inline text links | Entire text is the target, not just the underline |

### Distance Rule

Place related actions near the content they act on:

```html
<!-- GOOD: Edit button is next to the thing being edited -->
<div class="list-item">
  <span class="item-name">Project Alpha</span>
  <button class="btn-icon" aria-label="Edit Project Alpha">Edit</button>
</div>

<!-- BAD: All actions in a toolbar at the top of the page,
     content at the bottom. User must travel the entire screen
     to act on a specific item. -->
```

---

## Form Design That Reduces Load

Forms are where cognitive load problems concentrate. Apply all principles together:

```css
.smart-form {
  max-width: 480px;    /* Constrain width -- long lines are hard to scan */
}

.smart-form .field {
  margin-bottom: 24px; /* Clear separation between fields */
}

.smart-form label {
  display: block;
  font-size: 0.875rem;
  font-weight: 600;
  color: oklch(0.3 0 0);
  margin-bottom: 6px;
}

.smart-form .helper-text {
  font-size: 0.8125rem;
  color: oklch(0.55 0 0);
  margin-top: 4px;
}

.smart-form input,
.smart-form select {
  width: 100%;
  padding: 10px 14px;
  border: 1px solid oklch(0.8 0 0);
  border-radius: 8px;
  font-size: 1rem;
  transition: border-color 0.15s ease;
}

.smart-form input:focus,
.smart-form select:focus {
  outline: none;
  border-color: oklch(0.5 0.18 250);
  box-shadow: 0 0 0 3px oklch(0.5 0.18 250 / 0.15);
}
```

```html
<form class="smart-form">
  <!-- Sensible default + constrained input -->
  <div class="field">
    <label for="name">Project name</label>
    <input id="name" type="text" value="Untitled Project" />
  </div>

  <!-- Recognition over recall: select, not free text -->
  <div class="field">
    <label for="type">Project type</label>
    <select id="type">
      <option selected>Web application</option>
      <option>Mobile app</option>
      <option>API service</option>
    </select>
  </div>

  <!-- Chunked: only 3 fields visible. Advanced options hidden. -->
  <div class="field">
    <label for="desc">Description</label>
    <input id="desc" type="text" placeholder="Optional" />
    <span class="helper-text">Brief summary visible to team members</span>
  </div>

  <!-- Progressive disclosure: advanced settings behind toggle -->
  <details>
    <summary>Advanced settings</summary>
    <div class="field">
      <label for="slug">URL slug</label>
      <input id="slug" type="text" placeholder="auto-generated" />
    </div>
  </details>

  <button type="submit" class="btn-primary">Create project</button>
</form>
```

This form applies:
- **Hick's Law:** 3 visible fields, not 10
- **Miller's Law:** Chunked into essential + advanced
- **Recognition:** Select for project type, not free text
- **Defaults:** Name pre-filled, type pre-selected
- **Error prevention:** Description marked "Optional," slug auto-generated
- **Progressive disclosure:** Advanced settings hidden by default
- **Fitts's Law:** Submit button is full-width and 44px+ tall

---

## Quick Reference

| Principle | Core Rule | When Violated |
|-----------|----------|---------------|
| Hick's Law | Fewer choices per decision point | User freezes, bounces, or picks randomly |
| Miller's Law | Chunk into groups of 5-7 | User forgets options, re-reads content |
| Recognition > Recall | Show, do not ask to remember | User guesses, makes errors, seeks help |
| Progressive Disclosure | Complexity on demand | User overwhelmed by options they do not need |
| Consistency | Same pattern everywhere | User re-learns at every screen |
| Sensible Defaults | Pre-fill the common case | User makes unnecessary decisions |
| Error Prevention | Constrain, do not correct | User sees error messages, feels punished |
| Fitts's Law | Big targets, close placement | User misclicks, slows down, gets frustrated |
