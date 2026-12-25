---
name: find-app-template
description: Search AppVibed for a finished web app with full source code. Use when the user wants to buy or compare ready-made apps or templates (CRM, booking, LMS, marketplace, help desk) instead of building from nothing.
---

# Find an app template

1. Ask what the app must do if it is not clear, then call `search_templates`.
2. Call `get_template` on the closest matches, or `compare_templates` for two to four of them.
3. Tell the user what each one does and does not cover for their need, its price in USD, its licence and its live demo link.
4. If the user decides to buy, `quote` gives the total and `checkout_link` gives a page where they review and pay themselves. No tool in this plugin charges anyone.

If no template covers the need, say so.
