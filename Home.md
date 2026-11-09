# Whisker Haven

A mobile app for adult cat rescue and shelter operations management.

## What it does

- **Cat Intake & Profiles** — Quick intake form with photo upload, microchip ID, color/breed tags, health condition notes, and intake location tracking.
- **Health & Medical Tracking** — Log spay/neuter status, vaccination records, daily medication schedules, dietary needs, and vet appointment logs.
- **Shelter Workflow Board** — Move cats across operational stages: Intake, Medical Hold, Available for Adoption, Adopted, Foster Care.
- **Daily Operations Checklist** — Interactive checklist for staff and volunteers: daily feedings, medication administration, habitat cleaning.
- **Adoption & Application Queue** — Manage incoming adoption applications, review applicant details, and live shelter capacity metrics.

## AI Adoption Bio Generator

An AI button on each cat profile generates an adoption-ready bio and social media caption from intake traits and health notes, with an inline editing field.

## Integrations

- **Email Notifications (Resend)** — An email notification with applicant details goes to shelter staff whenever a new adoption application is submitted.

## Design

Warm, friendly, cat-inspired palette. Primary accent soft terracotta (#E07A5F), background warm cream (#FDF0ED), text deep slate (#2B2D42). Mobile-optimized with bottom tab navigation (Dashboard, Cats, Tasks, Applications), rounded cards, and color-coded status badges (Emerald for Available, Amber for Medical Hold, Rose for Priority Intake).

## Access

No auth required. Opens directly to the main shelter dashboard as a single-user app with full operational access.

## Development

Built with Lovable. To run locally: Node.js and npm, then `npm i` and `npm run dev`.