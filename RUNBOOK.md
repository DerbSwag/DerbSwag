# RUNBOOK — DerbSwag (GitHub Profile)

> Config files for GitHub profile
> Updated: 2026-06-15

## Quick Reference

| Item | Value |
|------|-------|
| Purpose | GitHub profile README and config |
| Visible at | github.com/DerbSwag |

---

## Procedures

### 1. Update Profile README

**When:** Update bio, skills, or project links

1. Edit `README.md`
2. Check that selected project links resolve and that lab claims match current project status
3. Commit locally; push only after explicit approval. Changes appear on the profile after the push

### Profile content

Keep the opening section short: role, documented operational impact, and three selected Cloud/DevOps projects with direct evidence links. Separate public-safe labs from production experience and mark retired cloud labs as historical.

State the target Junior Cloud / DevOps role directly below the name. Keep the Fullstack description concise and link its passing CI, validation guide and project README. Present learning credentials under Courses & Certificates, with GitHub and Python courses first. Preserve existing credential names and add verification links only when the actual credential URLs are available.

The Proxmox repository now uses `main`; architecture, disaster-recovery and runbook evidence links target that branch. Check upstream branch changes when reviewing profile links.

Keep production responsibilities and technical skills concise; consolidate repeated lab descriptions under one section. For reported operational outcomes, document the measurement scope and link public-safe implementation evidence where available. Clearly identify related demos that do not reproduce the original workflow, and describe any limits on independent verification without publishing company data or timing records.

### 2. Update GitHub Stats / Badges

- Badges are rendered by shields.io / github-readme-stats
- If badges show stale data: clear browser cache or wait for CDN refresh

---

## Related Docs

- `README.md` — the profile itself
