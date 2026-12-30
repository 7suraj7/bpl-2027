BORANDA PREMIERE LEAGUE (BPL) — OFFICIAL WEBSITE
Repository: 7suraj7/bpl-2027
Production site: https://bpl-2027.vercel.app/

PROJECT OVERVIEW
A Firebase-backed tournament website for Boranda Premiere League.
The public homepage displays teams, squads, fixtures, live scores, completed scorecards,
points table, player leaderboards, announcements and public comments.

ADMIN PAGES
- admin.html: authenticated match scoring, match controls, announcements, reports and reset.
- edit-match.html: authenticated detailed match and scorecard editor.
- admin-comments.html: authenticated public-comment moderation.
- season-manager.html: create and manage year-specific season setup.

DATA AND SECURITY
- Firebase Authentication protects administrator pages.
- Firestore stores liveScores, announcements, comments, admins and season data.
- firestore.rules is the source file for Firestore security rules; publishing changes
  to Firebase Console is a separate deployment step.
- The public homepage can read public tournament information; writes are restricted
  according to firestore.rules.
- The current 2027 scorer continues to use the legacy root liveScores and announcements
  collections. Season-aware migration is intentionally locked until the 2027 season
  is completed. Do not delete or migrate legacy data before verifying a backup.

DEVELOPMENT NOTES
- The site is deployed as static HTML through Vercel.
- Firebase Web SDK: 10.14.1.
- After changing HTML files, verify the Vercel deployment and test both public and
  authenticated admin flows in a browser.
- After changing firestore.rules, publish the rules separately in Firebase Console.
