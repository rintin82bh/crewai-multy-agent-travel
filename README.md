# Smart Trip Planner with CrewAI

## 🎯 מטרה
המערכת בונה מסלול טיול מותאם אישית על בסיס יעד, העדפות משתמש ותקציב, בעזרת שלושה סוכנים (Agents) שמתקשרים זה עם זה.

## 🧠 סוכנים
1. **Travel Research Agent** – אחראי לחקור אטרקציות, מסעדות ובתי מלון.
2. **Logistics Planner Agent** – אחראי לארגן לו"ז יומי בהתאם למרחקים ושעות פתיחה.
3. **Budget Analyzer Agent** – בודק עלויות ומציע גרסאות מותאמות לתקציב.

## 🔧 כלים בשימוש
- **SerperDevTool** – כלי לחיפוש אינטרנטי (מתבסס על API של Google Search).


## 🧬 זיכרון (Memory) והאצלת משימות (Delegation)
- **Travel Research Agent** – זיכרון פעיל (שומר העדפות משתמש).
- **Logistics Planner Agent** – בעל יכולת האצלת משימות (`allow_delegation=True`).
- **Budget Analyzer Agent** – זוכר מידע על מחירים קודמים אך אינו מאציל משימות.
