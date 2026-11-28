---
name: ui-design-system
description: Build or refactor frontend UI using the repository's design system. Apply its component, typography, spacing, icon, and motion rules, then verify accessibility, responsiveness, and interactions in a browser.
---

# UI design system

## Inspect before implementing

1. Query the custom `auto-engineer` MCP for relevant design skills. If it is unavailable, continue with the repo's design guidance and report the missing tool.
2. Read the applicable `AGENTS.md` and `DESIGN.md`, then inspect `package.json`, theme and Tailwind configuration, global CSS, and the nearest existing components and screens. Identify the primitives, tokens, breakpoints, asset conventions, and variants you can reuse.
3. Choose implementation patterns in this order: existing project patterns, existing architecture, existing components, existing styling system, then external library defaults. Preserve working patterns unless the task specifically changes them. Use the project's framework and write clean, composable React components where the repo uses React.
4. Consult Stitch, shadcn, and Shoogle MCPs when you need new UI building blocks. Use the connected tools that fit the task. Reuse the repo's primitives and normalize any retrieved component to its tokens, variants, markup, and interaction patterns before integrating it.

### Gather design evidence

- Find one representative screen with a similar job and one instance of each component you expect to change. Check which layout and styling decisions are shared and which belong to that screen.
- Inspect the actual theme values before mapping an imported component. Check spacing, type roles, colors, corner radii, shadows, focus treatment, and responsive behavior. Translate tokens by role, such as muted text or selected surface.
- Follow the repo's ownership boundaries. Use the shared component for a shared behavior, a local composition for a screen-specific arrangement, and a new variant when an existing component needs a distinct, reusable state or treatment.
- If a design tool produces a full page, extract the parts that serve the brief. Keep the repo's routing, state ownership, component APIs, and styling conventions. Confirm where assets come from and which sizes or variants the page actually needs.
- For an existing interface, get a rendered baseline when available. Capture the widths and states most likely to change so you can compare the same view after implementation.

## Keep the visual system coherent

- Prioritize usability, then consistency, structure, and decoration. Make primary, secondary, and tertiary content and actions easy to distinguish. Keep useful visual character without adding decoration that competes with the task.
- Use the existing grid, spacing scale, breakpoints, and alignment. Use named tokens for spacing, colors, typography, and surfaces. Avoid arbitrary values and extend the system only when the task needs it. Preserve hierarchy across viewport sizes and keep critical functions available on mobile.
- Reuse component variants and align hover, focus-visible, active, and disabled states across similar controls. Keep semantic HTML, labels, keyboard reachability, visible focus, and contrast. Give interactive controls at least a 44px hit area, increasing the hit area without inflating the visual control if needed.
- Cap new or changed card, container, and input radii at `rounded-md` or its repo equivalent. Reserve `rounded-full` for avatars and pills. Honor explicit project or task requirements for other shapes.
- Follow the existing asset and icon conventions. Prefer clean SVGs when consistent with the project. For a new icon system that needs a library, choose Famicons or Iconsax. Use one icon library and keep sizing, alignment, and stroke or fill consistent. Use a different library only if the project already uses it or the brief explicitly asks for it.
- Avoid generic SaaS hero layouts, decorative gradients and glows, excessive blur, glass effects, heavy shadows, arbitrary colors, repeated template sections, and equal visual weight across elements.

### Compose the screen

1. Start with the user's first decision. Identify the page title, the main action, and the supporting information the user needs to act. Give the next action the clearest visual treatment within its context.
2. Establish a shared content edge and max width. Align section headings, text, and controls to that edge unless the brief calls for a full-bleed layer. Use the spacing scale to separate sections and keep related items close together.
3. Choose a layout that describes the content. Use a split view when the two sides have distinct roles, a list for scanning, and a grid when items need equal treatment. Use a separate surface when a boundary makes the content easier to read or interact with.
4. Use existing breakpoints. At narrow widths, stack in reading order, keep primary actions reachable, and preserve navigation and search in a suitable mobile control. Test long labels, user-generated text, and content with fewer or more items.
5. Give each section a job. Use section labels, statistics, badges, and illustrations when they convey information or a requested identity. Cut filler copy and decoration that compete with actions or repeat adjacent content.

### Build component states

| Component | What to preserve or verify |
| --- | --- |
| Button or link | Use a button for an action and a link for navigation. Keep the label specific. Check focus-visible, hover, press, disabled, and pending behavior where applicable. A pending action should give feedback and prevent duplicate submission. |
| Input or search | Provide a visible label or an accessible name where appropriate. Keep help and errors near the field. Verify keyboard use, long input, and reset or clear behavior if present. |
| Menu or popover | Reuse the repo's overlay primitive. Verify trigger, placement, overflow, dismissal, and focus after closing. Anchor the animation to the trigger. |
| Dialog or drawer | Keep the title and actions reachable at short viewport heights. Verify initial focus, focus containment, Escape behavior, and return to the trigger. Avoid custom focus management if the primitive handles it. |
| Tabs | Make the selected tab clear without relying on color alone. Keep its panel association and keyboard behavior. Check long labels and all panels at narrow widths. |
| List, table, or grid | Check empty, loading, error, and populated states where they apply. Keep filters, important content, and row or item actions available at narrow widths. |

When extending a design system, check a second usage of the affected component. Keep unrelated consumers on their existing behavior and appearance unless the brief calls for a system-wide change.

## Set typography and surfaces

Use project typography and surface tokens first. For a new system, define the following sizes as tokens. If existing sizes differ, preserve their hierarchy and adapt the scale proportionally across breakpoints.

| Role | Target |
| --- | --- |
| Hero heading | 64px |
| Subheading | 18px |
| Button text | 16px |
| Navbar text | 16px |
| Badge text | 14px |

When starting without a design system:

- Choose a font that fits the brief. Options include Plus Jakarta Sans, Geist, Manrope, Satoshi, Switzer, General Sans, Figtree, Bricolage Grotesque, Instrument Sans, Open Sauce One, Geologica, Outfit, IBM Plex Sans, Space Grotesk, and LT Superior.
- For a light surface, prefer a suitable off-white such as `#FAF9F6`, `#FFFAFA`, `#FFFFF0`, `#F0F8FF`, or `#F8F8FF`. Verify text contrast on the chosen surface.
- Where tactile buttons fit, combine a subtle top inset highlight such as `inset 0 1px 0 rgba(255,255,255,0.25)`, a grounded bottom shadow, a slight directional gradient for depth, and a crisp text shadow if it preserves contrast. Keep a 16px label, a 44px hit area, and `scale(0.97)` on press for pointer interactions. Keep the gradient confined to the control's treatment.
- For an editorial hero, CSS masking over a dithered image can add texture. A media-led hero can layer a background video under readable content, use a lighter overlay at narrow widths, and follow with stacked content or accessible tabs. Apply those patterns when the brief calls for them and keep foreground actions accessible.

### Apply type, color, and depth

- Assign a stable type role to each element before choosing a size or weight. Check the hero at narrow widths and with a long heading. Adjust through the repo's responsive type tokens and let text wrap where needed.
- Use weight, line height, and spacing to support the hierarchy. Keep long text at a comfortable measure. Reserve the most expressive display treatment for the area that needs it and keep controls readable and consistent.
- Define foreground and background pairs together. Check default, muted, selected, and disabled text on the actual surface, including overlays on top of media. Give error and success states text or another cue alongside color.
- Keep a consistent surface hierarchy across pages. Use a small change in tone, an existing border token, or a restrained shadow to separate layers. Follow the repo's dark-theme tokens when they exist.
- Align icons to the text or control they accompany. Keep stroke and fill treatment consistent. Mark purely decorative icons hidden from assistive technology and give an icon-only control an accessible name.

### Tactile button example

Map the custom properties below to the repo's existing tokens. Apply the treatment to a shared button variant when multiple controls use it. Use the existing inner content wrapper for `.button__surface` if the component has one. The button owns the hit area and focus ring. The inner surface owns the press effect.

```css
.button--tactile {
  display: inline-grid;
  min-inline-size: 44px;
  min-block-size: 44px;
  padding: 0;
  border: 0;
  background: transparent;
}

.button--tactile > .button__surface {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding-inline: var(--button-inline-padding);
  border-radius: var(--radius-md);
  background: var(--button-surface);
  color: var(--button-text);
  font-size: var(--font-size-control, 1rem);
  box-shadow: inset 0 1px 0 rgb(255 255 255 / 25%),
    var(--button-bottom-shadow);
  transition: transform 120ms ease-out;
}

.button--tactile:focus-visible {
  outline: 2px solid var(--focus-ring);
  outline-offset: 2px;
}

@media (hover: hover) and (pointer: fine) and (prefers-reduced-motion: no-preference) {
  .button--tactile:active:not(:disabled):not([aria-disabled="true"]) > .button__surface {
    transform: scale(0.97);
  }
}

@media (prefers-reduced-motion: reduce) {
  .button--tactile > .button__surface {
    transition: none;
  }
}
```

Use the project's disabled and pending variants. Confirm that focus remains visible, the hit area stays stable when pressed, and activation logic handles `aria-disabled` where it is used.

## Set motion

Keep finite UI transitions under 300ms, including navigation effects. Choose duration by size and distance. Make exits roughly 20% faster than entrances.

| Interaction | Duration |
| --- | --- |
| Micro-interaction | 100–150ms |
| Dropdown or tooltip | 150–250ms |
| Modal or drawer | 200ms to just under 300ms |

- Use `ease-out` for entering and exiting the viewport, `ease-in-out` for an on-screen move or morph, `ease` for hover, and `linear` for intentionally continuous motion. Default to `ease-out`. Avoid `ease-in` for UI transitions.
- Transition named properties only, for example `transition: transform 200ms ease-out`. Use interruptible CSS transitions for rapidly retriggered interactions. Prefer transform-based `translateX()` and `translateY()` and opacity over layout animation. If a transform stutters, apply `will-change: transform` locally where it helps. Animate a child if the parent is the hover target.
- For a scale entrance, start at `scale(0.95)` and `opacity: 0`. If a subtle blur improves a justified transition, keep it under 20px. Set popover `transform-origin` to the trigger, using the primitive's origin variable where available.
- Wrap pointer hover rules in `@media (hover: hover) and (pointer: fine)`. Skip decorative animation on keyboard-driven state changes and retain visible focus. Skip delay and animation after the first tooltip in a sequence. Stagger related list items by 30–80ms when useful without making the sequence wait unnecessarily.
- Respect `prefers-reduced-motion`. Make the same content and actions available with motion reduced or disabled.
- For same-origin multi-page navigation, add the following opt-in to global CSS loaded by every participating document. Use a shared stylesheet if both pages already load it. Keep the existing router's approach for client-side navigation. [Chrome's cross-document transitions guide](https://developer.chrome.com/docs/web-platform/view-transitions/cross-document).

```css
@view-transition {
  navigation: auto;
}
```

### Diagnose motion problems

| Symptom | Change to try |
| --- | --- |
| Control jumps when a transition begins | Replace `transition: all` with the properties that should move. Check whether a layout change can be expressed with opacity or a transform. |
| Element appears to pop out of nothing | Start around `scale(0.95)` with zero opacity. Keep the movement small enough for the component's size. |
| Moving a pointer across an edge starts and stops hover | Keep the parent as a stable hit area and move a child. Test on a touch viewport too. |
| Popover grows from the center of the screen | Use the position of the trigger as `transform-origin`. Verify top, bottom, and edge placements. |
| Reopening a menu mid-animation feels broken | Prefer an interruptible transition and confirm the final visible and interactive state after fast toggles. |
| A list looks slow even though each item is quick | Shorten the stagger or limit it to the initial group. Keep necessary content usable immediately. |
| Tooltip delays interrupt work | Keep the normal initial delay, then skip it when moving directly across related triggers. |
| Page transition flickers or lands on a blank frame | Check that both pages load the opt-in rule and that the destination's media has reserved dimensions and a fallback surface. Verify the animation duration and reduced-motion behavior. |

Treat the time between input and usable UI as part of the check. Verify entrances, faster exits, repeated triggers, and immediate keyboard feedback. Keep ambient effects separate from interaction timing and disable nonessential loops for reduced motion.

## Optional pattern for a media-led landing page

Use this pattern when the brief asks for a cinematic or editorial landing page. Take component styles, colors, type, and assets from the project or current brief.

1. **Hero.** Use a relative, viewport-height frame with an off-white base and three layers. Keep the background color at the bottom, media in the middle, and the navbar and content on top. Try a right-aligned desktop video at roughly 55% width if the brief suits that composition. At narrow widths, let it fill the frame and reduce its visual weight behind text. Provide a poster or static fallback and make title, actions, and navigation usable before media loads.
2. **Navbar.** Pair the logo with desktop navigation and a search control when the product needs search. At narrow widths, move the same actions into an accessible menu. Check menu dismissal and keyboard focus. Keep desktop and mobile actions equivalent.
3. **Hero content.** Set a clear heading, one primary action, and a distinct secondary link if needed. Place supporting content below them. Use a real statistic or credibility cue only when the brief supplies one. If a diagonal SVG divider is part of the design, anchor it to the base of the hero, let it inherit the next section's surface, and reserve enough bottom space to keep content clear.
4. **About.** If the next section uses a dark surface, treat the switch as a clear boundary. Place image or video alongside a heading, explanation, and relevant actions on desktop. Stack them in reading order on mobile. Use project tokens for media dimensions and avoid a fixed content height that clips longer copy.
5. **Insights.** On desktop, use a tab list beside a panel whose image, headline, description, and action update together. Stack the list and panel on mobile and preserve access to every tab. Reserve the image aspect ratio to avoid shifts and use available assets from the brief. Treat author and date as content fields where needed.

For decorative video, use muted inline playback when appropriate and provide a pause control where required. Respect reduced-motion preferences and verify a usable static fallback. Original examples used a light hero over a dark follow-up, system typography, and a single icon set. Exact colors, fonts, and spacing come from the active design system.

## Verify the rendered UI

Use Chrome DevTools MCP on the running app. Check changed flows at desktop and mobile widths. Check keyboard and pointer interactions, relevant loading, empty, and error states, and look for console or network regressions. Verify spacing, grid alignment, typography, contrast, labels, focus, and motion timing. Fix issues within scope before finishing.

If DevTools MCP is unavailable, use the repo's browser tests or another browser tool for visual and interaction checks. For a static DOM snapshot, use the actual local URL with Chromium.

```bash
chromium --headless --disable-gpu --virtual-time-budget=5000 --dump-dom http://localhost:5173
```

A DOM snapshot can confirm rendered markup. Use a live browser for layout and interaction checks, and report any checks you could not run.

### Browser review

1. Open the changed screen with representative content. Compare it with the baseline and an adjacent screen at the same viewport. Check section edges, spacing increments, alignment, type hierarchy, and surface treatment.
2. Test the narrowest supported width, widths on both sides of the relevant breakpoints, and a wide viewport. Watch for sideways scrolling, clipped content, covered actions, unreadable media overlays, and prominent empty gaps.
3. Use pointer, touch emulation, and keyboard. Check hover, focus-visible, press, disabled, and pending states as applicable. Open and close overlays and verify dismissal and focus return. Try rapid repeated interactions.
4. Exercise relevant data states. Confirm loading feedback, readable empty states, and recoverable errors. Check a slow or failed media request when media is central to the design.
5. Enable reduced motion. Confirm that navigation and controls still work, keyboard actions stay immediate, and every animated state has the same information and action as its static state.
6. Review semantic structure, accessible names, control sizes, contrast, and visible focus. Check console and network activity while completing the changed flow. Run the repo's applicable frontend checks and report the paths and states verified.
