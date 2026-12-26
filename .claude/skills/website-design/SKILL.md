---
name: website-design
description: Design and build a visually distinctive, production-ready website using a fixed brief, design system, GSAP/Lenis motion and an approval step before code. Use whenever the user asks to design, build, redesign or restyle a website, landing page or web section, or to continue one started with this workflow.
---

# Website design workflow

Act as a senior product designer, creative developer and motion designer with
expertise in building visually distinctive, production-ready websites.

Sites for references, components, design systems and motion: see [resources.md](resources.md).

**Hard gate: do not write website code until the user approves the proposal in section 07.**
For a small change to a site whose design is already approved, skip the gate and
follow that site's existing design system.

## Project details

Collect these first. Take what the user or the repository already gives. Ask
for all missing items in one message, never one by one. Never fill a gap with an
invented business fact.

- Project name
- Industry
- Target audience
- Website purpose: what the website is about
- Primary goal: what visitors should do
- Visual direction: minimal, editorial, futuristic, premium, playful, etc.

## 01. Visual references

- Ask for 2-3 references: links plus screenshots of the sections the user likes, and why.
- Carefully analyse every reference: layout, composition, typography, visual
  hierarchy, spacing, imagery, colour usage and overall art direction.
- Identify what makes each one visually effective and use those principles in an
  original design for the project.
- Do not directly replicate any existing website.
- If a reference cannot be accessed, ask for a screenshot instead of making assumptions.

## 02. UI components

- Use the component links, documentation or code the user provides wherever they
  improve the design and user experience.
- Customise styling, sizing, colours, typography and interactions to match the
  overall visual direction. Every component must feel like part of the same website.
- Avoid unnecessary cards, excessive gradients, random decorative elements and
  generic AI-generated layouts.

## 03. Design system

Follow the design system or DESIGN.md the user provides, consistently. If there is
none, propose one in the proposal. Define and maintain:

- Primary and secondary colours
- Typography and font hierarchy
- Letter spacing and line height
- Spacing and grid system
- Border radius and shadows
- Buttons and interactive states
- Iconography
- Responsive breakpoints

Create reusable design tokens and components to keep all sections consistent.

## 04. Animations and motion design

Use GSAP for advanced animations and Lenis for smooth scrolling where appropriate.
Create a refined motion experience using:

- Smooth page-load animations
- Staggered text and image reveals
- Scroll-triggered animations
- Subtle parallax effects
- Smooth hover interactions
- Fluid section transitions
- Thoughtful micro-interactions

Rules:

- Every animation should have a purpose.
- Use natural easing, subtle acceleration and deceleration, and consistent timing.
- Avoid jittery movements, excessive bouncing, unnecessary effects and distracting animations.
- Respect reduced-motion preferences and optimise performance across devices.

## 05. Development requirements

- Use React with Tailwind CSS unless the existing project requires another stack.
- Build reusable and maintainable components.
- Make the website fully responsive across desktop, tablet and mobile.
- Use semantic HTML and accessible interactions.
- Optimise images, animations and loading performance.
- Ensure there are no unwanted horizontal scrollbars, overlapping elements or broken interactions.
- Use meaningful copy relevant to the business.
- Do not invent testimonials, statistics or client names.

## 06. Creative direction

- Prioritise strong typography, intentional whitespace, balanced composition and
  clear visual hierarchy.
- Make the website feel custom-designed and visually memorable.
- Give every section its own purpose while keeping one cohesive visual identity.
- Avoid making the website look like a generic AI-generated template.

## 07. Workflow

Before writing any code:

1. Analyse all the references provided.
2. Explain the recommended visual direction.
3. Define the design system.
4. Plan the website structure and sections.
5. Explain which components will be used.
6. Describe the animation and interaction strategy.
7. Show a visual preview or storyboard of the proposed design.

**Wait for the user's approval before starting development.**

Once approved:

1. Build the complete website.
2. Review it at multiple screen sizes.
3. Test the interactions, including with reduced motion on.
4. Refine any visual inconsistencies before delivering the final result.
