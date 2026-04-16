# Flight Data Management and Monitoring System

## Overview
This project demonstrates the practical application of networked communication protocols using Python. It features a custom-built HTTP server for managing flight data and an automated monitoring service that alerts administrators via SMTP when flight parameters deviate from safety margins.

## Key Features
- **REST API Simulation**: Handles JSON data for "Pre-Departure" and "In-Flight" status using Python's `http.server`.
- **Real-Time Monitoring**: Automatically polls the server and identifies safety mismatches (e.g., Cabin Pressure drops).
- **Email Protocol Suite**: Full implementations for sending (SMTP) and managing (POP3/IMAP) emails.
- **Automated Alerts**: Triggers email notifications immediately upon detecting system anomalies.

## Technical Stack
- **Language**: Python
- **Protocols**: HTTP, SMTP, POP3, IMAP
- **Libraries**: `requests`, `smtplib`, `poplib`, `imaplib`, `json`
