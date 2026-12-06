# DMEvans LTD public availability monitor

Scheduled HTTPS checks for the public DMEvans website and status page, run
every 15 minutes on a standard GitHub-hosted runner. A run succeeds only
when both endpoints return HTTP 200 over HTTPS. Responses are discarded.
The workflow uses no secrets, account permissions, artifact storage or caches.

A manual run with the test failure option produces a clearly marked failure
to exercise GitHub Actions notifications without touching either website.
A subsequent normal run checks public availability again. Configure your
GitHub Actions notification preferences to receive alerts.

GitHub schedules can be delayed, and public schedules can be disabled
after 60 days without repository activity. Review the Actions run history
if scheduled runs stop arriving.
