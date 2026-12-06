# MC Redactor
**Offline Python-Based File Redaction Utility**

MC Redactor is a Python-based desktop application that identifies and redacts confidential and personally identifiable information (PII) across multiple file formats.

### Key Features
- **Multi-Format Support:** PDF, Excel, Word, PowerPoint and image files.
- **Sensitive Data Detection:** PAN, TAN, GSTIN, bank account numbers, IFSC codes, email addresses, phone numbers and custom keywords.
- **Flexible Redaction:** Blackout, blank, custom text, labels and partial masking.
- **Preview & Export:** Review detected information before redaction and export.
- **Batch Processing:** Process individual files or entire folders.

### Privacy & Security
- **Completely Offline:** Files are processed locally without cloud uploads or external servers.
- **Zero AI Intervention:** No external AI models or AI services are used for file access or processing. Detection relies on programmed rules and predefined patterns.
- **Original Files Preserved:** Redacted copies are saved separately with `_redacted` appended to their filenames.

---

## Installation (Windows 10 / 11)

1. Extract the ZIP folder to your preferred location.
2. Run `1_INSTALL_FIRST_TIME.bat` (one-time setup; internet required).
   - Install Python 3.12 if prompted and enable **Add Python to PATH**.
3. Run `2_START_MC_REDACT.bat` to launch the application.
4. **Optional:** Run `3_BUILD_EXE.bat` to generate a standalone `MC Redact.exe` (Windows only; approximately 250 MB).

## How to Use

1. **Files:** Add documents or drag and drop files.
2. **Detection Rules:** Enable detection categories and add custom names or keywords.
3. **Replacement:** Select blackout, blank, custom text, labels or X-masking.
4. **Preview & Check:** Scan files, review highlighted information and deselect items to retain.
5. **Redact & Export:** Select the destination and export redacted files, a ZIP archive or a CSV processing log.

## Important Notes

- Always verify preview and exported files before sharing.
- Person and company names generally require manual keyword entry.
- OCR is used for scanned documents and images; poor-quality scans may affect accuracy.
- Normal PDF text is removed, not merely visually covered.
- Images embedded inside Word and PowerPoint files are not scanned.
- Convert legacy formats (`.doc`, `.xls`, `.ppt`, `.rtf`) to supported modern formats before processing.
- Password-protected PDFs must be unlocked before processing.
- Document metadata (author/company) is removed by default through the detection settings.

**MC Redactor | Offline File Redaction Utility**
