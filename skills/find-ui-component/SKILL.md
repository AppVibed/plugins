---
name: find-ui-component
description: Find a ready React + Tailwind component on AppVibed and add it to the project. Use when the user asks for an AppVibed component, or asks to look for an existing component (hero, pricing table, kanban, navbar, form, 3D piece) to install instead of writing it.
---

# Find a UI component

1. Check that the project uses React and Tailwind CSS. If it does not, say so before going further.
2. Call `search_components` with what the piece should do. Set `access` to `free` unless the user has Components Pro.
3. Show the two or three closest matches with their page links and let the user choose, unless they asked you to pick.
4. Call `get_component` for the chosen one. Read the code before adding it.
5. Add it with the returned `npx shadcn@latest add` command, or paste the code into the components folder.
6. The components need shadcn theme variables and a `cn()` helper at `@/lib/utils`. Add them if they are missing.
7. Replace the sample text and data with the user's own, then run the project's type check or build.

If nothing fits, say so and write the component yourself.
