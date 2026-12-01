EXAMGUARD 2.1 — OPTIONAL MONITORING UPDATE

This package is based on the ExamGuard 2.0 source ZIP supplied for this update.

WHAT IS NEW
- Lecturer can enable webcam face-presence checks per assessment.
- Lecturer can enable microphone sound-level checks per assessment.
- Both settings are optional and OFF by default.
- Students are told which checks are enabled and must confirm before the browser asks for camera/microphone permission.
- First and second detections display warnings. A third detection pauses the assessment and uses the existing teacher-code + workspace-password approval screen.
- Face detection uses MediaPipe Tasks Vision in the browser. Camera frames are processed on the student's device; frames are not uploaded or stored by ExamGuard.
- Noise monitoring measures sound amplitude in the browser. Audio is not recorded, uploaded or stored.
- If permission is denied, the device is unavailable, or the face-detection library cannot load, the monitored assessment will not start. The student should contact the teacher to disable that setting or resolve the device issue.

IMPORTANT LIMITATIONS
- Face presence is not identity verification and cannot tell whether a student is looking at the screen, attentive, or using another device. A different person's face could be visible.
- Face checks can produce false warnings because of lighting, camera placement, glasses, movement, camera quality or temporary detection failures.
- Sound-level checks cannot identify who made a sound or what caused it. Fans, generators, traffic, nearby conversations and microphone sensitivity can cause false warnings.
- The sound threshold is a simple amplitude threshold, not speech recognition or an AI judgement of cheating.
- Browser monitoring is a classroom deterrent, not proof of misconduct. Teachers should consider the student's circumstances before acting on a warning.
- Camera and microphone access requires a secure HTTPS origin and browser permission. Students need a working webcam/microphone for whichever checks the teacher enables.
- MediaPipe's vision library and model are downloaded from their public CDNs when a monitored test starts, so internet access is required for webcam face checks.
- If a third warning occurs, the assessment pauses and requests teacher approval. The existing five-minute pause timeout still applies and may submit the attempt if no teacher approves in time.
- Monitoring warning counts are held in the student's current browser session; they are not an auditable disciplinary record.

EXISTING FEATURES PRESERVED
- Teacher-code/password workspaces and student name + registration number entry.
- Objective, theory and mixed assessments.
- Theory answers and optional image/PDF attachments (maximum 3 MB per file).
- Teacher theory marking and feedback.
- Bulk importer for pasted text, CSV, XLSX, DOCX and selectable-text PDF.
- Test-code removal/reuse, concurrent attempt capacity, question/option shuffling, watermark, calculator and CSV results export.
- Existing focus-loss pause and teacher approval.

SUPABASE
- This update stores the two monitoring switches in the existing `eg_tests.settings` JSONB field. It does not add or alter database tables or functions.
- Keep using the SAME Supabase project already configured in config.js.
- If you already ran schema-v2-migration.sql for ExamGuard 2.0, DO NOT run it again for this update. No new SQL migration is required.
- If that earlier migration was never successfully applied, resolve that first using the original ExamGuard 2.0 setup instructions before deploying this package.
- Never put a Supabase secret/service_role key in config.js or any browser file. The publishable key in config.js is intended for browser use.

PUBLISHING TO VERCEL
1. Extract this ZIP. The website files are inside the ExamGuard-2.0 folder.
2. In Vercel, create a new project and import the GitHub repository containing these files, or deploy the folder using Vercel's supported workflow.
3. If importing a repository, ensure index.html, app.js, style.css and config.js are in the deployed project root (not hidden inside an extra nested folder).
4. For this plain static HTML/CSS/JS site, use no framework preset, no build command, and the root directory containing index.html. Deploy.
5. Vercel will provide an HTTPS *.vercel.app address. Test that address before connecting a custom domain.
6. Keep schema-v2-migration.sql and this README as project documentation; they are not needed by the browser at runtime.

TEST BEFORE REAL USE
1. Open the Vercel URL and confirm the home page loads.
2. Log in to an existing teacher workspace and create an ordinary test with both monitoring options OFF.
3. Create a separate test with webcam monitoring ON, then join using a different browser/device and check permission, face detection, warnings and teacher approval.
4. Repeat with noise monitoring ON in a quiet environment. Test false positives with normal room noise before using it in a class.
5. Test both options together and test denial of permission.
6. Confirm objective grading, theory marking, attachments, results and test-code removal still work.

IMPORTANT GENERAL SECURITY LIMITATIONS
- Student registration numbers are self-entered; there is no university roster verification.
- Focus detection cannot prevent phones, screenshots, external cameras, AI tools or another device.
- Attachments are stored in the Supabase database as encoded data, not Supabase Storage. Keep the 3 MB per-file limit and avoid large classes uploading many high-resolution files.
- The app does not currently provide robust autosave/recovery after refresh or connection loss.
- This is a classroom pilot, not a certified high-stakes exam system. Have the institution review privacy, accessibility, consent, retention and security requirements before using monitoring in formal examinations.

CONFIGURATION
config.js contains the existing Supabase URL and publishable key. Keep this file configured for your existing project. Never expose a service_role key.
