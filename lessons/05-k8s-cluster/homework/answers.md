

| רכיב | איפה הוא רץ (הנהלה / כל node) | מה הוא עושה, במשפט אחד | אנלוגיה |
|---|---|---|---|
| API server | control plane |מקבל את הבקשות בודק שהן תקינות ומכניס |המשרד שמקבל את ההזמנות   |
| etcd |control plane  | מסד הנתונים של נתוני הcluster |רשימת ההזמנות   |
| scheduler |control plane | מחליט באיזה node ליצור pod חדש | הסדרנית |
| controller manager | control plane | בודק אם יש שוני בין הנדרש למה שמתבצע בפועל, ומתקן | אחראי ראשי |
| kubelet | node | בודק אם שובצו לnode שלו משימות חדשות, מריץ אותם, ומדווח שהnode חי | אחראי מטבח |
| container runtime | node | מריץ את הקונטיינרים לפי הimages  | תנור |
| kube-proxy | node  | דואג שהבקשה תגיע לnode המסוים| שליח |
| coredns | cluster | לתרגם את הכתובות הפנימיות בקלאסטר לכתובות שמאפשרות תקשורת | מדריך טלפונים עם כל הסניפים |

חלק ב
1.   1. kubectl שולח את הבקשה ל-API server, שבודק אותה.
 2. ה-API server רושם ב-etcd שהמצב הרצוי הוא 4.
   3. controller manager רואה 2 מתוך 4 ויוצר 2 pods חדשים.
   4. scheduler משבץ כל pod חדש ל-node שיש בו מקום פנוי
   5. kubelet של כל node רואה מה שובץ אליו, ומבקשת מה-container runtime להריץ את הקונטיינר.
   6. ה-kubelet מדווחת ל-API server שה-pod ב-Running, ועכשיו יש 4 מתוך 4.

2. כשcontainer נופל kubelet מרים אותו על אותו pod. כשהpod נמחק controller manager מזהה את זה ויוצר אותו מחדש.

3. הpods נוצרים מחדש על nodes אחרים
אם המחשב נכבה אז כל המערכת נפלה כי הכל מקומי ואין node אחר להעביר אליו את הפודים

4. imagePullPolicy:Never לא יעבוד כי זה נותן הוראה לא להוריד את הimage מהאינטרנט כי הוא מקומי, וזה נכון רק לפרויקט מקומי של הכיתה ולא לההעלאה לענן
NodePort: לא יעבוד כי הוא מתאים לגישה על אותו מחשב דרך לוקלהוסט, ובענן הגישה היא דרך loadbalancer 

5. kubectl run יוצר פוד בודד בלי deployment ואין replicaSet שמגדיר מה המצב הרצוי ולכן controll manager לא יודע שצריך לתקן. בweb הפוד נוצר מdeployment שמוגדר בו הreplicas והcontroll manager מתקן. 
בשביל שstats יחזור צריך ליצור deployment.

