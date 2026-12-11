# Evergreen Nursery – Planting Sessions

- **Course:** SDC260 Web Interface Design, ECPI University
- **Assignment:** 4.4 Guided Practice – Planting Sessions
- **Developer:** Carrnell Baskerville
- **Live site:** https://carrnellb.github.io/SDC260-4.4-Planting-Sessions/

## What it does
An online plant storefront for the fictional Evergreen Nursery. Visitors browse indoor and outdoor plants, add them to a slide-out shopping cart, change quantities with + and − buttons, and check out with a purchase confirmation.

The cart is saved in the browser's **sessionStorage** under the key `plantCart`, so it stays after a page refresh and clears when the tab is closed.

## Skills shown
- Linking external CSS and JavaScript files
- Building page content from a JavaScript array (DOM manipulation)
- Event handling with one delegated click listener
- Saving and reading JSON data with `sessionStorage`
- Testing stored data in the browser Console

## Files
| File | Purpose |
|---|---|
| `index.html` | Page structure (renamed from the starter HTML for GitHub Pages) |
| `GP_Planting-Sessions_StarterFile.css` | Provided nursery theme (unchanged) |
| `GP_Planting-Sessions_StarterFile.js` | Plant data, cart logic and sessionStorage (Steps 2–11) |
| `images/` | Plant photos; Golden Pothos, Fiddle Leaf Fig and Lavender were added for Step 2 |

## Test it
1. Open the live site and add a few plants.
2. Open DevTools (F12) > Console and type `sessionStorage`.
3. Refresh the page: the cart and the `plantCart` data are still there.
