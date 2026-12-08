1. מהתיקייה הראשית של הריפו:
docker build -t greeter:v1 lessons/02-docker-basics/homework/greeter
(-t נותן שם ותגית, והנתיב בסוף הוא התיקייה שבה נמצא ה-Dockerfile)

2. docker run -d -p 9000:8000 --name greeter greeter:v1
(-d מריץ ברקע, 9000 הוא הפורט במחשב ו-8000 הוא הפורט ש-greeter מאזין לו בתוך ה-container)

3. להוסיף -e GREETING=Shalom לפני שם ה-image:
docker run -d -p 9000:8000 --name greeter -e GREETING=Shalom greeter:v1

4. {"message":"Shalom, Rivka!"}

5. CACHED: השלבים שלפני העתקת הקוד - FROM, WORKDIR, COPY requirements.txt ו-RUN pip install. הם לא השתנו, ולכן דוקר משתמש בתוצאה ששמורה ב-cache.
ירוצו מחדש: COPY app.py וכל מה שאחריו. הקובץ השתנה, ומהשלב הראשון שהשתנה ה-cache כבר לא תקף לכל השלבים שאחריו.
בגלל זה מעתיקים את requirements.txt ומתקינים לפני שמעתיקים את הקוד - כך ההתקנה לא חוזרת על עצמה בכל שינוי בקוד.
