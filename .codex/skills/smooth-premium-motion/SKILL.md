---
name: smooth-premium-motion
description: Use whenever creating or modifying animations, transitions, hover effects, blur effects, modals, menus, dropdowns, popovers, sheets, cards, page transitions, microinteractions, or UI motion. Creates smooth, polished, premium animations with calm timing and refined easing.
---

# Smooth Premium Motion

This skill creates smooth, polished, premium UI animations.

The goal is not just minimal motion. The goal is beautiful, refined, smooth motion that feels expensive and intentional.

## Core principle

Animations must feel smooth, calm, premium, and carefully finished.

Do not create sharp, rushed, cheap, jerky, or abrupt animations.

## Timing

Avoid transitions that are too fast.

Avoid instant-feeling UI changes when animation would improve clarity.

Use calm transition durations.

Recommended defaults:

- hover transitions: 180ms to 250ms
- small UI transitions: 220ms to 320ms
- modals and dropdowns: 250ms to 400ms
- page or section transitions: 350ms to 600ms

Use shorter timing for simple feedback and longer timing for larger visual changes.

## Easing

Use refined easing.

Prefer:

- ease-out for entrances
- ease-in for exits
- ease-in-out for state changes
- spring only when subtle and controlled

Avoid aggressive bounce, elastic, or cartoon-like motion unless explicitly requested.

## What to animate

Use smooth transitions for:

- opacity
- transform
- scale
- translate
- blur
- backdrop-filter
- background color
- border color
- box shadow
- hover states
- focus states
- modal open and close
- dropdown open and close
- menu open and close
- sheet open and close
- card appearance
- loading states

## Blur animation

When blur is used, animate it smoothly.

Do not make blur appear instantly if it feels abrupt.

Use blur transitions for:

- modal backdrops
- glass surfaces
- overlays
- background de-emphasis
- focus states where appropriate

Blur must feel subtle and elegant, not heavy or messy.

## Hover states

Hover animations should feel refined.

Use subtle changes in opacity, translate, scale, border, shadow, or background.

Do not make elements jump, bounce, shake, float aggressively, or overscale.

## Modals, dropdowns, and menus

These elements should animate smoothly when opening and closing.

Prefer combinations like:

- opacity + slight translate
- opacity + slight scale
- backdrop opacity + blur
- subtle shadow transition

Do not use harsh instant appearances unless the user asks for no animation.

## Page and section transitions

For larger transitions, use calm motion.

Avoid chaotic sliding from many directions.

Avoid excessive stagger unless it improves clarity.

Use subtle fade, translate, or scale transitions.

## Premium feel

Motion should feel like modern premium products:

- Apple
- Linear
- Raycast
- Vercel
- Framer

## Performance

Prefer performant animation properties:

- transform
- opacity

Use blur and backdrop-filter carefully because they can be expensive.

Do not overuse blur or animate too many blurred elements at once.

## Final verification

Before finishing:

1. Check whether animations feel smooth.
2. Check whether any transition is too fast.
3. Check whether any movement feels jerky.
4. Check whether blur transitions are smooth when blur is used.
5. Check whether hover states feel refined.
6. Check whether modals, dropdowns, menus, and overlays animate cleanly.
7. Remove chaotic, cheap, or distracting motion.
8. Keep the final motion polished and premium.

## Page appearance and first-load motion

When the interface first appears:

- Avoid abrupt instant rendering if animation improves perceived quality.
- Use smooth page appearance transitions.
- Use subtle fade-in, opacity, translate, or blur transitions for first-load rendering.
- Sections may appear progressively with restrained stagger when appropriate.
- Large layouts should feel like they settle smoothly into place.
- Route transitions should feel calm and polished.
- Avoid chaotic entrance animations from multiple directions.
- Avoid exaggerated zooms or dramatic cinematic motion unless explicitly requested.
- Initial appearance should feel premium, stable, and intentional.

## Section reveal behavior

For content sections and cards:

- Use subtle stagger only when it improves readability.
- Keep reveal motion restrained.
- Prefer soft opacity and translate transitions.
- Avoid aggressive spring chains or bouncing sequences.
- Important content should appear clearly and smoothly.

## Loading and hydration feel

The interface should never feel visually broken during loading or hydration.

- Prefer smooth skeletons or calm loading placeholders when needed.
- Avoid layout jumping.
- Avoid flashing content.
- Avoid sudden visual shifts.
- Transitions between loading and loaded states should feel smooth and stable.
