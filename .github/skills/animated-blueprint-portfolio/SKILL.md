---
name: animated-blueprint-portfolio
description: Design or implement an interactive engineering portfolio with animated blueprint drawings, a navigable scene, and optional flow visualization. Use when asked to create or adapt a blueprint-style portfolio experience.
---

# Animated Blueprint Portfolio

Create a technical-drawing-inspired portfolio scene that remains readable, responsive, accessible, and honest about what its animations represent.

## Before changing code

1. Inspect the current page structure, styles, JavaScript entry points, project data, and existing interactions.
2. Reuse the site's visual system and components. This portfolio is static HTML, CSS, and JavaScript with Three.js already used for interactive 3D models; do not introduce a framework or replace the architecture without a clear need.
3. Keep the scope focused. A blueprint visual treatment does not require simulated flow physics. Only add a real-time flow solver when specifically requested.
4. Preserve existing project content, links, 3D viewers, navigation, and responsive behavior unless the task explicitly calls for changing them.

## Visual and interaction model

- Use a consistent engineering palette: blueprint blue or the site's existing dark surfaces, high-contrast drawing lines, restrained section accents, and readable technical labels.
- Draw grids, section boundaries, dimension marks, leaders, labels, and schematic geometry with Canvas 2D or SVG. Use HTML for selectable text, controls, and project links.
- For a continuous tunnel, define a world coordinate system and place sections and projects at stable world positions. Move a camera offset through that world in response to scroll or a station slider; do not reposition every project independently per frame.
- Keep project content data-driven where appropriate. Separate project metadata and world positions from drawing and camera code.
- Use a URL hash or query parameter only when useful for deep links. Parse it defensively and keep browser history predictable.
- Animate with `requestAnimationFrame` only while updates are needed. Redraw on resize, camera changes, or interaction; avoid continuous work for a static scene.
- Keep animation distinct from project evidence. Decorative particles or flow must not be presented as CFD results. If a numerical solver is explicitly requested, document its model and assumptions and provide a non-WebGL fallback.

## Layering and performance

- Prefer separate layers for the drafting scene, moving project content, and optional animated visualization. Use DOM for semantic content and Canvas/WebGL for visuals that benefit from drawing.
- Keep canvas dimensions aligned to the viewport and cap device-pixel ratio to avoid excessive GPU and memory use.
- Use `ResizeObserver` or a debounced resize handler, and clean up observers, event handlers, and animation frames when a scene is removed.
- Pause or reduce work when the scene is outside the viewport or the tab is hidden. Do not start multiple expensive simulations by default.
- For optional GPU effects, detect capability before initialization and provide a static or CPU fallback. Surface genuine initialization errors instead of silently showing an empty canvas.

## Accessibility and responsive behavior

- Provide semantic headings, project links, and a conventional project-list or navigation alternative; essential information must not exist only in canvas pixels.
- Make controls keyboard-operable, label sliders and buttons, show visible focus, and keep status updates understandable to assistive technology.
- Respect `prefers-reduced-motion`: disable camera drift and nonessential animation, and keep navigation usable without motion.
- Support touch and narrow screens. Reflow or simplify technical annotations rather than shrinking text until it is illegible.
- Ensure readable contrast and avoid using color as the only way to distinguish project categories or visualization modes.

## Implementation workflow

1. Establish the smallest useful scene: blueprint background, one project drawing, camera or scroll interaction, and a semantic project link.
2. Integrate with the existing portfolio structure and theme; do not rebuild unrelated sections.
3. Add project-specific drawings and transitions only after the base navigation works.
4. Add optional animation as a separate, capability-checked layer. Keep a static visual fallback.
5. Verify desktop and mobile widths, reduced motion, and keyboard-only navigation.
6. Run available repository checks. Inspect the final diff and confirm existing page interactions still work.

## Avoid

- Copying another creator's source code, assets, branding, or exact visual composition. Recreate general techniques with original project-specific drawings and styling.
- Replacing a complete portfolio with a canvas that hides or duplicates its accessible content.
- Adding a CFD solver, WebGL dependency, build system, or large asset bundle solely to create a technical-looking animation.
- Claiming numerical accuracy for illustrative flow, stress, motion, or simulation visuals.
- Rewriting existing content or interactions unrelated to the requested blueprint experience.
