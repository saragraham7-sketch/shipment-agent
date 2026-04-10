# Shipment Intake Agent

An AI-powered workflow that automates the intake and processing of inbound shipment requests from customer emails into structured database records.

## What It Does

This agent monitors a delegated email inbox for inbound shipment tenders. When an email arrives — whether it contains a PDF attachment or shipment details in the body — the agent:

1. Parses the email and extracts structured shipment data
2. Checks for duplicate records using the customer PO/Order Number
3. Creates one or more shipment records in the database (a single email may contain multiple shipments)
4. Sends an internal notification email to the operations team
5. Sends a confirmation reply to the customer with an internal reference number

## Key Features

- Handles multi-shipment emails (multiple PDFs, multi-page PDFs, or multiple order sections)
- Deduplication logic based on Purchase Order number
- Populates all required shipment fields: addresses, appointment types, expected dates, revenue/cost, and status
- Triggers two automated outbound emails on success or failure
- Built in n8n

## Shipment Status Lifecycle

`New Shipment → Pending → Assigned → Dispatched → Arrived at Pickup → Departed Pickup → In Transit → Arrived at Destination → Departed Destination`

## Built By

Sara Graham — logistics operations and technology professional with 10+ years in freight brokerage, TMS implementation, and supply chain automation.
