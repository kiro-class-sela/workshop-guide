<div dir="rtl">

# חלק 1: ה-Agent Loop

[English](part-1.md)

שואלים את Kiro אותה שאלה פעמיים: פעם על פרויקט שהוא לא מכיר, ופעם אחרי שיש לו קובצי steering. אחר כך מצביעים לו על קובץ, מתכננים שינוי, מבצעים שינוי עם אישור, ומבטלים אותו.

לא מריצים את הפרויקט. אם Kiro מנסה לבנות אותו וה-build נכשל, זה בסדר. ממשיכים.

## לפני שמתחילים

1. פותחים טרמינל ומורידים את ה-repository:

   ```
   git clone https://github.com/kiro-class-sela/roombook-1-start
   ```

2. פותחים את Kiro. בוחרים **File**, ואז **Open Folder...**, ובוחרים את התיקייה `roombook-1-start`.
3. סוגרים כל תיקייה או קובץ אחר שפתוח ב-Kiro.
4. פותחים את חלונית הצ'אט. בתחתית תיבת הצ'אט יש שני תפריטים: הסוכן ומצב ההרשאות. בודקים שהסוכן הוא **Default**.

## צעד 1. Ask

1. שולחים:

   ```
   Who can cancel a booking, and until when?
   ```

2. מחכים לתשובה.
3. מתחת לתשובה קוראים שלושה מספרים, וכותבים אותם בטבלה שבסוף הדף:
   - מספר ה-tool calls
   - **Est. Credits Used**
   - **Elapsed time**
4. מעבירים את העכבר על העיגול הקטן בתחתית תיבת הצ'אט. הוא מציג את **Context Usage**. כותבים את האחוז בטבלה.
5. לוחצים על שורת ה-tool calls כדי לפתוח אותה. מסתכלים מה Kiro חיפש ואילו קבצים הוא קרא.

## צעד 2. Generate

בצעד הזה יוצרים קבצים שנקראים steering. בחלק 2 נסביר מה הם. כרגע רק שימו לב מה הם משנים.

1. פותחים את חלונית Kiro בסרגל הצד (הסמל של Kiro).
2. מעבירים את העכבר על **AGENT STEERING & SKILLS**. מימין מופיע **+**. לוחצים עליו.

   זה ה-**+** של AGENT STEERING & SKILLS, לא של SPECS.

3. ברשימה שנפתחת בוחרים **Project steering files**.
4. מחכים ש-Kiro יסיים. עכשיו יש שלושה קבצים ב-`.kiro/steering`: `product.md`, `tech.md` ו-`structure.md`.
5. פותחים את `product.md` וקוראים אותו. אחר כך סוגרים אותו.

## צעד 3. Ask again

1. לוחצים על ה-**+** בראש חלונית הצ'אט. נפתחת לשונית בשם **New Session**.
2. שולחים את אותה שאלה:

   ```
   Who can cancel a booking, and until when?
   ```

3. מעל התשובה מופיע **Included Steering**, עם שלושת הקבצים.
4. כותבים את שלושת המספרים בטבלה, ומשווים לצעד 1.
5. מעבירים שוב את העכבר על העיגול הקטן. עכשיו **Steering files** תופס חלק מה-context.

## צעד 4. Point

נשארים באותו session.

1. בתיבת הצ'אט מקלידים `#`.
2. בתפריט בוחרים **File**.
3. מקלידים `JsonBookingRepository` ובוחרים את `JsonBookingRepository.cs`.
4. אחריו מקלידים את השאלה ושולחים:

   ```
   How are bookings saved?
   ```

5. מסתכלים על התשובה. יש בה פרטים שנמצאים רק בקובץ הזה.

## צעד 5. Plan

נשארים באותו session.

1. פותחים את תפריט הסוכנים בתחתית תיבת הצ'אט ובוחרים **Plan**.
2. שולחים:

   ```
   Plan how to let a booking request equipment, such as a projector.
   ```

3. Kiro קודם חוקר את הקוד. זה לוקח בערך דקה.
4. Kiro שואל כמה שאלות. עונים כרצונכם. תשובה קצרה כמו `1a, 2a, 3b` מספיקה.
5. קוראים את התוכנית. בודקים שאף קובץ בפרויקט לא השתנה.

לא מבקשים מ-Kiro לבצע את התוכנית.

## צעד 6. Change

נשארים באותו session.

1. פותחים את תפריט הסוכנים ובוחרים **Default**.
2. פותחים את תפריט ההרשאות, מימין לתפריט הסוכנים, ובוחרים **Supervised**.
3. שולחים:

   ```
   Add an endpoint that returns one room by its id.
   ```

4. מחכים עד שמופיע **Review changes** בתחתית הצ'אט. עדיין לא מאשרים.

## צעד 7. Review

1. לוחצים **View changes**. קוראים את השינוי ב-`RoomsController.cs`.
2. לוחצים **Accept**.
3. Kiro עשוי לבדוק עכשיו את העבודה שלו, ולנסות לבנות את הפרויקט. אם ה-build נכשל, משאירים את זה.

## צעד 8. Go back

1. בצ'אט, גוללים למעלה אל הבקשה מצעד 6.
2. מעליה יש שורה שכתוב בה **Checkpoint**, ומימין **Restore**. לוחצים **Restore**.
3. קוראים את ההודעה, ולוחצים **Confirm**.
4. פותחים את `RoomsController.cs`. ה-endpoint החדש נעלם. גם הבקשה נעלמה מהצ'אט.

## המספרים שלכם

| | צעד 1, בלי steering | צעד 3, עם steering |
|---|---|---|
| Tool calls | | |
| Est. Credits Used | | |
| Elapsed time | | |
| Context Usage | | |

## אם נתקעתם

מורידים את `roombook-2-start` ופותחים אותו ב-Kiro. יש בו קובצי steering מוכנים. ממשיכים מצעד 4.

```
git clone https://github.com/kiro-class-sela/roombook-2-start
```

## אם אתם עובדים בטרמינל

- מפעילים את Kiro עם `kiro-cli` בתיקיית הפרויקט.
- צעד 2: אין תפריט. שולחים: `Create the foundation steering files for this project: product, tech and structure.`
- צעדים 5 ו-6: מחליפים סוכן עם `/agent`.
- צעד 6: מחליפים מצב הרשאות עם `/permissions`.
- צעד 8: משתמשים ב-`/rewind`. הוא מחזיר את השיחה. הוא לא מחזיר את הקבצים.

</div>
