# CHANGELOG

All notable changes to SpecimenPass are documented here.

---

## [2.4.1] - 2026-04-03

- Patched an edge case where re-export certificates for Appendix I specimens would silently drop the country-of-origin field when the source permit was originally issued through TRACES (#1337). This was causing rejections at customs that were very hard to diagnose.
- Fixed the CITES appendix sync failing overnight if the UNEP-WCMC endpoint returned a redirect instead of a 200. Added retry logic with backoff.
- Minor fixes.

---

## [2.4.0] - 2026-02-14

- Added support for Mexico, South Korea, and the UAE to the auto-populate engine — brings the total to 47 signatory country templates. The UAE form in particular was a pain because their permit numbering format is non-standard (#892).
- Overhauled the US Fish & Wildlife ePermits integration after USFWS quietly changed their field validation rules in January. The old submission flow was rejecting anything with a subspecies qualifier in the scientific name.
- Museum and institutional accounts can now bulk-import specimen lot manifests via CSV with automatic CITES appendix cross-referencing on upload. Requested roughly a hundred times, finally got around to it (#441).
- Performance improvements.

---

## [2.3.2] - 2025-10-29

- Hotfix for the permit expiry reminder emails going out with the wrong re-export deadline window — it was calculating 6 months from issue date instead of from the last endorsed date. A few users caught this before it caused real problems, thankfully.
- Bumped the CITES appendix database sync interval from 24h to 6h following the CoP19 amendment rollout. Species status changes were sitting stale for too long.

---

## [2.3.0] - 2025-08-11

- Rewrote the appendix classification conflict resolver. When a specimen crosses appendix boundaries (e.g., split listings from the CoP amendments), the old logic would just flag it and bail. It now walks through the most conservative applicable listing and explains the determination in the permit notes field (#731).
- Added a commercial taxidermist workflow mode with a separate document queue for source declarations and legal acquisition certificates — the standard museum flow was not a good fit and several users were working around it in messy ways.
- TRACES EU integration now handles multi-specimen consolidated shipments. Previously each specimen required its own submission session, which was genuinely miserable for anyone moving a collection.
- Various UI polish and minor fixes throughout the permit wizard.