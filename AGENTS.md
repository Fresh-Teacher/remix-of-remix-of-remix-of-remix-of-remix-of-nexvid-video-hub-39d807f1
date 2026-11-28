<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `add_connector` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

## Imported application

- Derive drawer destinations from the shared category registry and use the accessible Sheet overlay; this keeps VJ/translated-genre navigation aligned with catalog pages without reflowing playback.

- Keep movie and YouTube playback in the shared Vidstack component, dynamically imported behind ClientOnly; this isolates provider code from SSR and keeps the catalog lightweight.
- Mount playback only after an explicit play action, including translator deep links, and use visible loading with metadata preload; this avoids unsolicited media downloads while retaining Vidstack's autoplay-blocked play controls.
- Retain the detail cover behind both providers until playback starts; omit duplicate provider posters, disable native controls, and prevent pointer input on control-free YouTube iframes so startup overlays and embedded input cannot compete with the shared layout.
- Enable the layout's playback-toggle gesture on touch and hide its competing controls-only tap gesture; this makes a canvas tap pause/resume while leaving control buttons and double-tap gestures independent.

- Keep movie SEO and translator URL matching in the shared SEO module, using the same title/year stream matches as playback to prevent inconsistent translator claims.
- Use leaf-relative canonicals until a production domain is connected, so preview hosts are not indexed as the intended custom domain.
- Initialize each visible AdSense element once via the shared ad wrapper, only on the intended production hosts; do not auto-refresh ads or place them over playback controls.

- Keep the target TanStack bootstrap and pinned framework versions; import content routes and domain modules without replacing generated platform files.
- Preserve the imported public TMDB server functions and browser-local watchlist storage; this retains the source app’s browsing and saved-list behavior without introducing an account requirement.
- Transfer source project media into this project through Lovable Assets; project-scoped pointers cannot be shared across origins.
- Store WhatsApp request URL generation in the shared config module with a public environment override, so movie and trailer requests retain consistent title encoding.
- Cache only bounded, settled public movie-data values with TTLs; never share pending network promises across Worker requests because their I/O belongs to the originating request.
- Keep carousel state inside its own component and memoize cards/shelves, so slideshow interactions do not rerender the catalog.
- Load detail data independently of optional homepage recommendations, so a cold homepage cannot block playback controls.
- Store supplied thumbnail URLs on catalog entries using normalized title-and-year matches; share a TMDB-first image fallback hook across cards and detail covers to avoid wrong-remake matches and retry loops.
- Keep theme state in the shared ThemeProvider, with browser storage read after hydration and semantic CSS palettes; this keeps all pages synchronized without an account or hydration mismatches.
