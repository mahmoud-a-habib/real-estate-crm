# Real-Estate CRM

A production CRM for real-estate lead lifecycle management, used by 150+ user accounts and processing about 4,000 leads per month.

## What it does

- Captures leads automatically from Facebook Lead Ads, Google Forms, and WhatsApp
- Distributes leads round-robin by team, location, and project, with instant notifications
- Manages the pipeline from new lead through contact, qualification, viewing, negotiation, and closing
- Enforces role-based access for sales, operations, collection, management, and owner roles
- Requires two-factor authentication for privileged accounts, with login security controls and daily backups

## Tech

JavaScript · Supabase (PostgreSQL, Auth, Row Level Security) · n8n · Make.com · PWA

> Production code and company data are private. This repository is a project showcase.

## Architecture

Leads are captured automatically from Facebook Lead Ads, Google Forms, and WhatsApp through Make.com/n8n automations into Supabase, which provides the PostgreSQL database, authentication, and row-level security. New leads are distributed round-robin by team, location, and project with instant notifications, then move through the sales pipeline, while Asterisk VoIP handles calling alongside the CRM.

```mermaid
flowchart TD
    A[Facebook Lead Ads] --> D[Make.com and n8n automations]
    B[Google Forms] --> D
    C[WhatsApp] --> D
    D --> E[Supabase<br/>PostgreSQL, Auth, Row Level Security]
    E --> F[Round-robin distribution<br/>by team, location, project]
    F --> G[Instant notifications to sales agents]
    G --> H[Sales pipeline<br/>new lead to closing]
    E --> I[Role-based access and TOTP MFA]
    E --> J[Daily backups]
    K[Asterisk VoIP] -.-> H
```

## Screenshots

Demo mode with fictional sample data.

![Dashboard](screenshots/01-dashboard.png)
![Sales pipeline](screenshots/02-sales-pipeline.png)
![Deals and commissions](screenshots/03-deals-commissions.png)
![Collection dashboard](screenshots/04-collection-dashboard.png)
