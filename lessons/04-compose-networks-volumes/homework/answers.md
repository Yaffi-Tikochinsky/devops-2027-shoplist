יפי טיקוצינסקי



תשובות:
1. stats פונה ל-backend ישירות לפי שם ה-service, בכתובת http://backend:5000 (מה-BACKEND_URL). שניהם באותה רשת ש-Compose יצר, ושם ה-service הוא הכתובת, אז לא צריך ports.
הדפדפן לא מגיע ל-backend ישירות: הוא מכיר רק את frontend (פורט 8080), ו-nginx מעביר בקשות של /api/ ל-backend בתוך הרשת.

2. אחרי down ואז up המוצרים נשארים: down מוחק את הקונטיינרים והרשת, אבל לא את ה-named volume postgres-data, ובו נשמרים הנתונים.
אם כותבים -v המוצרים נמחקים, כי זה מוחק גם named volumes (אבל bind mount לא נמחק כי הוא קובץ מקומי של המחשב ולא של דוקר)

3.bind mount, כי בצד שמאל יש נתיב של קובץ במחשב (מתחיל ב-../) ולא שם של volume.
אם נשנה את init.sql אחרי שהמסד כבר נוצר - לא יקרה כלום, גם אחרי down ו-up. postgres מריץ את הקבצים ב-docker-entrypoint-initdb.d רק כשתיקיית הנתונים ריקה, כלומר בפעם הראשונה. ה-named volume עדיין מלא, אז הסקריפט לא רץ שוב. כדי שהשינוי ייכנס צריך down -v (מוחק את הנתונים) ואז up.

4.שם הרשת של compose: docker_default (לא הוגדרה רשת ולכן הוא יצר רשת ברירת מחדל)
volume:docker_postgres-data
(זה השם שהוגדר בקובץ)
הקידומת docker נבחרת כברירת מחדל כי זה שם התיקיה

5.nginx על alpine , קבצים מתיקיית הdist שנוצרה בהרצת build.js, קובץ nginx.conf, וקבצי הindex.html style.css app.js
אין node.js וbuild.js
אין cmd כי יש אותו בnginx:alpine שהאימג' שלנו יורש ממנו
stats לא צריך multi stage כי צריך את הnode גם בזמן ריצה וא"א לבנות מראש ולחסוך כלים


6.גודל הkitchen: 62.6mb
גודל הmulti: 26.4mb
גודל ה single: 26.1mb
(התייחסתי לcontent size)
multi וsingle כמעט באותו גודל כי קבצי הבניה של multi לא נכנסים לimage 
kitchen הרבה יותר גדול כי יש בו את כלי הבנייה


7.נבחרת הבקשה עם הקידומת הארוכה יותר
הבקשה api/products/  מגיעה לbackend כ/products כי ה/ בסוף גורם לnginx להחליף את הנתיב /api/ ב /. אם לא היה לוכסן, היה מתקבל נתיב שלא מוכר לbackend והיתה חוזרת שגיאת נתיב (404)