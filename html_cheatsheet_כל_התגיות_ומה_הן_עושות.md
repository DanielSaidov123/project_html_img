# HTML – מדריך מלא עם הסבר לכל תגית

המדריך הזה מסביר את התגיות המרכזיות ב‑HTML – מה כל אחת עושה בדף ואיך משתמשים בה.
מתאים ללמידה מסודרת ולחזרה לפני מבחן.

---

## 🧱 מבנה בסיסי של דף
```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>My Page</title>
  </head>
  <body>
  </body>
</html>
```
- `<!doctype html>` – מודיע לדפדפן שזה דף HTML מודרני.
- `<html>` – העטיפה של כל הדף.
- `<head>` – מידע על הדף (לא מוצג למשתמש).
- `<meta charset>` – קובע קידוד תווים (עברית/אנגלית).
- `<title>` – הכותרת בלשונית הדפדפן.
- `<body>` – כל מה שמוצג למשתמש.

---

## 📝 טקסט וכותרות
```html
<h1>Title</h1>
<h2>Subtitle</h2>
<p>Paragraph</p>
<br />
<hr />
```
- `<h1>`–`<h6>` – כותרות ברמות שונות.
- `<p>` – פסקה של טקסט.
- `<br>` – ירידת שורה.
- `<hr>` – קו מפריד.

---

## 🔗 קישורים
```html
<a href="page.html">Link</a>
```
- `<a>` – יוצר קישור.
- `href` – היעד שאליו עוברים בלחיצה.

---

## 🖼️ תמונות ומדיה
```html
<img src="img.jpg" alt="image" />
<audio controls></audio>
<video controls></video>
```
- `<img>` – מציג תמונה.
- `src` – מקור הקובץ.
- `alt` – טקסט חלופי לתמונה.
- `<audio>` – נגן שמע.
- `<video>` – נגן וידאו.
- `controls` – מציג כפתורי שליטה.

---

## 📦 חלוקה וסידור
```html
<div></div>
<span></span>
<header></header>
<nav></nav>
<main></main>
<section></section>
<article></article>
<footer></footer>
```
- `<div>` – קופסה כללית.
- `<span>` – עטיפה לטקסט קטן.
- `<header>` – אזור עליון של הדף/חלק.
- `<nav>` – תפריט ניווט.
- `<main>` – התוכן המרכזי.
- `<section>` – חלק בדף.
- `<article>` – תוכן עצמאי.
- `<footer>` – אזור תחתון.

---

## 📋 רשימות
```html
<ul>
  <li>Item</li>
</ul>

<ol>
  <li>Item</li>
</ol>
```
- `<ul>` – רשימה לא ממוספרת.
- `<ol>` – רשימה ממוספרת.
- `<li>` – פריט ברשימה.

---

## 🧾 טפסים
```html
<form>
  <input type="text" />
  <input type="password" />
  <input type="email" />
  <button>Send</button>
</form>
```
- `<form>` – עוטף טופס.
- `<input>` – שדה קלט.
- `type` – סוג השדה.
- `<button>` – כפתור שליחה.

---

## 🗺️ הטמעה
```html
<iframe src="https://..."></iframe>
```
- `<iframe>` – מציג אתר, מפה או וידאו בתוך הדף.

---

זהו מדריך HTML עצמאי, מסודר וברור ללמידה.

