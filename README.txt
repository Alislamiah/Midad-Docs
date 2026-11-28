Midad Doc
=========
Files: index.html, signin.html, signup.html, editor.html, documents.html, settings.html.
Place your icon file named exactly Midad.png in this same folder.

Run on a static HTTPS host (for example GitHub Pages). Firebase Authentication:
1. Enable Email/Password in Firebase Authentication.
2. Enable GitHub provider and configure its OAuth callback URL in GitHub and Firebase.
3. Add your hosting domain to Firebase Authentication > Settings > Authorized domains.

Important:
- This starter stores document contents in browser LocalStorage, separately per Firebase UID.
  It does NOT sync documents between devices and clearing browser data can remove them.
- The DOCX button currently exports Word-compatible HTML with a .doc extension, not a fully
  standards-compliant .docx package. PDF is provided through the browser print dialog.
- For production-grade DOCX import/export, cloud sync, collaboration, and robust pagination,
  additional libraries and a database/storage backend are required.
