# LevelPDF MCP

MCP server for European e-invoicing from LevelPDF.com, a site of free browser PDF and e-invoice tools.

## Basic Info

- **Name:** LevelPDF MCP
- **Category:** Business Commerce MCP Servers
- **Repository:** https://github.com/francis-lhj1994/levelpdf-mcp (MIT)
- **Transports:** stdio, a Docker image on GHCR, and the hosted Streamable HTTP endpoint `https://levelpdf.com/mcp` (no sign-in)
- **Website:** https://levelpdf.com/

## Features

- `validate_einvoice_xml` and `convert_einvoice_format`: check, fix and convert EN 16931 invoices between UBL and CII (XRechnung 3.0, Factur-X, ZUGFeRD, Peppol BIS 3.0, KSeF, FatturaPA, Facturae).
- `bridge_stripe_to_einvoice` and `generate_einvoice_credit_note`: build an e-invoice from a Stripe invoice, and credit notes.
- `verify_eu_vat_and_peppol_id` and `compute_german_leitweg_id`: check-digit checks for VAT IDs, national company numbers, Peppol IDs and Leitweg-IDs.
- `build_sepa_epc_qr_payload`, `generate_sepa_pain001_batch_xml`, `generate_sepa_pain008_direct_debit_xml` and `reconcile_camt053_bank_statement`: SEPA QR codes, payment and direct debit files, and bank statement reconciliation.
- `export_einvoice_to_datev_fec`, `summarize_eu_vat_and_gobd_manifest` and `calculate_eu_late_payment_dunning`: accounting exports, VAT summaries and statutory late-payment interest.

## Setup

Add `https://levelpdf.com/mcp` as a remote MCP server, or run the Docker image `ghcr.io/francis-lhj1994/levelpdf-mcp` locally.
