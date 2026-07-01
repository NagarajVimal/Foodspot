# Anand Mess — Restaurant Landing Page

Module 1 frontend for the Anand Mess Java Full Stack project. This is the
React landing page only; Spring Boot + MySQL backend integration comes in a
later module.

## Tech Stack

- React 18 (Vite)
- Framer Motion — scroll & hover animations
- React Icons — all iconography
- React Router — wired in for future multi-page growth (menu page, order
  tracking, etc.)

## Getting Started

```bash
npm install
npm run dev
```

Open the URL Vite prints (usually `http://localhost:5173`).

To build for production:

```bash
npm run build
npm run preview
```

## Project Structure

```
src/
  components/      One file pair (.jsx + .css) per section
  pages/
    Home.jsx        Assembles all sections into the landing page
  styles/
    index.css       Design tokens (colors, fonts, shadows, spacing) + base styles
  App.jsx           Router shell: Navbar + routed page + Footer
  main.jsx          React entry point
```

## A Note on Placeholder Images

All images currently point to real Unsplash photo URLs. They will load
normally once you run this on your own machine or deploy it — Unsplash is
publicly reachable from any standard browser or dev server.

## Design Notes

- All colors and spacing are CSS variables defined once in
  `src/styles/index.css` — change a token there and it propagates everywhere.
- The `LeafDivider` component is a reusable signature SVG (a soft banana-leaf
  edge) used between sections instead of a plain straight line, nodding to
  the banana-leaf dining tradition the "mess" concept comes from.
- Images currently point to Unsplash URLs as placeholders. Swap the `src`
  values in each component (`Hero.jsx`, `SpecialFoods.jsx`, `About.jsx`,
  `Gallery.jsx`, `Testimonials.jsx`) for your own restaurant photography
  before going live.
- The contact form in `Contact.jsx` currently fakes a submit with a
  `setTimeout`. The comment in that file marks exactly where to wire in a
  real `POST /api/contact` call to your Spring Boot backend.
- The Google Map in `Contact.jsx` is a placeholder block — replace it with a
  real `<iframe>` embed once you have your business listed on Google Maps.

## Next Steps (Future Modules)

1. Replace placeholder images with real photography.
2. Connect the contact form, "Order Now," and "Add to Order" actions to
   Spring Boot REST endpoints.
3. Add `/menu`, `/order`, and `/login` routes using the React Router setup
   already in `App.jsx`.
4. Add real customer review data and ratings from MySQL instead of the
   hardcoded array in `Testimonials.jsx`.
