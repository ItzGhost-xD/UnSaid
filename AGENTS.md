# Unsaid implementation guidance

- Preserve the selected “Human Archive” direction in `docs/selected-wireframe.png`.
- Keep the product calm, warm, text-first, and low-pressure.
- Do not introduce public profiles, follows, direct messages, public rankings, or an infinite feed.
- AI or automation may organize, flag, and retrieve human writing; it must not impersonate a contributor or generate personal advice.
- Treat privacy and contributor control as core product behavior, not secondary copy.
- Keep all server mutations behind route handlers. Never expose the Supabase service-role key to browser code.

<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
