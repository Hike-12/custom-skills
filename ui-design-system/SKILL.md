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

## Keep the visual system coherent

- Prioritize usability, then consistency, structure, and decoration. Make primary, secondary, and tertiary content and actions easy to distinguish. Keep useful visual character without adding decoration that competes with the task.
- Use the existing grid, spacing scale, breakpoints, and alignment. Use named tokens for spacing, colors, typography, and surfaces. Avoid arbitrary values and extend the system only when the task needs it. Preserve hierarchy across viewport sizes and keep critical functions available on mobile.
- Reuse component variants and align hover, focus-visible, active, and disabled states across similar controls. Keep semantic HTML, labels, keyboard reachability, visible focus, and contrast. Give interactive controls at least a 44px hit area, increasing the hit area without inflating the visual control if needed.
- Cap new or changed card, container, and input radii at `rounded-md` or its repo equivalent. Reserve `rounded-full` for avatars and pills. Honor explicit project or task requirements for other shapes.
- Follow the existing asset and icon conventions. Prefer clean SVGs when consistent with the project. For a new icon system that needs a library, choose Famicons or Iconsax. Use one icon library and keep sizing, alignment, and stroke or fill consistent. Use a different library only if the project already uses it or the brief explicitly asks for it.
- Avoid generic SaaS hero layouts, decorative gradients and glows, excessive blur, glass effects, heavy shadows, arbitrary colors, repeated template sections, and equal visual weight across elements.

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

## Verify the rendered UI

Use Chrome DevTools MCP on the running app. Check changed flows at desktop and mobile widths. Check keyboard and pointer interactions, relevant loading, empty, and error states, and look for console or network regressions. Verify spacing, grid alignment, typography, contrast, labels, focus, and motion timing. Fix issues within scope before finishing.

If DevTools MCP is unavailable, use the repo's browser tests or another browser tool for visual and interaction checks. For a static DOM snapshot, use the actual local URL with Chromium.

```bash
chromium --headless --disable-gpu --virtual-time-budget=5000 --dump-dom http://localhost:5173
```

A DOM snapshot can confirm rendered markup. Use a live browser for layout and interaction checks, and report any checks you could not run.
