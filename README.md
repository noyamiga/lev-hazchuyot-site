# אתר לב הזכויות

- `site/` – קבצי האתר שמתפרסמים (Cloudflare Pages, תיקיית פלט: `site`).
- `build_site.py` – בונה את דפי ה-HTML לתוך `site/`. עורכים כאן תוכן ומריצים `python3 build_site.py`.
- `site/assets/` – עיצוב (style.css), סקריפטים (site.js), לוגואים ותמונות.

## להחלפה כשיגיעו הפרטים (ב-build_site.py)
- `PHONE`, `PHONE_TEL` – טלפון
- `WA_NUM` – וואטסאפ בפורמט 972XXXXXXXXX
- `EMAIL` – מייל
