---
title: Pi Health Sync — Privacy Policy
permalink: /privacy/
---

# Privacy Policy — Pi Health Sync

**Last updated:** 15 December 2026

Pi Health Sync is a personal script, written and run by James Breward on a Raspberry Pi at home. Its only user is its author. This policy explains how it handles Google user data.

## Data it accesses

With the owner's consent, given through Google's sign-in screen, Pi Health Sync reads this data:

- **Weight and body-fat measurements** from the owner's Fitbit Aria scale, through the Google Health API scope `googlehealth.health_metrics_and_measurements.readonly`.

That access is **read-only**. Pi Health Sync never creates, changes or deletes health data.

## How the data is used

The measurements are used for one purpose only: to save them as CSV files so the owner can keep a personal record of their own weight and body fat over time.

## Where the data is stored

- **On the Raspberry Pi:** the CSV files, plus the OAuth access and refresh tokens. The tokens are kept in a local folder that only the owner can read, and they are never published or shared.
- **In the owner's own Google Drive:** a separate tool (rclone), with its own authorisation, copies the CSV files to a folder in the owner's Drive. Pi Health Sync does not ask for Google Drive access itself.

There is no external server, database or cloud service other than the owner's own Google account.

## Sharing

Google user data is **not shared, sold, rented or transferred** to anyone. It is not used for advertising or analytics, and it is not used to train AI or machine-learning models. No person other than the owner can access it.

## Limited Use

Pi Health Sync's use of information received from Google APIs follows the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including its Limited Use requirements.

## Retention and deletion

The CSV files are kept until the owner deletes them from the Raspberry Pi and from Google Drive. The OAuth tokens are kept until access is revoked or the tokens are deleted from the Pi.

## Revoking access

You can revoke Pi Health Sync's access at any time:

1. Go to [myaccount.google.com/permissions](https://myaccount.google.com/permissions).
2. Select **Pi Health Sync**.
3. Choose **Remove access** (or **Delete all connections**).

After this, Pi Health Sync can no longer read any data, and its stored tokens stop working.

## Changes to this policy

Any changes will be published on this page, with a new "Last updated" date.

## Contact

James Breward — [software@brewpse.co.uk](mailto:software@brewpse.co.uk)
