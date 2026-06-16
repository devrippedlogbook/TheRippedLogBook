# Privacy Policy — Ripped Log Book

**Last Updated:** June 2025

## Overview

Ripped Log Book is a fitness tracking application designed to help users log workouts, nutrition, body composition, cardio sessions, step counts, and PED (Performance Enhancing Drug) cycles. This privacy policy explains how the app handles your data.

## Data Collected

The app allows you to record the following types of data:

- **Workouts** — exercises, sets, reps, and weights
- **Nutrition** — calorie and macronutrient intake
- **Body Fat** — body composition measurements
- **Cardio** — cardio session details (duration, type, intensity)
- **Step Counts** — daily step count entries
- **PED Cycles** — performance enhancing drug cycle information

## Data Storage

All data is stored **locally on your device** using an SQLite database. No data is transmitted to any server, cloud service, or third party.

## Encryption

PED cycle data is considered sensitive and is encrypted at rest using **AES-256-GCM** encryption. The encryption key is derived and stored locally on the device. No other party has access to this key.

## No Data Transmission

Ripped Log Book does **not**:

- Collect analytics or usage data
- Transmit any data over the internet
- Use cloud synchronization
- Integrate with any third-party services, SDKs, or advertising networks

The INTERNET permission is included solely for Flutter framework requirements and potential future features, but no network calls are made by the app.

## Data Export and Import

The app provides functionality to export your data as JSON files and import data from JSON files. When you export data:

- The exported file is saved to a location you choose on your device
- You are solely responsible for the security and handling of exported files
- Exported PED data is decrypted during export — handle exported files with care

## Data Deletion

All app data is stored locally on your device. To delete all data:

- **Uninstall the app** — this removes the SQLite database and all stored data from your device
- Exported JSON files that you saved externally will not be affected by uninstalling the app

## Children's Privacy

This app is not directed at children under 13. We do not knowingly collect data from children.

## Contact Information

If you have questions about this privacy policy, please contact:

- **Developer:** dev@therippedlogbook.com 
- **GitHub:** [Your GitHub Repository URL]

## Changes to This Policy

Any changes to this privacy policy will be reflected in the app's repository and the hosted version of this document. The "Last Updated" date at the top will be revised accordingly.

---

> **Hosting Note:** This privacy policy should be hosted at a publicly accessible URL for the Google Play Store listing. A recommended approach is to use **GitHub Pages** — enable GitHub Pages on the repository (or a dedicated docs branch) and link to the hosted `PRIVACY_POLICY.md` from the Play Store listing. This provides a free, reliable, and version-controlled hosting solution.
