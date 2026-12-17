# Arav Arena

Esports registration, point table and poster app. Founder: **Joy**

## Files
- `index.html`: app (open in a browser)
- `arena-sheet-script.gs`: Google Sheet backend (for the host only)

## Backend setup (app owner only, one time)
1. Paste `arena-sheet-script.gs` into the Sheet's Apps Script editor.
2. Deploy as a **Web app** (Execute as: **Me**, access: **Anyone**).
3. The deployment ID must match `CONFIG.sid` in `index.html`.

## Arav Arena rooms
- **Create room:** choose a name and password. The app gives a Room ID. You are the **Owner**.
- **Join room:** enter the Room ID and password. You join as **Visitor** until the owner gives you a role.
- You can create or join many rooms and switch between them under **My rooms**. Only tables and registrations created while a room is active are shared with it.

## Roles
The person who creates the room is the **Owner**. Only the owner assigns roles.

| Action | Owner | Admin | Moderator | Visitor |
|---|---|---|---|---|
| View tables | ✅ | ✅ | ✅ | ✅ |
| Create tables, registrations, rooms | ✅ | ✅ | ✅ | ❌ |
| Delete | ✅ | ✅ | ❌ | ❌ |
| Assign roles, remove members | ✅ | ❌ | ❌ | ❌ |

Role rules apply to shared (synced) data. A visitor can create local tables on their own phone, but these are not shared.

## Features
- Result scanning from screenshots (app OCR, with a Google API on/off switch)
- Saved lobby screenshots
- Screenshot verification for follow / subscribe tasks (needs internet, not 100% reliable)
- Search by team name or slot number on the event page

## Important
- Share the invite code and Sheet only with people you trust.
- Sharing data needs internet. Sync runs about every 25 seconds.
- The app file contains a default backend ID in `CONFIG.sid`. Check it before making the file public.
- Back up regularly (Profile → Backup).
