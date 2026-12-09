יפי טיקוצינסקי - שיעורי בית שיעור 7

ד6 - האפליקציה עדיין עובדת?
כן. ה-pod החדש של backend נתקע ב-ErrImageNeverPull, אבל שלושת ה-pods הישנים של backend המשיכו לרוץ, ו-/api/health החזיר ok ושלושת המוצרים הופיעו.

ד9 - שאלות

1. chart הוא התבנית (האריזה): התיקייה helm/shoplist עם templates ו-values.yaml. release הוא התקנה אחת של ה-chart ב-cluster, עם שם וערכים משלה. בשיעור: מאותו chart הותקן release בשם shop ב-namespace shop, ואפשר להתקין ממנו עוד release (למשל shop2) בלי לשנות את ה-chart.

2. כי ה-namespace לא שייך לתבנית אלא להתקנה: כל release יכול לרוץ ב-namespace אחר. במקום namespace.yml כותבים בכל קובץ namespace: {{ .Release.Namespace }}, והערך מגיע מ-n- בפקודה, ו---create-namespace יוצר אותו.

3. מ-values.yaml. Helm מתחיל מכל ברירות המחדל שב-values.yaml, ו-values-big.yaml רק דורס את מה שכתוב בו (replicas של backend ו-stats). כל השאר, כמו nodePort: 30080, נשאר מ-values.yaml.

4. בזכות ה-rolling update וה-readinessProbe: Kubernetes לא מוחק את ה-pods הישנים עד שה-pod החדש מוכן. ה-pod החדש אף פעם לא עלה, אז הישנים המשיכו לרוץ, וה-Service שלח בקשות רק אליהם.

5. כי Helm לא מוחק היסטוריה: rollback הוא בעצמו שינוי חדש ב-cluster, אז הוא נרשם כ-revision חדש (4, "Rollback to 2") עם התוכן של revision 2. כך רואים בדיוק מה קרה ומתי, ואפשר גם לחזור ל-3 אם רוצים.

6. helm uninstall היה מוחק גם את postgres-pvc, ואיתו את הדיסק עם הנתונים. אחרי התקנה מחדש היה נוצר PVC ריק, ושלושת המוצרים היו נעלמים.

7. כתובת שלא קיימת ב-values מחזירה ערך ריק, ו-Helm לא נותן על זה שגיאה. יצא replicas: ריק, ו-Kubernetes התייחס אליו כאילו לא נכתב והשתמש בברירת המחדל 1. שינוי של backend.replicas לא היה משפיע בכלל. היא הייתה מגלה עם helm template: רואים שורת replicas: ריקה.

8. זיכרון: אם postgres עובר את 512Mi, ה-container נהרג (OOMKilled) ו-Kubernetes מפעיל אותו מחדש. CPU: אם הוא רוצה יותר מליבה אחת, הוא לא נהרג אלא מואט (throttling) ומחכה לתורו. ההבדל: זמן CPU אפשר לחלק ולהגביל בלי לפגוע בנתונים, אבל זיכרון שכבר תפוס אי אפשר לקחת בחזרה, אז הדרך היחידה לשחרר אותו היא להרוג את התהליך.

9. כי גיבוי הוא משימה שצריכה לרוץ, להסתיים, ולחזור לפי שעון. CronJob יוצר כל לילה Job שרץ פעם אחת ומסתיים ב-Completed. Deployment דואג שה-pod תמיד ירוץ: כשהגיבוי היה מסתיים, הוא היה מקים אותו מחדש מיד, והגיבוי היה רץ שוב ושוב בלי הפסקה וממלא את הארונית.
