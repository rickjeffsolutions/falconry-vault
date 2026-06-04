# CHANGELOG

All notable changes to FalconryVault are noted here. I try to keep this up to date but honestly sometimes I merge things and forget to write them down.

---

## [2.4.1] - 2026-05-19

- Hotfix for the CITES Appendix I permit validator throwing a false positive on certain Brazilian import docs — tracked this down to a whitespace issue in the issuing-authority field normalization (#1337). Should have caught this in review, sorry.
- Fixed weight-log chart not rendering the trendline correctly when you have more than ~90 entries for a single bird. The axis scaling was just wrong.

---

## [2.4.0] - 2026-04-02

- Added support for the UAE Falconry Authority API (brings the country integrations up to 14). Took longer than expected because their auth flow is a bit unusual but it's solid now.
- Moult record sequencing now correctly handles interrupted primary moult — previously if you logged a feather drop out of the standard sequence it would throw off the whole progression tracker (#892)
- Captive-bred transfer certificate workflow got a significant overhaul: you can now attach supporting lineage provenance docs directly to the transfer record instead of managing them separately in the file cabinet. Big QoL improvement if you're running a breeding centre with high transfer volume.
- Performance improvements

---

## [2.3.2] - 2026-01-28

- Patched a regression where the acquisition chain-of-custody view was dropping the wild-caught import license entry from the provenance tree when the bird had more than two intermediate transfers (#441). This was a display bug only — the underlying data was fine — but obviously unacceptable when you're staring down an audit.
- Veterinary compliance reminders now respect the bird's country-of-record when calculating drug withdrawal period deadlines. Previously it was just defaulting to UK timelines for everyone.
- Minor fixes

---

## [2.3.0] - 2025-09-11

- Rewrote the national wildlife authority API sync layer to handle rate limiting more gracefully. A few country integrations were silently failing on busy days and I only found out because someone emailed me about missing permit renewals. Added proper retry logic and you'll now get an actual notification if a sync fails instead of just nothing happening.
- Lineage provenance graph is now exportable as a PDF suitable for submission to wildlife authorities — several users asked for this and I finally had time to implement it properly. Formatting took forever.
- Weight log chart added (yes really, I know it's a bit outside scope but I found myself keeping a spreadsheet for this anyway so I just built it in). Supports multiple birds on one chart for easy comparison.