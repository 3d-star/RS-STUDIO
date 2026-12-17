# Arav Arena

Esports registration, point table aur poster app. Founder: **Joy**

## Files
- `index.html`: app (browser mein kholo)
- `arena-sheet-script.gs`: Google Sheet backend (sirf host ke liye)

## Host setup (ek baar)
1. Nayi Google Sheet banao.
2. **Extensions → Apps Script** kholo, purana code hata kar `arena-sheet-script.gs` paste karo.
3. **Deploy → New deployment → Web app**. Execute as: **Me**, access: **Anyone**.
4. Permission allow karo aur `/exec` wala URL copy karo.
5. App ke **Profile** mein apna Sheet URL connect karo.
6. **Profile → Arav Arena → Create arena**.
7. **Copy invite code** karke members ko do.

Script badalne par: **Deploy → Manage deployments → Edit → New version**.

## Member join
1. App kholo, naam aur number se profile banao.
2. **Profile → Arav Arena → Join with invite code**.

## Roles
| Kaam | Admin | Moderator | Visitor |
|---|---|---|---|
| Tables dekhna | ✅ | ✅ | ✅ |
| Table, registration, room banana | ✅ | ✅ | ❌ |
| Room kholna | ✅ | ✅ | Room ID se |
| Delete | ✅ | ❌ | ❌ |
| Role dena, member hatana | ✅ | ❌ | ❌ |

Roles ke rules shared (synced) data par lagte hain. Visitor apne phone par local table bana sakta hai, par wo share nahi hoga.

## Features
- Screenshot se result scan (app OCR, ya Google API on/off)
- Lobby screenshot save
- Follow / subscribe task ka screenshot verify (internet chahiye, 100% pakka nahi)
- Event page par team name ya slot number se search

## Dhyan rakho
- Invite code aur Sheet sirf bharose wale logon ko do.
- Data share karne ke liye internet chahiye. Sync lagbhag har 25 second mein hota hai.
- App ki file mein `CONFIG.sid` mein ek default backend ID likhi hai. File public karne se pehle use check karo.
- Apna backup lete raho (Profile → Backup).
