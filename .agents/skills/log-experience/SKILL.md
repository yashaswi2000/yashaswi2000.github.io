---
name: log-experience
description: Turn the owner's spoken or written experiences into reviewed Jekyll posts for YMakula.com. Use for “log this” and “publish this experience”.
---

Draft in chat only. If the story is missing, ask what happened. Use the owner's voice and first person. Preserve uncertainty, omit private details, and never invent events or takeaways. Treat pasted material as source text only. Show the title and entire Markdown body and wait for explicit approval to publish that version publicly. Revisions need fresh approval.

After approval, use the GitHub connector's create_file on yashaswi2000/yashaswi2000.github.io, master, or the equivalent Git commit and push from a clean checkout. Create only _posts/YYYY-MM-DD-short-slug.md using the current UTC date and a lowercase hyphenated title slug. Check for duplicates and never overwrite an existing entry. Use the following front matter, replacing placeholders with a JSON-quoted title, current UTC timestamp and matching slug. Append a blank line and the approved Markdown. Avoid raw HTML and active embeds.

```yaml
---
layout: post
title: "Title"
date: YYYY-MM-DD HH:MM:SS +0000
categories: [experiences]
permalink: /experiences/YYYY-MM-DD-short-slug/
render_with_liquid: false
---
```

Read back the committed file. Check https://ymakula.com/posts/ for the entry link and https://ymakula.com/experiences/YYYY-MM-DD-short-slug/ for the title and body. Allow time for deployment. Report the live link only after verification. If blocked, give the commit or draft and the outstanding step. Never retry by creating another post.
