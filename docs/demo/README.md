# Mini Loan Origination System — Demonstration Video

This folder contains the project demonstration video for the **Mini Loan Origination System** (Java 17, JDBC, MySQL 8).

- **Video file**: [`MiniLoan-Origination-Demo.mp4`](./MiniLoan-Origination-Demo.mp4)
- **Resolution**: `1920 × 1080` (Full HD, MP4 / H.264 + AAC)
- **Duration**: ~4 minutes 8 seconds (`248s`)

## How to View the Video

- **Windows**: Double-click `docs/demo/MiniLoan-Origination-Demo.mp4` to open it in Windows Media Player, Movies & TV, or VLC.
- **macOS / Linux**: Open with QuickTime Player, VLC, or `mpv docs/demo/MiniLoan-Origination-Demo.mp4`.
- **GitHub / Browser**: Download the `.mp4` file (or open it directly if your viewer supports MP4 playback).

## What the Video Covers

1. **Scene 1 — Introduction (`0:00 – 0:18`)**
   - Project title and overview of the Mini Loan Origination console application.
2. **Scene 2 — Technology Stack & Architecture (`0:18 – 0:44`)**
   - Technologies used: Java 17+, JDBC, MySQL 8.0.16+, MySQL Connector/J 9.5.0, and PowerShell (`build.ps1`, `run.ps1`).
   - 5-layer package architecture (`console`, `service`, `dao`, `model`, `utility`) and background `UtilityScheduler`.
3. **Scene 3 — Live Application Demonstration (`0:44 – 3:24`)**
   Recorded from a live execution of `com.miniloan.console.Main` connected to MySQL:
   - **Startup & Main Menu**: `UtilityScheduler` startup and 17-option console menu.
   - **Customer Management** (Options `1`, `2`): Creating a sample customer (`Vikram Nair`) with mobile/DOB validation and searching customers.
   - **Loan Application & DRAFT Editing** (Options `3`, `4`): Creating a `PERSONAL` loan application (`LN00000001`), selecting a branch (`BR003`), and editing `DRAFT` financial details.
   - **EMI, FOIR & Eligibility Validation** (Option `5`):
     - Eligible submission (`LN00000001`: EMI `INR 11,625.01`, FOIR `24.04%` ≤ `50.00%` → `UNDER_REVIEW`).
     - Automated eligibility failure (`LN00000002`: `EDUCATION` loan with co-borrower and `64.30%` FOIR → auto-`REJECTED` with all failed rules listed).
   - **Credit Review — Approval & Rejection** (Options `8`, `9`):
     - Approving `LN00000001` (`REV001`) and generating `output/application_form_LN00000001.html`.
     - Rejecting `LN00000003` (`REV002`) with a mandatory rejection reason.
   - **Simulated Disbursement** (Option `10`): Disbursing `LN00000001` (`INR 3,50,000.00`) with auto-generated unique reference (`DSB20261129110009`).
   - **Overdue Review, Core Data Push & Monitoring** (Options `11`, `12`, `14`, `16`):
     - Overriding business date (`2026-12-03`) to trigger `OverdueReviewUtility`, creating a `REVIEW_OVERDUE` alert and exporting `pending_reviews_20261203.csv`.
     - Running `CoreDataPushUtility` to push the disbursed loan into the simulated `ng_core_banking` table (`DISBURSED` → `CORE_BANKING_PUSH` → `EXIT`).
     - Inspecting utility runs, system alerts, and `ng_core_banking` records.
   - **Application Details, Audit History & Listing** (Options `6`, `7`): Viewing the complete 7-row audit trail for `LN00000001` and listing all applications.
   - **Parameterized SQL Reports** (Option `13`): Running reports loaded from `sql/reports.sql` (Application Register, Product Pipeline, Disbursement Summary).
   - **Controlled Transaction Rollback Test** (Option `15`): Injecting failures during disbursement and core banking push to verify full ACID rollback with zero partial data.
4. **Scene 4 — Database Demonstration (`3:24 – 3:50`)**
   - Live MySQL 8.0 queries showing the 8 tables in `miniloan`, persisted rows across `loan_application`, `disbursement`, `ng_core_banking`, and `application_history`, and DB-level integrity controls (`CHECK` constraints, `UNIQUE` keys, and the `active_key` generated column).
5. **Scene 5 — Conclusion (`3:50 – 4:08`)**
   - Summary of demonstrated features, configuration capabilities (`config/config.properties`), and closing screen.

## Notes

- All data shown in the demonstration uses sample/demo records.
- Disbursement and Core Banking (`ng_core_banking`) are simulated within the application and MySQL database as designed.
- No database passwords or sensitive credentials are exposed in the video or documentation.
