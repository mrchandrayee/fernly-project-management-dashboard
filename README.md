# Fernly — Project Management Dashboard

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://mrchandrayee.github.io/fernly-project-management-dashboard/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org) [![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

A responsive browser-based recreation of the project management dashboard shown in the supplied 30-second screen recording.

## Included pages
- Dashboard: project totals, project analytics bars, reminders, project list, team collaboration, project progress donut and time tracker
- Tasks: four-column kanban board (To do, In progress, In review, Done), filters and drag/drop between stages
- Calendar: October 2026 month view, event labels and agenda
- Analytics: tasks completed, hours tracked, on-time delivery, cycle time, throughput chart and time by project
- Team: department filters, member cards, workload indicators and profile side drawer
- Settings: Profile / Notifications / Appearance navigation; accent choices (Forest, Ocean, Plum, Ember) and Sunday/Monday week start
- Help

## Interactions
- Add projects from the Dashboard.
- Drag task cards between kanban stages.
- Start, pause and stop the Time Tracker.
- Filter Team by department and open member profiles.
- Change accent color; the entire interface re-tints.
- Switch week-start preference.
- Export project list as CSV.
- Search projects and people; Cmd/Ctrl + K focuses search.

## Run
No framework, dependencies, or build step required. Extract the ZIP and open `index.html` in a modern browser.

Or run:
```bash
python3 -m http.server 8000
```
Then open http://localhost:8000.

## Source fidelity
The video shows a product branded **Fernly** (logo text may be small), with a Project Management Dashboard. The visible pages and labels have been recreated from the recording: Dashboard, Tasks, Calendar, Analytics, Team, Settings; the dashboard totals and sample data; task stages; calendar events; analytics metrics; team member cards; and the Appearance options Forest, Ocean, Plum, Ember plus Sunday/Monday week start. The video does not show the original source-code editor or repository. This is therefore a complete functional UI reconstruction based on visible screens, not an extraction of unseen original source files. The displayed people, project records and metrics are sample demo data.

## 👨‍💻 Author

**mrchandrayee** · [GitHub](https://github.com/mrchandrayee)

## 📄 License

[MIT License](./LICENSE)
