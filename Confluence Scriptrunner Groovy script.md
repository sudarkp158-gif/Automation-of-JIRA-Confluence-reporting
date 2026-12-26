## Create the Confluence dashboard page
You have two options. For the first working demo, I'd use the standard Jira Issues macro because it avoids building a second integration.
1. Open Confluence and create a page called Program Delivery Dashboard.
2. Insert the Jira Issues macro.
3. Configure it to display the Jira dashboard issue TPR-1.
4. Choose the columns you want to show, including issue key, summary, status, and any available reporting fields.
5. Publish the page.
The Jira issue remains the source of truth. When the listener updates it, the Confluence macro will show the updated Jira data when the page is refreshed.

### Optional: Create the Confluence page using ScriptRunner
In Confluence, go to Apps → ScriptRunner → Script Console.

Use this script to create a reporting page containing a Jira issue macro. Change the space key and dashboard issue key first.

/*
 * Program Reporting Dashboard
 * ScriptRunner for Confluence Cloud
 *
 * Change the space key and Jira issue key.
 */

final String SPACE_KEY = "DEMO"
final String PAGE_TITLE = "Program Delivery Dashboard"
final String JIRA_ISSUE_KEY = "TPR-1"

def page = Pages.create(SPACE_KEY, PAGE_TITLE)

def pageBody = """
<h2>Program Delivery Dashboard</h2>

<p>
This dashboard provides a consolidated view of program delivery
status, progress, overdue work items and blockers.
</p>

<h2>Live Jira Reporting</h2>

<ac:structured-macro ac:name="jira">
<ac:parameter ac:name="key">${JIRA_ISSUE_KEY}</ac:parameter>
</ac:structured-macro>

<p>
Source: Jira project ${JIRA_ISSUE_KEY}
</p>
"""

page.update {
    body = pageBody
}
## This uses Confluence Cloud's HAPI page creation and update approach. Cloud scripts interact with Confluence through REST-backed APIs rather than Data Center's internal Java APIs. 
ScriptRunner+2


The Jira macro's rendering and available columns can vary with your Confluence setup. If the macro doesn't render as expected, create it through the Confluence editor and configure its Jira issue source there.
5. Add a reconciliation script
An event listener is useful, but production reporting should also have a way to recover from missed events.

### Create a scheduled job in Jira ScriptRunner:

Apps → ScriptRunner → Jobs → Create Job

Use the same calculation logic as the listener. For a simple demo, you can reuse the listener code after removing the event-specific checks:
- Remove the check that reads issue.fields.project.key.
- Remove the check for issue.key == DASHBOARD_KEY.
- Keep the JQL counts and dashboard update.
- Configure a schedule supported by your ScriptRunner Cloud subscription.
This makes the scheduled job a reconciliation mechanism rather than your primary update mechanism.
return "Created Confluence reporting page: ${PAGE_TITLE}"

