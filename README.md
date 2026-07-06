# אפיון (Efune) — Turn a Messy Discovery Call into a Priceable AI Project

**The scoping structure I use with real clients, released free.**

הבנייה כבר לא החלק הקשה. האפיון כן.

לקוח אמיתי לא מגיע עם קובץ מסודר בשם "הבעיה שלנו". הוא מגיע עם פוליטיקה, מערכות ישנות, מחלקה שלא מדברת עם השנייה, ומנכ"ל שרוצה לשמוע רק כמה כסף זה חוסך. מי שמגיע עם דמו יפה ומחכה שהלקוח יסביר לו מה לבנות, נשאר ספק. מי שמגיע עם אפיון מדויק, מספר על השולחן ותוכנית אבני דרך, הופך לשותף.

הריפו הזה נותן לכם את המבנה המלא: שאלון תיאום ציפיות שאתם שולחים ללקוח אחרי שיחת היכרות, ממולא מראש מתוך תמלול השיחה, שממנו יוצאים תוכנית פעולה, אבני דרך והצעת מחיר.

## מה יש בפנים

| קובץ | מה זה |
|---|---|
| [`STRUCTURE.md`](STRUCTURE.md) | המבנה המלא של השאלון, בעברית, מוסבר סעיף סעיף. גם בלי Claude Code אפשר להעתיק לגוגל דוקס ולעבוד |
| [`template/efune-form-template.html`](template/efune-form-template.html) | טופס HTML אינטראקטיבי מעוצב (RTL, מובייל), עם placeholders. פורסים ל-Vercel ושולחים ללקוח לינק |
| [`skills/efune/SKILL.md`](skills/efune/SKILL.md) | סקיל ל-Claude Code: מדביקים תמלול שיחת היכרות, מקבלים טופס ממולא מראש ומוכן לשליחה |

## Quick start (Claude Code)

```bash
git clone https://github.com/Yuvalkesh/efune.git
mkdir -p ~/.claude/skills
cp -r efune/skills/efune ~/.claude/skills/
```

ואז בתוך Claude Code:

```
/efune
<מדביקים תמלול או סיכום של שיחת ההיכרות עם הלקוח>
```

מקבלים קובץ HTML ממולא מראש: פרטי החברה, המערכות שעלו בשיחה, ה-Use Cases שהלקוח עצמו הזכיר, וסימון ברור של מה שנשאר להשלמה. פורסים, שולחים, ומחכים לתשובות.

## הפילוסופיה בשלוש שורות

1. **תיאום ציפיות זה לא אפיון מלא.** השאלון קצר בכוונה (10 דקות מילוי). את האפיון האמיתי מובילים אחרי שיוצאים לדרך, בתשלום.
2. **מהלקוח צריך רק שני דברים: את הכאב ואת המערכות.** את הפתרון אתם מביאים.
3. **רוב השדות ממולאים מראש מהשיחה.** לקוח שמקבל טופס ריק לא ממלא אותו. לקוח שמקבל טופס שכבר מכיר את העסק שלו, מתקן ומשלים.

## The flow

```
Discovery call (recorded)
        │
        ▼
/efune  ──►  pre-filled expectations questionnaire (HTML)
        │
        ▼
Client confirms, fixes, fills the gaps (~10 min)
        │
        ▼
You return: action plan + milestones + price quote
        │
        ▼
Short alignment call  ──►  first project
```

## License

MIT. Use it with your clients, change it, ship it. If it lands you a project, tell me: [@Yuvalkesh](https://github.com/Yuvalkesh).

---

Built by [Yuval Keshtcher](https://yuvkesh.onrender.com/about/) · בינה מלאכותית עסקית
