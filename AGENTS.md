<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.
<!-- LOVABLE:END -->

- Public editorial content lives at `/blogs`; the former `/recipes` and `/journal` route families are intentionally removed to keep one canonical content destination.
- Product gallery images stay in the shared WooCommerce product data and render on each book detail page so every product uses its live catalog images.
- The root error screen is a lazily loaded module so TanStack can split error handling from the shared route shell.
