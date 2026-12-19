# RA Sales Board – Project Folder

Lead tracking and performance dashboard for a stock market Research Analyst (RA) business.

## Files
- `source/sales-dashboard.html` – full source code of the dashboard (single file)
- `artifact-link.txt` – link to the live dashboard on Claude
- `README.md` – this guide

## Who sees what
| Role | Access |
|------|--------|
| Manager (owner / editor) | Master Dashboard, all employees' leads, leaderboard; can edit or delete any lead |
| Employee (Contributor) | Only their own leads, own dashboard; cannot see other employees' leads or client details |

Privacy is enforced by the database rules (path `leads/{self}`), not just by the page.

## Tabs
1. **Add Lead** – client, phone, capital available, segment, start date, fee, stage, follow-up, remark
2. **Leads** – first column is the Date of last update; stage, start date and remark are editable
3. **Dashboard** – KPI cards, funnel, capital by segment, leads vs won, fee by employee, leaderboard (manager only)

## Setup
1. Open the live link and press **Share**.
2. Invite each employee by email as **Contributor** (not Editor).
3. Each employee types their name once at the top on first visit.

## Customising
- Employee drop-down (manager's Add Lead form): edit `const EMPS=[...]` in the HTML
- Segments: edit `const SEG=[...]`
- Stages: edit `const STAGES=[...]`

## Notes
- The page uses Claude's shared storage, so the HTML file works only when opened as the Claude artifact, not as a standalone file in a browser.
- Demo leads (ids `demo01`–`demo20`, under demo employees) are visible to the manager only and can be deleted.
- Each employee's leads are stored in one record, which holds several hundred leads.
