EMPLOYEES ATTENDANCE SYSTEM - GITHUB BUILD PACKAGE 1.0.4

IMPORTANT: Extract this outer ZIP first. Do not upload this outer ZIP as a single
repository file. GitHub Actions only runs workflow files committed under
.github/workflows/ in the repository.

SETUP:
1. Download and extract Employees_Attendance_System_1_0_4.zip.
2. Upload ALL extracted CONTENTS into the ROOT of your GitHub repository.
   The repository root must contain:
     - EmployeesAttendanceSystem.zip
     - .github/workflows/android.yml
     - README_GITHUB_UPLOAD.txt
3. Commit the files.
4. Open Actions and run Build Employees Attendance System APK.

The workflow detects the project ZIP filename automatically, extracts it (and
nested ZIPs if necessary), locates settings.gradle.kts, builds the APK, and
uploads the APK as a workflow artifact. Keep only one .zip in the repository root.
