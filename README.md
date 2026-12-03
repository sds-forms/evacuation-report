# SDS evacuation-route inspection report

A one-page tool for the weekly (Thursday) inspection of emergency evacuation routes.
Open the page, fill in the details, add the week's photos to the fixed slots, and save the report as a PDF.

- Live: https://sds-forms.github.io/evacuation-report/
- Everything runs in the browser. Photos and text stay on the device; nothing is uploaded.
- Text fields and slot captions are remembered on the device between weeks; photos are not.
- "שליחת הדוח" builds the PDF in the page (modern-screenshot + jsPDF, bundled in `vendor.js`) and opens the phone's share sheet, so Outlook opens with the PDF attached.
