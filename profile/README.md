## The Big Wide Vision

Big Wide is a new, simpler, and more open approach to social media: everything Facebook, X, Instagram, and Reddit offer, without a platform in the middle.

1. **Interchangeable clients with full social media features.** Posting, commenting, following, profiles, group discussions, photos, video, and podcasts all work in any client that implements the open standards. Big Wide extends existing standards to add capabilities they have lacked so far.

2. **Your domain is your identity.** You are `@you.example.com`, not an account on someone else's service. To host your own Personal Upload Server (PUPS), all you need is basic PHP web hosting or a free Cloudflare account. Apps publish to your domain, and you sign in to other sites as your domain.

3. **From one person to professional publishers.** The same formats work for a personal blog and a newsroom, and any plain RSS feed already works in every client. Publishers and their CMS can add features such as comments one at a time, and readers that don't support them yet still show the feed as before. PUPS is one way to publish, not a requirement.

4. **No centralization, no relays, no gatekeepers.** There is no central server, no registration and no company that can shut you out. All it relies on is DNS and HTTP. It is as free as the web because it runs on the same infrastructure.



## Technology in brief

- **Feeds are the core.** Every post, comment and profile lives in a feed on its author's domain, distributed as JSON Feed or RSS. Post bodies use **Feed HTML**, a subset of HTML that looks the same in every reader, or Markdown. Archives keep every item at a permanent address.
- **Comments are posts too.** You comment by publishing the comment in a feed on your own server and sending a **Webmention** to the post. The target checks it and republishes it in its comment feed, after optional moderation. Mentions such as `@tim.example.com` and replies notify their target the same way, and arrive in a private inbox feed, managed by PUPS's built-in Webmention server.
- **PUPS** lets any app write files to your domain using standard OAuth. It keeps your feeds, pages and profile, and has a built-in **WebSub** hub, so readers get new posts in real time without polling.
- **Feed extensions** add what the formats lack: replies, comment counts and Markdown from the RSS source namespace; Podcasting 2.0 for JSON Feed; actions (buttons, polls, moderation) right in the reader; identity tokens for acting as your domain on other servers; and fallback HTML, so older readers still show something useful.
