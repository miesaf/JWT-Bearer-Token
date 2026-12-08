# Status

- Moved from Laravel 6 to **Laravel 13.44** on 2026-11-27 (PR #11): `tymon/jwt-auth` → `php-open-source-saver/jwt-auth`
  2.10 (maintained fork, same config keys); `laravel/ui` 4.6 is in `require` (`Auth::routes()` needs it); front end
  Vite 8 + Bootstrap 5.3 + Vue 3.5. API routes unchanged (`/api/auth/*`, `/api/user`, `/api/iamadmin`,
  `/api/iamuser`).
- **Lesson:** during that work the copied Laravel 13 skeleton overwrote `.git/config` (repaired). When copying a
  skeleton into a repo, always exclude `.git`.
- 0 open alerts on 2026-11-28. Dependabot status across all of the owner's repos is kept in `miesaf/dimensikini-laravel`, `.claude/memories/github-repos.md`.
