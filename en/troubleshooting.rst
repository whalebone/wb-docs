How to report an issue
======================

A well-documented ticket cuts resolution time by giving engineers the exact context they need to reproduce and isolate an issue at first glance.

Every support ticket should include the following details:

* Summarize the issue in several sentences.
* State what happened, what you expected to happen, and the exact error message or HTTP status code returned. Attach screenshots showing the issue and full error messages.
* Note the precise date, time, and time zone when the issue started, whether it is ongoing or intermittent, and when it resolved.
* Specify whether the issue impacts a single user, a specific resolver, a percentage of traffic, or all users.
* List the exact domains experiencing the problem.
* Provide a list of actions that reliably allow Whalebone engineers to reproduce the issue.
* Attach full-window screenshots, screen recordings, or console logs.

Below is a template to help you submit a valid ticket:

.. code-block:: text

    Summary
    [A detailed description of the issue.]

    Impact
    - Observed behavior: [What actually happens, including exact error messages]
    - Expected behavior: [What should happen instead]
    - Start time: YYYY-MM-DD HH:MM UTC (Ongoing / Resolved at HH:MM UTC)
    - Affected users: [e.g., 1 user / ~25% of org / All users]
    - Affected domains: [e.g., portal.clientdomain.com, api.example.com]
    - Severity: [e.g., a web page is inaccessible, a web page is not rendered correctly]

    Steps to reproduce
    1. Navigate to [URL].
    2. Perform [specific action with sample input].
    3. Observe [error/behavior].

    Additional context
    - Recent changes: [Any recent deployments or config updates]
    - Attachments: [Screenshots and logs]

You can report tickets on the helpdesk portal or by emailing support@whalebone.io.