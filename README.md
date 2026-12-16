# Pi Health Sync

Pi Health Sync is a small personal script that syncs my Google Health (Fitbit Aria) and Garmin data to CSV files in my Google Drive. It runs on a Raspberry Pi in my home. It is not a public service, and it has only one user: me.

## What it does

Twice a day, Pi Health Sync:

1. Reads my own weigh-ins (weight and body fat) from my Fitbit Aria scale, using the Google Health API with **read-only** access.
2. Saves them as CSV files on the Raspberry Pi.
3. Copies those CSV files to a folder in **my own** Google Drive, so I can use them in my own spreadsheets and dashboards.

## What it does not do

- It does not write, change or delete anything in my Google Health data.
- It does not read anyone else's data.
- It does not send data to any server, company or third party. Nothing runs anywhere except my Raspberry Pi and my own Google account.
- It has no adverts, analytics or tracking.

## Google permissions requested

| Scope | Access | Why |
|---|---|---|
| `googlehealth.health_metrics_and_measurements.readonly` | Read-only | To read my weight and body fat measurements |

## Privacy

See the [Privacy Policy](https://brewj.github.io/pi-health-sync/privacy/).

## Contact

James Breward — [software@brewpse.co.uk](mailto:software@brewpse.co.uk)
