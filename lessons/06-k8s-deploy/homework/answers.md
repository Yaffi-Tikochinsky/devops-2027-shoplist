
1. docker-backend נוצר אוטומטית לפי שם התיקייה, אבל בקוברנטיס כותבים את השם של האימג' בתוך קבצים אחרים ולכן חשוב לדעת אותו
never:מונע מקוברנטיס לנסות להוריד את האימג' מהאינטרנט אלא מורה לו לחפש את זה במחשב
בלי never: כשהתג הוא לא latest, ברירת המחדל היא IfNotPresent - אם האימג' כבר במחשב משתמשים בו, ואם הוא חסר קוברנטיס מנסה להוריד אותו מ-Docker Hub. שם אין אימג' בשם shoplist-backend, ולכן ה-pod נתקע ב-ErrImagePull / ImagePullBackOff. (עם תג latest ברירת המחדל היא Always, והוא היה מנסה להוריד כל פעם ונכשל גם כשהאימג' במחשב.) never מבטיח שתמיד משתמשים באימג' המקומי, ואם הוא חסר מקבלים שגיאה ברורה: ErrImageNeverPull
2.הפקודה: kubectl get secret postgres-secret -n shoplist -o jsonpath="{.data.POSTGRES_PASSWORD}"
התוצאה: c2hvcHBhc3M= 
פיענוח בפקודה: [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String("c2hvcHBhc3M="))
התוצאה: shoppass
זה אומר ש base64 רק מקודד ולא מצפין ומי שיש לו גישה לsecrets יכול לקרוא את הpassword


3. הקובץ האחראי: postgres-pvc.yml הנתונים נשמרים באחסון נפרד שלא נמחק עם הpod
הפקודה שכן מוחקת: 
kubectl delete pvc postgres-pvc -n shoplist

4.backend לא נופל, הבקשות שלו נכשלות עד העליה של postgres ואז מתחילות לעבוד.דואג לזה readinessprobe

5. בדפדפן הנורה של backend הפכה לאדומה
הpods של backend לא נפלו
get endpoint מראה none בendpoint של backend כי הסלקטור לא מצא פוד עם המדבקה backnd

6. pod קורא משתני סביבה רק כשהוא עולה ולכן צריך להפעיל את הפוד מחדש

7. 13 פעמים
בשביל namespace בשם אחר נצטרך לשנות את כולם - עוד 13 פעמים