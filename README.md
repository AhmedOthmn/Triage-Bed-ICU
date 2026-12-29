# Emergency Room Triage & Bed Allocation System

A Windows desktop app (C++ / Win32) that classifies emergency patients from their vital signs, queues them by priority, allocates beds and assigns doctors.
![Uploading WhatsApp Image 2026-12-12 at 7.56.48 PM (2).jpeg…]()


## Features

- 5-level triage from heart rate, systolic BP, SpO2 and temperature (Level 1 is the most critical)
- Priority queue: lowest level first, then first come, first served
- Bed allocation with fallback rules, and at most 3 ICU beds for Level 2 patients
- Asks before moving a Level 2 patient out of a full ICU for a waiting Level 1 patient
- Doctor routing by specialty and workload
- Live dashboard, event log and demo patients

## Bed rules

| Level | Preferred | Fallback |
|---|---|---|
| 1 Critical | ICU (5) | Waits, with a warning |
| 2 Emergent | ICU | Ward (8) |
| 3 Urgent | Ward | Observation (6) |
| 4 and 5 | Observation | Waits |

## Build and run

1. In Visual Studio, create an **Empty Project** (C++).
2. Add `main.cpp` to Source Files.
3. Press **Ctrl+F5**, then click **Load Demo Patients**.

## Team

Abdelrahman Amr Shawky, Adam Ahmed Reda, AlHussein Mohamed Hassan, Ibrahim Mohamed Gaber, Ahmed Ehab Fathy, Abanoub Khalil

> Educational project only. The triage thresholds are simplified and not for clinical use.
