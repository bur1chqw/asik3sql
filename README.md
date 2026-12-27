# Assignment 3 — Clinic Appointment System

Student: Tokmagambet Burhan  
Group: SE-2525  
Topic: Clinic Appointment System (synthetic data)

## Folder structure

- `docs/a3/clinic_erd.drawio` — conceptual Entity–Relationship Diagram.
- `docs/a3/clinic_crd.drawio` — MongoDB Collection Relationship Diagram.
- `data/samples/` — one synthetic Extended JSON sample for each collection.

## Open the diagrams

1. Open https://app.diagrams.net/
2. Choose **File → Open From → Device**.
3. Select `clinic_erd.drawio` or `clinic_crd.drawio`.
4. Export readable PNG images using **File → Export as → PNG**.
5. Save the exported images in `docs/a3/` and commit them to GitHub.

## Sample data

The JSON files use MongoDB Extended JSON representations for `ObjectId` and `Date`. They are illustrative and do not contain real patient information.

## Important modeling assumptions

- A doctor can have many appointments; appointments are separate documents.
- A patient can have many appointments; appointment history is not embedded as an unbounded array.
- An appointment has zero or one prescription in this model.
- A prescription embeds a bounded list of 1–10 medication items.
- Appointment documents contain small patient and doctor snapshots for common reads.
- For production, protect patient data with authentication, authorization, auditing and encryption.
