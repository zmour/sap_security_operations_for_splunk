# SAP Security and Operations for Splunk

**Download:** [sap_security_operations_for_splunk-1.0.0.tgz](https://github.com/zmour/sap_security_operations_for_splunk/raw/main/dist/sap_security_operations_for_splunk-1.0.0.tgz)

![Overview, with demo data](.github/overview.png)

SAP in one place: logons, critical transactions, changes, HANA, BTP, integration flows and the health of each instance. No ABAP transport, simple charts, 20 alerts.

- Version: 1.0.0
- Author: Ali Zemour (ali.zemour@gmail.com)
- Needs: The SAP add-ons for Splunk that you need: ABAP Audit, HANA Audit, Web and Router Logs, BTP Audit, Cloud Integration, System Monitoring (each page shows what it finds)

## Install

Install the app on your search heads. No setup.

## What it writes

Nothing: the app only reads. The alerts are disabled.

## Limits

- The data comes from files and web services of SAP. Tables that only ABAP can read, such as dumps or change documents, are not covered
- The Security Audit Log must be on (transaction RSAU_CONFIG)
- Message texts are short descriptions written for this app. SAP is a trademark of SAP SE, which has no link with this app

## Indexes

The searches look in these indexes. Change the macro in Settings, Advanced search, Search macros, if your data is elsewhere.

- sap_index: index IN (main, sap)

## License

Apache-2.0. Bundled libraries keep their own license.

## Screenshots

The values are samples.

![Overview](.github/screenshots/1_overview.png)

![Access](.github/screenshots/2_access.png)

![Changes](.github/screenshots/3_changes.png)

![Health](.github/screenshots/4_health.png)

![Interfaces](.github/screenshots/5_interfaces.png)
