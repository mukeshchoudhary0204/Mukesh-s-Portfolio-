# Seravie

**Offline-first Flutter product with optional AI assistance**

Seravie is a mobile wellness companion designed around local-first data and a set of daily tracking and information tools. It combines cycle calendar views, daily wellness summaries, reminders, progress snapshots, provider discovery, and an optional online AI assistant.

## Product screenshots

![Seravie daily dashboard](../assets/seravie/01-daily-dashboard.png)

![Seravie cycle tracker calendar](../assets/seravie/02-cycle-tracker-calendar.png)

![Seravie AI assistant](../assets/seravie/03-ai-assistant.png)

## Product capabilities documented

- Cycle calendar, phase summaries, and estimated date markers.
- Daily dashboard with hydration, activity, medication reminders, and progress indicators.
- Smart tools for extracting and organizing information from prescriptions and lab reports.
- Optional AI assistant for informational wellness questions and image-assisted medicine/prescription workflows.
- Provider discovery with specialty filters and distance-based search.
- Local records, reports, import/export, and optional backup capabilities.

## Technology

Flutter, Dart, Riverpod, Hive, flutter_secure_storage, local notifications, Google ML Kit, TFLite Flutter, camera/image picker, geolocation and maps packages. Optional shared services are documented using Node.js and Supabase integration.

## AI-assisted product development

AI-assisted workflows support product research, feature planning, implementation assistance, debugging, and documentation. The assistant is an optional connected capability; the core product is designed to keep key tracking workflows local-first.

## Architecture and engineering considerations

- Local persistence for core records.
- Optional network-dependent capabilities kept distinct from offline-first features.
- Platform-specific integration considerations for Android, iOS, and web.
- Privacy and safety messaging for informational AI outputs.
- Documentation of setup requirements and limitations.

## Original project repository

The source repository is private. This public page is a portfolio summary and does not expose source code or credentials.
