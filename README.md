# ShareSense AI

**iQOO Builders Cup 2026 · Productivity · Round 1 concept by IQOO Mavericks**

A friend asks when to pick you up. Your ticket screenshot has the answer, but it also shows your booking code and passenger details. ShareSense AI is a proposed Android app that turns the screenshot into a short message you can check before sending.

[View the 11-slide deck (PDF)](ShareSense-AI.pdf) · [Open or download the pitch video (MP4)](ShareSense-Pitch.mp4)

## What would my friend receive?

> Please meet me at KSR Bengaluru on 20 December at 8:30 am.

The message includes the station, arrival date and time. Your friend doesn't need the ticket image, booking code, passenger name or QR code.

## How it would work

1. Open a screenshot, tap **Share**, and choose **ShareSense AI**.
2. Pick a purpose such as **Station pickup**. The app starts with an empty message and looks for the specific details that purpose requires.
3. Check each suggestion against the highlighted text on the screenshot. Edit or remove any field. If the ticket shows two unlabelled times, the app asks which one to use.
4. Approve the draft and choose a messaging app. ShareSense passes along only the approved text.

## Who could use it?

| User | What they want to share | What they want to keep private |
| --- | --- | --- |
| Traveller arranging a pickup | Station, arrival date and time | Passenger details and booking code |
| Shopper recommending a product | Product name and price | Home address and order number |
| Flatmate splitting a bill | Amount and date | Payment ID and account details |

## What the phone does

Android's Share menu gives the app the screenshot you select. We plan to use Google ML Kit's bundled text recognition model to read words and their positions on the phone, even in airplane mode. The app would use nearby labels such as **Arrival** to identify relevant values. You could tap each suggestion to check the source line before sharing.

The design needs no camera, microphone or motion sensors. It does not require uploading the screenshot to a server. The messaging app handles delivery.

## Prototype and test plan

This repository contains our Round 1 proposal. We plan to build the station pickup flow first, then add shopping and expense summaries. The app and device tests are planned for Round 2.

We will test 30 fictional screenshots across the three use cases. We will measure how often private details appear in a draft or final message, how many fields need corrections, and how long sharing takes compared with typing manually. The tests will include overnight journeys, missing dates and unclear time labels.

## IQOO Mavericks

Aditya University, Surampalem, Andhra Pradesh

- Mohan Venkata Nikhil Appari
- Hemanth Bala Manikanta Sesha Sai Birad
- Manikanta Palla
