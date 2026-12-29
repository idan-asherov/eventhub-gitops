<div dir="rtl">

# eventhub-gitops

מקור האמת לפריסת EventHub ב-Kubernetes. ArgoCD (בשלב 4) יסנכרן את הקלאסטר מהמאגר הזה, ולכן כל שינוי במה שרץ עובר כאן, ב-Pull Request.

> סטטוס: כרגע המאגר מכיל רק את קובץ התגים `k8s/images.env`, שה-CI מעדכן. המניפסטים של Kubernetes וה-Application של ArgoCD יתווספו בשלב 4.

## מבנה

- `k8s/` - מניפסטים של האפליקציה (בשלב 4: web, api, db, ingress, backup-cronjob)
- `k8s/images.env` - תגי התמונות הפרוסות
- `argocd/application.yaml` - הגדרת ה-Application של ArgoCD (בשלב 4)

## איך ה-CI מעדכן תג כאן

מאגר האפליקציה (`eventhub-app`) בונה שתי תמונות (`eventhub-api` ו-`eventhub-web`) ודוחף אותן ל-ECR עם תג שהוא ה-commit SHA המלא. אחרי הדחיפה, השלב `Update GitOps` ב-Jenkins מעדכן את התג כאן:

1. קורא את התג הפרוס כעת מ-`k8s/images.env`.
2. אם הקוד של `api` ושל `web` לא השתנה מאז אותו תג, מדלג: שינוי בתיעוד או בהגדרות ה-CI אינו מייצר פריסה חדשה.
3. אחרת יוצר ענף `ci/tag-<SHA קצר>`, מעדכן את `k8s/images.env` ועושה commit.
4. פותח Pull Request וממזג אותו אוטומטית, ואז מוחק את הענף. אם המיזוג נכשל, ה-Pull Request נשאר פתוח לטיפול ידני.

כך נראה הקובץ אחרי עדכון:

    API_TAG=0f7c7ccea83aee7d3c3202c7edbb954820eb476a
    WEB_TAG=0f7c7ccea83aee7d3c3202c7edbb954820eb476a

כדי לדעת איזה קוד רץ, מחפשים את ה-SHA במאגר `eventhub-app` (`git show <SHA>`).

## חוקי עבודה

- `main` מוגן: כל שינוי עובר Pull Request, בלי push ישיר, בלי force push ובלי מחיקה.
- הטוקן שה-CI משתמש בו (`github-gitops`) מוגבל למאגר הזה בלבד, ונשמר רק ב-Credentials של Jenkins.
- אין כאן סודות. ערכים רגישים נשמרים ב-Secret בקלאסטר ולא בגיט.
- לחזרה לפריסה קודמת עושים `git revert` ל-commit של התג, ו-ArgoCD (בשלב 4) מסנכרן את הקלאסטר לגרסה הקודמת.

</div>
