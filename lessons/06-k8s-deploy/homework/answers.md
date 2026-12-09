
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

בונוס ד12 - livenessProbe:
עם readiness בלבד: כש-backend נתקע (רץ אבל לא עונה), בדיקת ה-readiness נכשלת וה-pod יוצא מה-endpoints, כך שה-Service מפסיק לשלוח אליו בקשות. אבל אף אחד לא מפעיל אותו מחדש, אז הוא נשאר תקוע עד שמישהו יתערב ידנית.
עם liveness: אחרי 3 כישלונות ברצף (failureThreshold) ה-kubelet מפעיל מחדש את ה-container, ה-backend עולה תקין, עובר readiness וחוזר לקבל בקשות לבד.
אסור ש-liveness יבדוק את postgres: אם postgres נופל לדקה, כל ה-backends ייכשלו ב-liveness ויופעלו מחדש שוב ושוב, למרות שהם עצמם תקינים - וזה רק מעמיס על המערכת בדיוק כשהיא חלשה. liveness בודק רק שהתהליך עצמו חי; readiness יכול לבדוק תלויות. לכן /health של backend מחזיר ok בלי לפנות למסד.

בונוס ד11 - frontend מ-multi-stage:
כששיניתי את ה-image ל-shoplist-frontend:multi והרצתי apply, ה-Deployment עשה rolling update: יצר ReplicaSet חדש ו-pod חדש (ContainerCreating), ורק אחרי שה-pod החדש היה Running, ה-pod הישן עבר ל-Terminating ונמחק. ב-rollout history רואים עכשיו revision 2. בתחתית הדף מופיעה השורה Build: <תאריך>, שמגיעה מ-build.js בשלב המטבח.
האם הייתה שנייה שהאפליקציה לא עבדה? כמעט לא - ה-pod הישן המשיך לשרת עד שהחדש עלה. אבל בקשה אחת שנשלחה בדיוק ברגע ההחלפה קיבלה תשובה ריקה: ל-frontend אין readinessProbe, אז Kubernetes מחשיב את ה-pod החדש כמוכן מיד כשה-container עולה, ומוחק את הישן לפני שכל הרשת התעדכנה. readinessProbe ל-frontend היה מקטין את החלון הזה.
