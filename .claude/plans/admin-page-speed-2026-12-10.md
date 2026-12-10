# Admin page speed audit (10-12-26)

Grant: "audit the admin pages and fix them based on best protocols recommended", after asking
whether SQLite's synchronous queries limit responsiveness. SQLite has no async I/O and
Microsoft.Data.Sqlite's async methods run synchronously, so a slow query on a page blocks that
page's circuit. Recommendation kept: stay on SQLite; do less work per page; offload genuinely heavy
work (Task.Run + IDbContextFactory, as World News already does).

## Found

- 83 admin pages used `@rendermode InteractiveServer` with prerendering on: every page ran
  OnInitializedAsync twice per visit (the HTTP response waited for the first pass; the circuit
  then redrew the loading state and loaded everything again).
- NotificationBell (6 alert loads) prerendered on every enhanced navigation; the browser keeps the
  live bell, so that output was thrown away each time.
- Sentinel: mentions, backlinks and row mentions read every page's full content; My Work also read
  every database with all ~5,000 rows (their page bodies included) on every Sentinel load.
- No record of slow queries anywhere.

## Done

- [x] `AdminRenderMode.Interactive` (no prerender) on all 88 interactive admin pages and the bell.
      Public pages (booking, unsubscribe, client portal, /watch) keep prerendering.
- [x] Sentinel scans pre-filter in SQL with necessary-condition LIKE patterns (results unchanged);
      My Work loads only databases with a Person property and only the row fields it reads.
- [x] `SlowQueryInterceptor`: warning for any command >= 500 ms (reader time included), SQL shape
      only, once per shape per 10 minutes, so /admin/logs shows where to look next.
- [x] Tests: `AdminPageSpeedTests`, existing Sentinel scan tests (29) pass.

## Next (data-driven)

- [ ] After deploy, read "Slow database query" warnings in /admin/logs for a few days and fix the
      top offenders (Home's MissionControl snapshot and loose ends are the first suspects).
