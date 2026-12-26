## Jira ScriptRunner listener
### In Jira, go to Apps → ScriptRunner → Script Listeners → Create Listener.

Configure it as follows:
- Name: Real-time Program Reporting
- Events: Issue Created and Issue Updated
- Project scope: your TPR project
- Run as: ScriptRunner Add-on User, if available and authorized
- Condition: leave blank initially
### Groovy Script

/*
 * Real-time Program Reporting Demo
 * ScriptRunner for Jira Cloud
 *
 * Scope: TPR
 * Included issues: label = program-demo
 * Dashboard issue: TPR-1 (replace with your actual key)
 */

final String PROJECT_KEY = "TPR"
final String PROGRAM_LABEL = "program-demo"
final String DASHBOARD_KEY = "TPR-1"

// Only process events from the configured project.
if (issue?.fields?.project?.key != PROJECT_KEY) {
    return
}

// Do not recalculate when the dashboard issue itself is updated.
if (issue.key == DASHBOARD_KEY) {
    return
}

def baseJql = "project = ${PROJECT_KEY} AND labels = ${PROGRAM_LABEL}"

def total = Issues.count(baseJql)

def completed = Issues.count(
    "${baseJql} AND statusCategory = Done"
)

def inProgress = Issues.count(
    "${baseJql} AND statusCategory = 'In Progress'"
)

def toDo = Issues.count(
    "${baseJql} AND statusCategory = 'To Do'"
)

def overdue = Issues.count(
    "${baseJql} AND dueDate < now() AND statusCategory != Done"
)

def blocked = Issues.count(
    "${baseJql} AND labels = blocked AND statusCategory != Done"
)

def completion = total > 0
    ? Math.round((completed * 100.0 / total) * 100) / 100.0
    : 0.0

def refreshedAt = new Date().format(
    "yyyy-MM-dd HH:mm:ss 'UTC'",
    TimeZone.getTimeZone("UTC")
)

// Update the dashboard issue.
def dashboard = Issues.getByKey(DASHBOARD_KEY)

dashboard.update {
    setCustomFieldValue("Program Total", total as Double)
    setCustomFieldValue("Program Completed", completed as Double)
    setCustomFieldValue("Program In Progress", inProgress as Double)
    setCustomFieldValue("Program To Do", toDo as Double)
    setCustomFieldValue("Program Overdue", overdue as Double)
    setCustomFieldValue("Program Blocked", blocked as Double)
    setCustomFieldValue("Program Completion", completion)
    setCustomFieldValue("Program Last Refreshed", refreshedAt)
}

logger.info(
    "Program dashboard refreshed: total=${total}, " +
    "completed=${completed}, inProgress=${inProgress}, " +
    "overdue=${overdue}, blocked=${blocked}, " +
    "completion=${completion}%"
)

This uses HAPI's Issues.count() and issue update methods, which are documented for ScriptRunner Jira Cloud. 
docs.adaptavist.com+1


### Before enabling the listener:
- Replace TPR-1 with your dashboard issue key.
- Confirm the custom field names match exactly.
- Ensure the listener's execution user can browse the project and edit the dashboard issue.
- Add the blocked label to any work item you want counted as blocked.
- Check your Jira workflow's actual status categories. If your workflow uses different categories, adjust the JQL.
The listener recalculates the counts after an issue event.
