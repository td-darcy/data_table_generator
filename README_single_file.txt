DATA TABLE GENERATOR  -  v1.0
=============================

What it does
------------
Builds a ready-formatted Excel template for UPLC / GCMS (and HPLC / NMR)
reaction data tables. You choose the columns, rows and merges, check the live
preview, then download the Excel file and fill in your results.


How to open it
--------------
1. Double-click  data_table_generator_v1.0.html  (Edge or Chrome).
2. No installation and no internet connection are needed.
3. Please open the file from the shared drive. Do not edit it.


How to use it
-------------
1. Pick the instrument. The methods and the detector box update to match
   (e.g. GCMS -> EI/CI HP-5 methods and FID).
2. Choose your variables and outputs. Tick "Include units?" to add units
   to the headings, e.g. Temperature (°C).
3. Set the number of reactions, IPC rows and species. "Edit species names"
   lets you rename Product / SM / impurity columns.
4. Check the preview at the bottom of the page. It updates as you change things.
5. Click the download button to save the Excel template.


Good to know
------------
- Everything runs in your own browser. Nothing you enter is uploaded or sent
  anywhere.
- Your settings are remembered on your own PC, in your browser. If you open
  the tool from a different location or a different browser, you may start
  from the default settings again.
- "Reset settings" returns everything to the defaults.
- If the file opens as lots of text/code instead of the tool, right-click it
  and choose Open with > Microsoft Edge (or Chrome).
- If the download does nothing, check that your browser is not blocking
  downloads from this page, then tell the contact below.


Questions, bugs, suggestions
----------------------------
Contact: [Tom D'Arcy]


Version history
---------------
v1.0   [11-Dec-2026]   First release for the department.


Third-party software
--------------------
Excel export uses ExcelJS 4.4.0 (MIT licence, (c) 2014-2019 Guyon Roche),
included unmodified inside the HTML file. The licence text is shown at the
top of the library code in the file. The tool only creates new workbooks;
it does not open or read other people's Excel files.
