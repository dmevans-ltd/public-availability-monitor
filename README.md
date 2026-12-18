# DMEvans public availability monitor

[![Public availability workflow](https://github.com/dmevans-ltd/public-availability-monitor/actions/workflows/availability.yml/badge.svg)](https://github.com/dmevans-ltd/public-availability-monitor/actions/workflows/availability.yml)

An independent check for the [DMEvans website](https://dmevans.dev/) and [status page](https://status.dmevans.dev/). GitHub Actions schedules a check every 15 minutes. Both endpoints must return HTTP 200 over HTTPS for the run to pass.

## Read a result

Open [Actions → Public availability](https://github.com/dmevans-ltd/public-availability-monitor/actions/workflows/availability.yml) and select the latest scheduled run. The **Check public HTTPS endpoints** step shows a pass or failure for each site. If results stop arriving, check the workflow schedule and repository activity.

A passing result confirms the public HTTPS response. Signed-in features and inbox delivery are outside the check’s scope.

## Check notifications

1. In **Actions → Public availability**, select **Run workflow** and enable the test failure option.
2. Confirm the run failed in **Test notifications** and check that your configured GitHub notification route delivered it. This marked failure exercises notifications without requesting either website.
3. Run again with the option disabled to check both sites normally.

The workflow uses a standard GitHub-hosted runner and discards response bodies. It uses no secrets, write permissions, uploaded artifacts, or caches. See [the workflow source](.github/workflows/availability.yml) for the exact schedule, endpoints and timeouts.
