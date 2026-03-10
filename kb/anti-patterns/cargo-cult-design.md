# Cargo Cult Design

Cargo cult design is copying design patterns from successful products without understanding why they work or whether they fit your context. It matters because it produces interfaces that look polished but fail users -- the visual language says one thing, the actual functionality says another, and the result is confusion masquerading as professionalism.

## What Cargo Cult Design Is

The term comes from post-WWII Pacific islanders who built replica airstrips and control towers from bamboo, hoping to attract the cargo planes they had seen during the war. The form was correct. The function was absent.

In design, cargo culting means reproducing the surface appearance of a successful interface without understanding the research, user testing, and iterative refinement that produced it. The result looks right but does not work right -- because the context is different.

## The Seven Cargo Cults

### 1. "Stripe Did It"

**The pattern**: Copying Stripe's documentation style, pricing page layout, or API reference design for a product that is nothing like Stripe.

**Why Stripe's design works for Stripe**:
- Their audience is developers who read documentation for hours
- Their product is invisible infrastructure -- the docs ARE the product experience
- Their pricing is complex (metered billing, volume discounts) and needs detailed explanation
- They invested years of A/B testing on those specific layouts

**When copying Stripe goes wrong**:
- Your users are not developers and do not want to read documentation
- Your product has a visual interface that should speak for itself
- Your pricing is simple (three tiers) and does not need Stripe's elaborate comparison tables
- You copy the gradient mesh backgrounds and clean typography but not the information architecture that makes Stripe's docs useful

**The fix**: Study what Stripe optimized FOR (developer comprehension, trust, clarity of complex pricing) and solve those same problems for YOUR audience with YOUR constraints.

### 2. Dashboard-itis

**The pattern**: Making everything a dashboard. Every feature gets a chart. Every page has a sidebar with navigation to more dashboards. The home screen is a dashboard with KPIs that nobody acts on.

**Why dashboards exist**:
- They aggregate data from multiple sources into a single view
- They surface anomalies that require action
- They track progress toward specific goals

**When dashboards are wrong**:
- When users have one thing to do (show them that thing, not a dashboard of metrics about it)
- When the metrics do not drive decisions (vanity metrics like "total users" without context)
- When the data updates too slowly to warrant constant monitoring
- When a simple list, table, or notification would serve the user better

**The fix**: Ask "What action will the user take based on this data?" If the answer is "none," remove it. If the answer is "check a specific number," show that number without the dashboard chrome. Build dashboards only when users genuinely need to monitor multiple changing values simultaneously.

### 3. Over-Componentization

**The pattern**: Breaking everything into reusable components before understanding the actual use cases. Building a "Button" component with 47 props before you have built a single screen.

**Why component systems exist**:
- They reduce duplication across a mature codebase
- They enforce consistency across a large team
- They speed up development once the patterns are established

**When over-componentization is wrong**:
- When you are in the first weeks of a project and do not yet know what patterns will repeat
- When a component is used in exactly one place (it is not reusable, it is just indirection)
- When the abstraction is leaky -- the component has so many props and escape hatches that it is harder to use than raw HTML
- When you spend more time maintaining the component library than building features

```jsx
// Over-componentized: 14 props to render a simple section
<ContentSection
  title="Features"
  titleSize="large"
  titleWeight="bold"
  titleColor="primary"
  layout="grid"
  columns={3}
  gap="large"
  padding="xlarge"
  background="subtle"
  border={false}
  rounded={true}
  animate={true}
  animationDelay={200}
  testId="features-section"
>
  {children}
</ContentSection>

// Better: just write the HTML until you see what actually repeats
<section className="features-section">
  <h2>Features</h2>
  <div className="features-grid">
    {children}
  </div>
</section>
```

**The fix**: Build three screens first. Then look at what repeated. Extract THOSE patterns into components. Start concrete, abstract later. The rule of three: do not abstract until you have seen the pattern three times.

### 4. Trend-Chasing

**The pattern**: Adopting glassmorphism, neubrutalism, bento grids, or whatever visual trend is currently popular on Dribbble, not because it serves users but because it looks modern.

**Recent trends and their actual use cases**:

| Trend | Legitimate Use | Cargo Cult Use |
|-------|---------------|----------------|
| Glassmorphism | Overlay panels where seeing through matters (Apple's Liquid Glass) | Frosted glass cards on a static page where nothing is behind them |
| Neubrutalism | Playful, personality-driven brands (creative agencies, indie games) | Enterprise SaaS trying to look "edgy" |
| Bento grids | Content with genuinely varied importance/size (Apple product pages) | Equal-importance content forced into unequal boxes |
| Dark mode | Apps used in low-light, media-heavy content, developer tools | Marketing sites where readability matters more than atmosphere |
| Micro-animations | Feedback for user actions (button press, form submit) | Decorative animations that add load time and distract |

**The fix**: For each trend, ask: "Does this serve my users better than the conventional approach?" If the answer is "no, but it looks cool," it is cargo cult design. Trends are inputs to your design process, not outputs.

### 5. Metric Theater

**The pattern**: Adding charts, KPIs, progress bars, and analytics displays that look impressive but do not drive any decision or action.

**Symptoms**:
- A chart that shows "Total Users: 1,247" but nobody uses that number for anything
- Progress bars that are always at 100% or never change
- "Activity feed" showing events nobody reviews
- Pie charts with two slices (just show the percentage)
- Line charts with a single data point (that is not a line, it is a dot)

**Why metrics should exist**:
- They answer a specific question ("Are we growing?")
- They trigger a specific action ("Churn spiked -- investigate")
- They track progress toward a specific goal ("70% to launch")

**The fix**: For every metric on screen, write down the sentence: "When this number is [X], I will do [Y]." If you cannot complete the sentence, remove the metric. A screen with three meaningful numbers is more powerful than a dashboard with thirty decorative ones.

### 6. Permission-Seeking

**The pattern**: Too many confirmation dialogs, "Are you sure?" prompts, and multi-step verification flows for low-risk actions.

**Symptoms**:
- "Are you sure you want to delete this draft?" (drafts are inherently temporary)
- A three-step modal to change a profile picture
- Confirmation dialog for saving changes (saving should not need confirmation)
- "This action cannot be undone" for actions that could easily be undone with an undo button

**Why confirmations exist**:
- To prevent genuinely destructive, irreversible actions (deleting a production database)
- To verify high-stakes decisions (sending money, publishing to millions)
- To ensure informed consent (sharing personal data with third parties)

**When they are cargo cult**:
- The action is easily reversible (just add undo instead of asking permission)
- The stakes are low (editing a draft, changing settings, removing a filter)
- The confirmation is reflexive -- users click "Yes" without reading because they are trained to by the volume of unnecessary confirmations

**The fix**: Implement undo instead of confirm. Gmail's "Undo Send" is better design than "Are you sure you want to send this email?" because it does not interrupt flow. Reserve confirmation dialogs for actions that are genuinely destructive AND irreversible.

### 7. Pixel-Perfect Cargo Culting

**The pattern**: Obsessing over visual polish (pixel-perfect alignment, smooth animations, perfect shadows) while ignoring fundamental interaction design problems.

**Symptoms**:
- Beautiful form that does not validate inputs
- Perfectly animated page transition that takes 800ms and blocks interaction
- Gorgeous typography on a page where the user cannot find the "Submit" button
- Design system with 200 components but no error state patterns

**The fix**: Function before finish. A form that validates correctly with default browser styling is better than a beautiful form that swallows errors silently. Polish is the last step, not the first.

## How to Evaluate Pattern Fit

Before adopting any pattern from another product, run through this checklist:

### Context Analysis

```
1. WHO are my users?
   - Are they the same type of user as [product I'm copying from]?
   - Same technical literacy? Same goals? Same environment?

2. WHAT problem does this pattern solve?
   - Is it the same problem I have?
   - Or does my problem just look similar on the surface?

3. WHY did [product] choose this approach?
   - Was it A/B tested? (Most Stripe/Airbnb/Apple patterns were)
   - Does the company share design rationale? (Check their design blogs)
   - Or am I guessing why it works?

4. WHAT is my alternative?
   - What is the simpler version?
   - What happens if I do nothing?
   - Is the conventional solution actually fine?

5. WHAT will I measure?
   - How will I know if this pattern works in MY context?
   - Am I willing to revert if it doesn't?
```

### Red Flags

The pattern is probably cargo cult if:

- You cannot explain WHY it works, only that a successful company does it
- The pattern solves a problem you do not have
- You are adopting it because your designer/PM/CEO saw it somewhere
- The pattern requires significant engineering effort for marginal UX improvement
- You cannot define a metric to validate whether it helps your users
- The justification is "it looks professional" or "users expect this" without evidence

### Green Flags

The pattern is probably legitimate if:

- You can articulate the specific user problem it solves in your context
- You have evidence (user research, support tickets, analytics) that this problem exists
- The pattern is appropriate for your audience's technical sophistication
- You can measure whether it improves the relevant user outcome
- You have adapted it to your specific context rather than copying it exactly
