# BUILD RECORD (iOS) — ShiftWorx (site-companion)
Created 2026-12-18 under Jim's order of 2026-12-18 (free site-companion apps for store searchability/exposure).

- Bundle ID: com.mergifystudios.shiftworx · Version 1.0 · FREE, no IAP (real-world services / web checkout stay on the web)
- Project: Capacitor (fleet skeleton lineage: frs-planner-ios), iOS 15+, www = the identical site-plus shell shipped in the Android v1.0 build. Native bridges are absent on iOS by design: the shell degrades gracefully (navigator.share, tel: links, on-device reminders UI without native alarm posting until a bridge plugin is added at the ASC pass).
- Repo: https://github.com/merg357/shiftworx-ios (PUBLIC) — created via API and pushed 2026-12-18.
- CI: ios.yml compile-proof run 50302746140 triggered on push (archives with signing disabled — the fleet pipeline proof). Conclusion recorded in the Android BUILD-RECORD.md / parent report.
- ASC STATE (honest): NO App Store Connect app record exists for this bundle ID. ASC record creation, App Privacy and declarations are web-UI work gated on the same ASC session as the existing 19 apps' declarations pass — this app is QUEUED behind that pass (ios-port-queue.md). NOT submitted, NOT in TestFlight.
