# Automation-of-JIRA-Confluence-reporting

## ScriptRunner Real-Time Program Reporting

This project demonstrates event-driven program reporting using ScriptRunner for Jira Cloud and Confluence Cloud.

The solution automates program-level reporting by recalculating delivery metrics when Jira work items are created or updated.

#### Business Problem

Program managers often spend significant time manually consolidating project status, overdue activities, blockers, and delivery progress for leadership reporting.

This solution demonstrates how ScriptRunner can automate these reporting activities and improve stakeholder visibility.

#### Architecture

Jira work items capture program delivery activities.

ScriptRunner listeners respond to issue creation and updates.

Groovy scripts use ScriptRunner HAPI and JQL to calculate program metrics.

A dedicated Jira dashboard issue stores the latest metrics.

Confluence displays the Jira dashboard through the Jira Issues macro.

A scheduled reconciliation job periodically recalculates the metrics.

#### Reporting Metrics

Total work items

Completed work items

In-progress work items

To-do work items

Overdue work items

Blocked work items

Overall completion percentage

Last refreshed timestamp

#### Technologies

Jira Cloud

Confluence Cloud

ScriptRunner for Jira Cloud

ScriptRunner for Confluence Cloud

Groovy

ScriptRunner HAPI

JQL

#### Business Benefits

Reduced manual status-reporting effort

Improved delivery transparency

Faster identification of overdue activities and blockers

More consistent program reporting

Better leadership visibility



Jira listener execution is event-driven but not guaranteed to be instantaneous. The Confluence Jira macro displays the Jira source data when the page is refreshed. A scheduled reconciliation job provides an additional consistency check.

The solution should be enhanced with pagination-aware reporting, error handling, monitoring, permissions validation, and a controlled deployment process before production use.

#### Screenshots
<img width="2672" height="1840" alt="image" src="https://github.com/user-attachments/assets/409175e0-712a-4b6f-8528-0dd29719ed0e" />
<img width="2936" height="2836" alt="image" src="https://github.com/user-attachments/assets/6af8268c-bc24-47cd-89b7-74102eec84b6" />
<img width="1412" height="1046" alt="image" src="https://github.com/user-attachments/assets/f623fdf8-89a1-4e52-9e2f-e5bcae4b0c9e" />
