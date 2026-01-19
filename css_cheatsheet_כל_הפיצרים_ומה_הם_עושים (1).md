# CSS – מדריך מלא עם הסבר לכל פקודה

המדריך הזה מסביר **כל פקודת CSS** שמופיעה – מה היא עושה בפועל בדף.

---

## 🎨 צבעים ורקעים
```css
color: red;
background-color: #222;
background-image: url(img.jpg);
background-size: cover;
background-position: center;
background-repeat: no-repeat;
```
- `color` – קובע את צבע הטקסט של האלמנט.
- `background-color` – קובע צבע רקע לאלמנט.
- `background-image` – שם תמונה כרקע לאלמנט.
- `background-size: cover` – גורם לתמונה למלא את כל השטח גם אם היא נחתכת.
- `background-position: center` – ממקם את התמונה במרכז.
- `background-repeat: no-repeat` – מונע חזרה (שכפול) של התמונה.

---

## 🅰️ טקסט ופונטים
```css
font-family: Arial, sans-serif;
font-size: 16px;
font-weight: bold;
font-style: italic;
text-align: center;
text-decoration: underline;
line-height: 1.5;
letter-spacing: 2px;
```
- `font-family` – קובע את סוג הפונט.
- `font-size` – גודל הטקסט.
- `font-weight` – עובי האותיות (רגיל / מודגש).
- `font-style` – סגנון כמו נטוי.
- `text-align` – יישור הטקסט (שמאל / ימין / מרכז).
- `text-decoration` – קו תחתון / קו חוצה וכו'.
- `line-height` – רווח בין שורות.
- `letter-spacing` – רווח בין אותיות.

---

## 📦 מודל הקופסה (Box Model)
```css
width: 200px;
height: 100px;
padding: 10px;
margin: 20px;
border: 2px solid black;
box-sizing: border-box;
```
- `width` – רוחב האלמנט.
- `height` – גובה האלמנט.
- `padding` – רווח פנימי בין התוכן למסגרת.
- `margin` – רווח חיצוני בין אלמנטים.
- `border` – מסגרת סביב האלמנט.
- `box-sizing: border-box` – גורם לכך שה־padding וה־border ייכללו בתוך הרוחב שהגדרת.

---

## 📐 מיקום ופריסה
```css
position: static | relative | absolute | fixed | sticky;
top: 10px;
left: 20px;
z-index: 5;
```
- `position` – קובע איך האלמנט ממוקם בדף:
  - `static` – ברירת מחדל.
  - `relative` – ניתן להזזה יחסית לעצמו.
  - `absolute` – ממוקם יחסית לאבא הקרוב.
  - `fixed` – נשאר קבוע במסך.
  - `sticky` – מתנהג רגיל ואז "נדבק".
- `top`, `left` – הזזה של האלמנט מהמיקום שלו.
- `z-index` – מי מעל מי (שכבות).

```css
display: block | inline | inline-block | none | flex | grid;
```
- `block` – תופס שורה שלמה.
- `inline` – בתוך השורה.
- `inline-block` – כמו inline אבל עם רוחב וגובה.
- `none` – מסתיר את האלמנט.
- `flex` – פריסה חכמה בשורה/עמודה.
- `grid` – פריסה בטבלה.

---

## 🔁 Flexbox
```css
display: flex;
flex-direction: row | column;
justify-content: center;
align-items: center;
gap: 10px;
```
- `display: flex` – מפעיל Flexbox.
- `flex-direction` – קובע אם האלמנטים בשורה או עמודה.
- `justify-content` – יישור בציר הראשי.
- `align-items` – יישור בציר המשני.
- `gap` – רווח בין פריטים.

---

## 🧱 Grid
```css
display: grid;
grid-template-columns: 1fr 1fr 1fr;
grid-template-rows: auto;
gap: 20px;
```
- `display: grid` – מפעיל Grid.
- `grid-template-columns` – יוצר עמודות.
- `grid-template-rows` – יוצר שורות.
- `gap` – רווח בין התאים.

---

## 🖱️ אינטראקציה
```css
cursor: pointer;
user-select: none;
pointer-events: none;
```
- `cursor` – משנה את סמן העכבר.
- `user-select` – מונע סימון טקסט.
- `pointer-events` – חוסם לחיצות.

```css
button:hover { background: red; }
input:focus { border-color: blue; }
```
- `:hover` – כשהעכבר מעל האלמנט.
- `:focus` – כשהאלמנט פעיל (קלט).

---

## 🌊 אנימציות
```css
transition: all 0.3s ease;
```
- `transition` – הופך שינוי לאנימציה חלקה.

```css
@keyframes fade {
  from { opacity: 0; }
  to { opacity: 1; }
}

.box { animation: fade 1s; }
```
- `@keyframes` – מגדיר שלבי אנימציה.
- `animation` – מפעיל את האנימציה.

---

## 🧠 סלקטורים
```css
p {}
#id {}
.class {}
div p {}
a:hover {}
* {}
```
- `p` – בוחר תגית.
- `#id` – בוחר לפי id.
- `.class` – בוחר לפי class.
- `div p` – כל p בתוך div.
- `a:hover` – מצב של אלמנט.
- `*` – הכל.

---

## 📱 רספונסיביות
```css
@media (max-width: 600px) {
  body { background: black; }
}
```
- `@media` – חוקים למסכים שונים.
- `max-width` – כשהמסך קטן מהערך.

---

## ✨ אפקטים
```css
border-radius: 12px;
box-shadow: 0 4px 10px #000;
opacity: 0.7;
overflow: hidden;
```
- `border-radius` – פינות עגולות.
- `box-shadow` – צל.
- `opacity` – שקיפות.
- `overflow` – מה קורה לתוכן שיוצא מהקופסה.

