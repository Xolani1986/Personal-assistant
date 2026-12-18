PERSONAL ASSISTANT PWA v0.9 — FIRST SETUP
========================================

WHAT IS INCLUDED
- Phone-first, installable web app.
- IndexedDB local storage.
- Separate workspaces: Personal, Nkezwa, Farming (planning only), ResQ Link.
- Tasks, notes, opportunity register, income/expense ledger.
- NEW: document register and family/business continuity register.
- JSON full backup/restore and CSV export by register.
- Offline cache after first successful load over HTTPS.

IMPORTANT LIMITATIONS
- This is a local-first prototype, not a secure multi-user production system.
- No AI brain, automatic live opportunity search, bank connection, cloud sync,
  staff accounts, or automatic background reminders in this release.
- Do not store passwords, PINs, full ID numbers, bank credentials, or sensitive
  employee/SpeakSafe reports here.
- The document register stores document names and locations, not document files.
- The continuity register is not a will, trust deed, or legal succession document.
- Back up regularly. Browser/site-data clearing or browser uninstall can erase data.

INSTALLATION
1. Create a NEW separate GitHub repository for this assistant. Do not use the
   ResQ Link repository.
2. Upload the CONTENTS of this ZIP (index.html, manifest, service worker, icon,
   README) to the repository root.
3. In repository Settings, enable Pages and publish from the main branch/root.
4. Open the HTTPS GitHub Pages address in Opera on your phone.
5. Wait for the page to finish loading, then use Opera's menu and choose
   Add to Home screen / Install (wording can vary).
6. Open it from the home screen. After the first successful online load, the
   app should cache its interface for offline use.

DATA MIGRATION FROM v0.8
- This v0.9 build uses a new IndexedDB database name and cannot automatically
  read v0.8's database.
- Before moving from v0.8, export its JSON backup.
- After opening v0.9, use Backup & Export > Restore backup and select that file.
- Keep the original backup unchanged until you have checked the restored data.

PRIVACY
Records stay in this browser profile on this device. They are not uploaded to
a server by this app. Anyone with access to the unlocked browser/device may be
able to view them. Protect the device and keep backups in a safe location.
