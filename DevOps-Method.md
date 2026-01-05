
# Hour Tracking in Azure DevOps

## Overview
This guide explains how to track effort hours in Azure DevOps using **Tasks**, **Completed Work**, and **Remaining Work** fields. It also covers weekly roll-ups, common patterns, and practical steps for quick updates.

## Day-to-Day Workflow

### Start of Day
- Navigate to **Boards → Backlogs** (or **Sprints**).
- Open the Task you will work on.
- Ensure **State** is set to *In Progress*.

### Log Time and Keep “Remaining Work” Honest
- Add actual time spent to **Completed Work** (e.g., `1.5h`).
- Reduce **Remaining Work** accordingly (e.g., was `6h`, now `4.5h`).
- If scope changes, adjust **Original Estimate/Effort** so leadership sees reality.

### End of Day
- Update **Completed Work** with the day’s total.
- Update **Remaining Work**.
- Add a brief comment, e.g.:  
  *“Investigated API auth, reproduced error, fixed config. 1.5h.”*

> This takes 30–60 seconds per Task and keeps rollups accurate without separate timesheet entry.

---

## Weekly Roll-Ups & Manager Visibility
Teams usually roll up time at one of these levels:
- **Per Task** → Hours show on the Task and sum to the Story/Feature via parent-child links.
- **Per Sprint/Iteration** → A Sprint query or dashboard shows total **Completed Work** by user for the current iteration.
- **Per Project** → Queries/dashboards can show your hours across all work items you touched this week.

If your team uses **Capacity** (in **Boards → Sprints → Capacity**), set your hours per day so the sprint view shows planned vs. actual.

## Common Patterns Teams Use

### Pattern A: Estimate Once, Maintain Remaining Work
- Set **Original Estimate/Effort** before starting.
- Each day: add to **Completed Work** and reduce **Remaining Work**.
- Managers track burndown by **Remaining Work**; total effort = **Completed Work + Remaining Work**.

### Pattern B: Only Track Actuals
- Skip **Original Estimate/Effort**.
- Each day: add to **Completed Work** only.
- Use sprint burndown of **Completed Work**; planning relies on historical velocity.

### Pattern C: Story Points for Scope, Hours on Tasks
- Story/Backlog Item uses **Story Points** (not hours).
- Child Tasks carry **Original Estimate**, **Remaining Work**, and **Completed Work** (hours).
- Common in Scrum: points for product scope; hours for engineering time.

## Practical How-To Steps

### Update Hours Quickly
1. Go to **Boards → Sprints → [Current Iteration] → Tasks**.
2. Open task → set:
   - **Completed Work**: `+1.0` (today’s time)
   - **Remaining Work**: update to what’s left (e.g., `3.0`)
   - **Comment**: brief note on what you did
3. Save.

### Query to See Your Own Hours This Week
- **Boards → Queries → New Query**
  - **Assigned To** = *[Your name]*
  - **Work Item Type** = *Task*
  - **Iteration Path** = *Current sprint*
- Add columns: **Completed Work**, **Remaining Work**.
- Save as *“Justin – Weekly Hours”*.

### Dashboard Tile
- **Dashboards → Edit → Add a Query Tile** with your saved query.
- Configure summary to show **sum of Completed Work**.

## New Practice: Pull Requests in Azure DevOps
Pull Requests (PRs) are new to our organization and will help improve code quality and collaboration. Our team lead, **Scott**, recommends starting simple:
- **Require one reviewer per Pull Request** for now.
- This helps us get familiar with the tool without slowing down development.
- Over time, we can increase review requirements as the team matures in PR usage.

&nbsp;

&nbsp;

&nbsp;

&nbsp;

[Home](https://github.com/jmreina-mm/jmreina-mm/wiki)
