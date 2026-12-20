# BizTrack CRM Dashboard

A static, browser-based CRM and business management dashboard.

## Deploy to Vercel

1. Extract this ZIP file.
2. In Vercel, choose **Add New → Project**.
3. Import a Git repository containing these files, or use Vercel's CLI from this folder.
4. Keep the project as a static site. No build command or output directory is required.
5. Deploy. Vercel will serve `index.html` from the project root.

## Notes

- The dashboard includes sample/demo records and seeds them automatically on first launch when the browser workspace is empty.
- Records are stored in the visitor's browser using LocalStorage. This version has no server database, login, or cross-device synchronization.
- Chart.js and Font Awesome are loaded from public CDNs, so those visual assets require an internet connection.
