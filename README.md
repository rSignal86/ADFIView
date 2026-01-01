# ADIView – ADIF QSO Viewer & Exporter

**ADIView** is a small, standalone HTML tool that lets you open and view ADIF files (amateur radio log files) directly in a web browser – no installation required.

### Purpose
Instead of manually searching through a large ADIF file (often thousands of lines of tags) to find a specific QSO, ADIView provides:
- A clear, readable table of all QSOs
- Sorting by date/time (newest or oldest first), mode, country or callsign
- Ability to highlight a single row so you can easily follow it while scrolling horizontally or vertically
- Simple export to spreadsheet formats for printing or further analysis in Excel or LibreOffice

It is designed to make it quick and comfortable to locate a particular contact or get an overview of your log.

### Features
- Upload ADIF file (.adi / .adif)
- Sorting options:
  - Date/time (newest first)
  - Date/time (oldest first)
  - Mode
  - Country
  - Callsign
- Row highlighting: click any QSO row to mark it (stays visible while scrolling)
- Dark mode toggle
- Export to:
  - XLSX (modern Microsoft Excel)
  - XLS (older Excel format)
  - ODS (LibreOffice Calc / OpenOffice)
  - CSV (comma-separated)
  - TXT (tab-separated text)

### How to use
1. Save the file as `ADIView.html`
2. Open it in any modern web browser (Chrome, Edge, Firefox, Safari, …)
3. Click "Choose File" and select your .adi or .adif file
4. The table appears automatically – sort, scroll, click rows to highlight
5. Use one of the export buttons to save the data in your preferred format

### Requirements
- Just a web browser (works offline after the page has loaded once)
- Uses SheetJS library from CDN for spreadsheet exports

### ScreenShots
![Image alt](https://github.com/rSignal86/ADFIView/blob/main/screenshots/BeforeView.png)
![Image alt](https://github.com/rSignal86/ADFIView/blob/main/screenshots/AfterView.png)

Created for radio amateurs who want a fast, visual way to browse their log without heavy logging software.

73!  
Good hunting in your log!
