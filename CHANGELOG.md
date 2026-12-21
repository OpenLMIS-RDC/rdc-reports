1.3.2-SNAPSHOT (WIP)
==================

1.3.1 / 2026-12-21
==================

New functionality:
* [ODRC-182](https://openlmis.atlassian.net/browse/ODRC-182): Added the "Requisition code" label (report.header.requisitionCode) for the requisition code in the requisition print header (openlmis-requisition#167). Without it the printed requisition shows the code with an empty label. The French label comes from the deployment override.

Improvements:
* [ODRC-199](https://openlmis.atlassian.net/browse/ODRC-199): Stock disponible utilisable shows one row per generic product (commodity type), calculated over all its trade items with the same dispensing unit. In all four stock reports the Product filter accepts a generic product (all its trade items) or a single trade item.

1.3.0  / 2026-12-10
==================

Improvements:
* [ODRC-172](https://openlmis.atlassian.net/browse/ODRC-172): Stock disponible utilisable: stockout days are the sum of the days the stock was at 0 between the start and end date; AMC and months of stock use the 3 months before the end date
* [ODRC-167](https://openlmis.atlassian.net/browse/ODRC-167) Upgraded to core openlmis-report v1.6.0 (OpenLMIS 3.20)
* [ODRC-154](https://openlmis.atlassian.net/browse/ODRC-154) Use the Geographic Level filter in the report SQLs and show the geographic and facility filters in the report header; Program and Facility filters are optional (All) in Rapport de sorties and Rapport de receptions
* [ODRC-148](https://openlmis.atlassian.net/browse/ODRC-148) Unified filters for the RDC Jasper reports and created them with fixed ids; Stock disponible utilisable got the same filters and header as Rapport de sorties and Rapport de receptions
* [ODRC-149](https://openlmis.atlassian.net/browse/ODRC-149) Change reports' date format to DD-MM-YYYY
* [ODRC-130](https://openlmis.atlassian.net/browse/ODRC-130) Native report translations aligned with core openlmis-report: shared ReportTranslationBundleProvider with deployment overrides, labels and page footers moved to the report.pattern/report.controls conventions, and the translation bundle synced with the Transifex source.

New functionality:
* [MW-1449](https://openlmis.atlassian.net/browse/MW-1449): Ported the Superset guest token endpoint for embedded dashboards from core openlmis-report (SupersetService, guest-token endpoint gated by REPORTS_VIEW, embeddedUuid on dashboard reports).
* [ODRC-158](https://openlmis.atlassian.net/browse/ODRC-158) RDC Proof of Delivery printout with the shipped quantity in packs and in doses, wider quantity columns and header cells that grow together; the service fills it when fulfillment sends its Proof of Delivery template to /api/reports/generate

Bug fixes:
* [ODRC-172](https://openlmis.atlassian.net/browse/ODRC-172): Stock disponible utilisable counted a stockout whenever one lot of the product was empty. Stockout days now use the product stock on hand summed over all its lots.
* [ODRC-173](https://openlmis.atlassian.net/browse/ODRC-173): Reports (Rapport de sorties, Rapport de receptions, Rapport suivi stocks, Stock disponible utilisable) show the product category on every row (product version join fix).
* [ODRC-172](https://openlmis.atlassian.net/browse/ODRC-172): Fixed the Month of stock calculation in the Stock disponible utilisable report
* [ODRC-148](https://openlmis.atlassian.net/browse/ODRC-148): Geographic Level, Geographic Zone and Facility Type filters returned no data and the header showed the zone id. The reports now filter by level number, zone id and facility type code (zone names are not unique) and show the names in the header.
* [ODRC-169](https://openlmis.atlassian.net/browse/ODRC-169): Fixed report translations typed in the Transifex editor printing garbled. Transifex exports them as raw UTF-8, which Java 8 read as ISO-8859-1 (such as "LibÃ©rÃ©e" for "Libérée"). The shipped bundles and the deployment override directory are read as UTF-8, and a file that is not valid UTF-8 as ISO-8859-1.
* [OLMIS-8405](https://openlmis.atlassian.net/browse/OLMIS-8405): A service whose health check fails stays registered in Consul. Consul no longer removes it after 10 minutes in the critical state.

1.2.0 / 2026-06-09
==================

1.1.0 / 2026-04-22
==================

Improvements:
* [ODRC-24](https://openlmis.atlassian.net/browse/ODRC-24) Global header and translations implemented for native reports

1.0.0 / 2026-04-02
==================

* Initial release of rdc-report service

Improvements:
* [ODRC-24](https://openlmis.atlassian.net/browse/ODRC-24) Global header and translations implemented for reports