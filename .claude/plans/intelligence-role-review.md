# Intelligence role review (10-12-26)

The Intelligence role (Gemini, 08-12 to 09-12-26, `5a348344`..`f4711d7a`) gives World News and
Overwatch access without the staff portal. I reviewed it for leaks and gaps.

## Progress

- [x] Removed the `EnsureIntelligenceAccounts` startup seed. It hashed a plaintext password for
  two named accounts and held their personal email addresses, all published with the public repo
  in `02f9f511`. `HardCodedPasswordGuardTests` now fails on any `HashPassword(..., "literal")`.
- [x] `WorldNewsDeskService.CreateDraftAsync` requires an active Admin, like the other desk
  methods (it was the only one without the check).
- [x] Admin only: the Desk, Sources, Shared PDFs and Source book pages, the story desk tab
  (budget and drafts), the Share PDF button and the World News Watched tab (the global watched
  topics). Links to these are hidden for other roles. Covered by `PageAuthorizationTests` and
  `WorldNewsDeskServiceTests`.
- [x] Checked as fine: endpoints opened to Intelligence are owner-scoped (map note media, field
  kit, detections, keyframes); the Overwatch page reads only the signed-in person's data; the
  fallback policy is still AdminOnly; the notification bell hides Admin alerts.
- [ ] Grant: change both accounts' passwords (or deactivate them) in User Management, check the
  security audit for their sign-ins, and decide whether to rewrite history to drop the password
  and emails from `02f9f511` (needs a force push).

## Open gaps (not security)

- `WebCrawler.ToWorldArticle` now admits pages from any crawled host as World News reports, named
  by host, with no language, country or state-media label.
- "Save to Sentinel" and the morning briefing link Intelligence users to Sentinel, which they
  can't open.
