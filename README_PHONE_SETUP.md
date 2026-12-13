# EduCore: phone-first APK starter

This is the first UI/build scaffold, not the finished tuition-management app.
The current sign-in screen is a visual placeholder. It does NOT authenticate users.
Firebase Authentication, Firestore security rules, teacher approval, attendance,
fees, homework, notices and reports must be implemented and tested before real use.

## Build APK using an Android phone and GitHub

1. Download and extract this ZIP on your phone.
2. Sign in to GitHub in your phone browser and create a new repository named `educore`.
3. Upload the extracted project files and folders to that repository. Make sure
   `.github/workflows/build-apk.yml` is included.
4. Open the repository's **Actions** tab.
5. Select **Build EduCore APK** and tap **Run workflow**.
6. When the workflow finishes successfully, open that run, scroll to **Artifacts**,
   and download `educore-release-apk`.
7. Extract the artifact ZIP. It contains `app-release.apk`.

## Important
- GitHub Actions free minutes/usage are subject to GitHub's current plan limits.
- Keep the repository private if you do not want the source public.
- Do not add passwords, API keys, or Firebase private service-account files to GitHub.
- The APK from this starter is only a UI prototype. Do not use it for real student data.
