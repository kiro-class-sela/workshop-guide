<div dir="rtl">

# חלק 4: מודל, context ו-credits

[English](part-4.md)

## מה מנסים להבין בסדנה

- שלושה דברים קובעים כמה עולה בקשה: המודל, מה שהסוכן נושא ב-context, וכמה הוא עושה.
- מודל קל יותר יכול לתת את אותה תשובה בפחות credits. בודקים מתי זה נכון.
- ידע שנטען רק כשצריך אותו עולה רק כשמשתמשים בו.

## מה עושים

שואלים את אותה שאלה שלוש פעמים. בכל פעם משנים דבר אחד, ומודדים.

## לפני שמתחילים

**אם אתם ממשיכים בתיקייה שלכם:** אין מה להכין. משתמשים בקובץ ה-steering `booking-rules` מחלק 2.

**אם אתם מתחילים מה-repository:**

```
git clone https://github.com/kiro-class-sela/roombook-4-start
```

## השאלה

בשאלה הזו משתמשים בצעדים 1 ו-2. היא לא משנה אף קובץ.

```
Explain how a weekly series is booked, from the HTTP request to the JSON file. List every class it passes through, in order, and what each one checks.
```

## צעד 1. Measure

1. פותחים session חדש (ה-**+** בראש חלונית הצ'אט).
2. בודקים את התפריטים בתחתית תיבת הצ'אט: המודל הוא **Auto**, והסוכן הוא **Default**.
3. שולחים את השאלה.
4. כותבים את המספרים בטבלה שבסוף הדף:
   - **Est. Credits Used** ו-**Elapsed time**, מתחת לתשובה.
   - **Context Usage**: מעבירים את העכבר על העיגול הקטן בתחתית תיבת הצ'אט.

## צעד 2. מודל קל יותר

1. פותחים session חדש.
2. פותחים את תפריט המודלים, איפה שכתוב **Auto**. ליד כל מודל יש מכפיל. בוחרים מודל עם מכפיל נמוך יותר.
3. שולחים את אותה שאלה.
4. כותבים את אותם מספרים.

### שימו לב

- בכמה השתנו ה-credits? בכמה השתנה הזמן?
- האם Context Usage השתנה?
- קראו את שתי התשובות. האם הזולה טובה מספיק לשאלה הזו?

מחזירים את המודל ל-**Auto** לפני הצעד הבא.

## צעד 3. Context שנטען רק כשצריך

### המצב

קובץ ה-steering `booking-rules.md` נטען בכל session, גם כשהשאלה לא קשורה לחוקי ההזמנה.

### מה עושים

מבקשים מ-Kiro בצ'אט, במילים שלכם, לשנות את הקובץ כך שייטען רק כש-Kiro עובד על קובצי הקוד של `RoomBook.Core`.

### מה לבדוק

בקובץ: פותחים את `.kiro/steering/booking-rules.md`. בראש הקובץ כבר לא כתוב `inclusion: always`.

בהרצה. פותחים session חדש לכל בקשה, ולא מצרפים קובץ עם `#`.

| מה שולחים | מה צריך לראות |
|---|---|
| `Which rooms have a projector?` | `booking-rules.md` לא מופיע ב-**Included Steering** |
| `What does BookingRules.cs check?` | Kiro קורא את הקובץ. מיד אחרי **Read File** מופיע **Included Steering** שני, עם `booking-rules.md` |

הקובץ נטען כש-Kiro עצמו קורא קובץ שמתאים. צירוף של הקובץ עם `#` לא טוען אותו.

## המספרים שלכם

| | צעד 1, Auto | צעד 2, מודל קל |
|---|---|---|
| מודל | Auto | |
| Est. Credits Used | | |
| Elapsed time | | |
| Context Usage | | |

## אם נתקעתם

מורידים את `roombook-5-start` ופותחים אותו ב-Kiro. קובץ ה-steering כבר מוגדר להיטען רק כשצריך.

```
git clone https://github.com/kiro-class-sela/roombook-5-start
```

</div>
