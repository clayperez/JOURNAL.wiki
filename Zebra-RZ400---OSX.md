## Access CUPS from OSX:
http://localhost:631  
Probably need to enable web access via: "cupsctl WebInterface=yes"  

### STEPS FIRST PERFORMED
1. Enabled "cupsctl WebInterface=yes" 
2. Connected USB to RZ400 
3. Turned RZ400 ON  
4. Refreshed CUPS web UI "Add Printers" page (caused Zebra to show up in list of printers to add) 
5. Selected printer and continued. Default settings showed up. 
6. Changed Name field to "RZ400". Left description alone, left sharing on. 
7. Selected "Zebra ZPL Label Printer (en)" from dropdown. 
8. Clicked "Add Printer". 
9. Did not save any changes to the printer default settings. 
10. Changed the CUPS device model from Zebra to Raw (might not be necessary after working through my code).
11. "npm install printer" from the util folder of Rhesus.
12. Print using zebra.js and it worked.

