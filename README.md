# CipherJournal

A production-quality, single-file PHP web application for documenting your cybersecurity learning journey — CTFs, HTB/THM rooms, labs, machines, modules, and courses — as polished, searchable, exportable reports.

**Author:** Vineet Pratap Singh ([@psvim](https://github.com/psvim))
**Repository:** `github.com/psvim/cipherjournal`

---

## Features

- **One file, zero frameworks.** `index.php` contains all PHP, HTML, CSS, and JavaScript. Only dependency: PHP + MySQL/MariaDB.
- **Guided installer** that provisions the database schema and admin account, then locks itself.
- **Secure authentication**: hashed passwords, CSRF protection, session regeneration, idle timeout, brute-force rate limiting, secure/HttpOnly/SameSite cookies, and an encrypted "remember me".
- **60+ structured report fields** across Basic Info, Learning Information, Knowledge Notes, Cybersecurity Documentation, and Revision — all driven by one field-metadata array so the form, database schema, view, and export all stay in sync.
- **Notion-style rich text editor** (bold/italic/underline, headings, lists, quotes, code blocks, links, undo/redo, keyboard shortcuts, basic Markdown-paste conversion) for the long-form fields.
- **Auto-save** every 8 seconds via AJAX, so drafts are never lost.
- **Dashboard** with live stats, recent activity, and category breakdown.
- **Full-text + filtered search** across titles, tags, platforms, commands, tools, and notes.
- **Report viewer** with sticky table of contents, collapsible sections, syntax-highlighted code (highlight.js), print/PDF mode, and Markdown/HTML export.
- **Secure file uploads** for screenshots/attachments (MIME + extension allow-list, random filenames, size caps, execution-denied upload directory).
- **Cream / navy / gold** visual theme, Noto Sans typography, fully responsive.

## Requirements

- PHP 8.0 or newer with the `pdo_mysql`, `dom`, and `fileinfo` extensions (all standard on most hosts).
- MySQL 5.7+ or MariaDB 10.3+.
- A web server (Apache, Nginx+PHP-FPM, or even `php -S` for local testing).

## Installation

1. Upload `index.php` to your web root (or a subfolder).
2. Visit the file in your browser. Since no `cj_config.php` exists yet, you'll see the **Installation Wizard**.
3. Enter your database host, database name, database username/password, and choose an admin username/password.
4. The app creates all required tables (`users`, `reports`, `attachments`, `login_attempts`, `activity_log`) automatically, hashes your admin password, and writes `cj_config.php` next to `index.php`.
5. You're redirected to the login page. The installer will not run again unless `cj_config.php` is deleted.

> **Important:** Make sure the web server user can write to the application directory (to create `cj_config.php` and the `cj_uploads/` folder) during installation.

## Security Notes

- All database access goes through PDO prepared statements — no string-concatenated SQL anywhere.
- Rich text fields are sanitized server-side with an allow-list HTML parser (DOMDocument) before being stored, blocking `<script>`, event-handler attributes, and `javascript:` URIs.
- Security headers (CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, HSTS on HTTPS) are sent on every response.
- Uploaded files are renamed to random hex strings, validated by both extension and real MIME type (via `finfo`), size-capped at 10MB, and stored in `cj_uploads/` with an `.htaccess` that denies PHP execution.
- `cj_config.php` contains your database credentials — keep it outside version control (see `.gitignore` suggestion below) and ensure your web server does not serve raw `.php` source.

## Suggested `.gitignore`

```
cj_config.php
cj_uploads/
```

## Exporting

- **Markdown / HTML**: from any report's view page, use "Export MD" / "Export HTML" to download a clean, portable copy.
- **PDF**: use the "Print / PDF" button, which opens your browser's print dialog with a print-optimized stylesheet — choose "Save as PDF" as the destination.

## License

This project is provided as-is for personal use. Adapt freely for your own learning journal.
