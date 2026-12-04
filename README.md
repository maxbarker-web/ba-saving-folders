# Bon Appétit saving and folders prototype

Interactive browser showcase. Start on Home, save from a card or open a recipe, select multiple folders, create a folder, and explore Saved. Folder pages, rename, delete, unsave, search, filters and the signed-out / empty / first-save states are implemented with local browser state.

The profile icon on Home opens demo states: populated saves, one saved recipe with no folders, empty saves, and signed out. The restart icon restores the default.

This is a standalone demo. Sign-in is simulated and changes remain in localStorage. Counts reflect the local recipe sample. The app and source Figma file are unchanged.

## Design references
- Main saving page: https://www.figma.com/design/87CJjhSzdPoEPvaYzI6qkV/The-BA-App?node-id=27288-132838
- Saved Area / Folders: https://www.figma.com/design/87CJjhSzdPoEPvaYzI6qkV/The-BA-App?node-id=27477-276380
- Phone shell: https://maxbarker-web.github.io/ba-recipe-rating/
- Home layout was checked against the installed BA production app (8.0.0 build 63), 30 November 2026.
- Current Home hero: https://www.bonappetit.com/recipe/pasta-with-brown-butter-whole-lemon-and-parmesan

The Figma test recipe's placeholder introduction and ingredients are retained to match that design. Other recipe cards open a basic detail preview; saving works on every card. Live recipe/account services and full editorial content for the sample catalogue are outside this demo.

Serve index.html with a static server. The included browser test covers saving, folder selection and creation, rename/cancel, empty folders, delete/Undo, saved search, all results, filters, first-save flow, signed-out state, ingredient controls, persistence and responsive layout.


## Design-system mapping
`ba-tokens.css` is generated from the local BADesignSystem design_tokens.json light-theme, spacing, radius and typography primitives. `ba-components.css` ports the AppUI layout rules from XLargeCardView (16pt content inset plus 32pt title inset), RecipeCard (138pt medium / 214pt large), RecipeCarousel (16pt gutters, 12pt gaps), and SectionHeaderTitleView. Fonts are copied from the same BADesignSystem font bundle as the app. Native SwiftUI components are represented by HTML/CSS equivalents in this browser demo.

Folder covers follow folder-addition order (newest first). User folder cards and the drawer use the newest recipe. All Saved Recipes uses up to four newest saved recipes with the original count-based layouts: one full image, two stacked images, three with a full-width lead image, and four in a 2×2 grid. Removing an item reveals the next newest; removing and adding it again makes it newest. Existing browser saves migrate from the previous append-order format without resetting saved recipes.

Folders in the Saved grid and saving drawer share a newest-activity-first order. All Saved Recipes remains pinned before user folders. Creating a folder, even when empty, or adding a recipe promotes it; renames do not. The last-addition order is stored in browser state and survives reload.

A newly created empty folder appears at the top after All Saved and moves down as other folders are created or receive recipes. Previously emptied folders and old empty demo folders stay below active folders. Removing the final recipe demotes a previously populated folder.

The Saved-page New action opens the New folder name input directly and creates an empty folder. New inside the saving drawer opens the same creation sheet, then returns to the drawer with the current recipe added to the new folder.

December 2026 feedback: creation uses the Figma plus asset throughout. Folder and recipe-card action menus anchor over the tapped three-dot button in both the folder list and folder detail, clamped to stay inside the phone. Empty folders retain the 24px folder icon on the grey background.

Revised Saved hierarchy follows Figma node 34881:241961: user folders in a 151px horizontal carousel above an inline All Saved two-column recipe list with count and search. The previous Recently Saved strip and All Saved folder tile are removed from this page.

Folders launch demo now starts on Saved Recipes with no recipes or folders. A fresh browser-state namespace preserves earlier demo data. The introduction stays until explicitly dismissed (including after saving and page reloads); creating a folder replaces it with the carousel. Dismissal persists across visits. Restart resets this launch scenario. Home profile retains populated/one-save/empty/signed-out scenarios.

With zero saved recipes, Saved always shows the complete empty state. After the first recipe is saved, users with no folders see the introduction unless they previously dismissed it.
