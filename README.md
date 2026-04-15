# Smart Metering QA Portfolio

A practical QA portfolio for public sharing, focused on smart metering workflows across a device tool, centralized collection platform, backend operations system, handheld reader app, billing interface, SQL database, MQ, and SFTP.

This repo is structured around realistic smart metering workflows:

- **Device Configuration Tool** - device-level meter configuration, diagnostics, manual reads, and firmware validation
- **Central Collection Platform** - centralized AMI / AMR data collection, scheduling, retries, communication logs, and large-scale monitoring
- **Meter Operations Backend + Handheld Reader App** - walk-by meter reading workflow, HHU synchronization, meter grouping, tamper / energy data query, and export logic
- **Billing / Asset Platform** - downstream billing / asset management integration using import and export files

## Why this repo exists

The goal is to show how I test an end-to-end smart metering ecosystem from:

**Meter / HHU -> Communication -> Collection platform -> Backend / Database -> Billing export**

with a focus on:

- data integrity
- integration reliability
- operational readiness
- realistic field and backend failure handling

## portfolio-aligned architecture

See [`diagrams/architecture.png`](diagrams/architecture.png) and [`diagrams/data-flow.png`](diagrams/data-flow.png).

The repo mirrors the Meter Operations Backend HHU walk-by meter reading solution described in the sanitized sample requirements, including:
- Meter Operations Backend, Handheld Reader App, Handheld Sync Utility, and Billing / Asset Platform
- import of master meter files
- import of billing request files
- export of meter readings to Billing / Asset Platform
- SQL Server as backend
- RF communications and HHU-based reading workflows
- meter grouping by billing sequence and box / feeder / cabin hierarchy

## Repo contents

### 1) Test scenarios (`test-scenarios/`)
Ready-to-upload Excel workbooks with structured test cases:
- `device-level-tests.xlsx`
- `communication-tests.xlsx`
- `integration-tests.xlsx`
- `billing-tests.xlsx`
- `execution-report.xlsx`

### 2) Test data (`test-data/`)
Realistic sample files aligned to the Meter Operations Backend / Billing / Asset Platform billing flow:
- `EDC_Metering Vendor_20260415_090000.txt` - master meter file
- `BILLING_REQUEST_003101_20260415_090500.txt` - billing request import file
- `BILLING_EXPORT_003101.txt` - billing data export file
- `sample_energy_reads.csv`
- `sample_tamper_events.csv`

### 3) Diagrams (`diagrams/`)
Architecture and flow visuals for GitHub / interview walkthroughs.

### 4) API / integration sample (`api-tests/`)
A sample Postman collection showing how I would validate backend ingestion / export APIs in a modernized smart metering stack.

### 5) Repo review (`reports/`)
A short self-review of coverage, strengths, and next enhancements.

## What this portfolio demonstrates

### Device Configuration Tool / device-level testing
- meter setup validation
- tariff / register configuration checks
- real-time diagnostics
- manual meter reading
- firmware upgrade regression
- tamper / alarm validation

### Central Collection Platform / AMI platform testing
- scheduled read jobs
- communication retries
- communication log verification
- missing / delayed reads
- bulk onboarding and large-scale stability
- monitoring and dashboard consistency

### Meter Operations Backend / Handheld Reader App testing
- metering point management
- Handheld Reader App synchronization
- energy and tamper query validation
- pagination / performance checks
- crash regression around renamed sub-groups
- user / branch / meter-group access controls

### Billing / Billing / Asset Platform testing
- import filename and format validation
- last-read watermark logic
- export formatting and record completeness
- latest-reading selection
- blank export for unread meters
- reconciliation from source meter read to MRI output

## Notes

This repository is a simulation based on professional smart metering experience. It contains no proprietary source code or confidential customer data.



## Public-safe note

This repository is a sanitized simulation inspired by smart metering workflows and does not reproduce proprietary implementation details, customer data, or confidential information.
