# Cross Domain bullshit

### jQuery.getJSON and Google Spreadsheets  
jQuery.getJSON wasn't returning ANYTHING in Safari or Firefox, but worked in Chrome.

**THE PROBLEM**  
The following code did not work:

`var url = 'http://spreadsheets.google.com/feeds/worksheets/' + spreadsheetID + '/public/basic?alt=json';`
`jQuery.getJSON(url, function(data){ /*DO STUFF WITH RESULT*/ });`

Worked fine in Chrome, but failed in Safari and Firefox (and probably elsewhere too). The issue had to do with no &callback=? being applied. I got lost when I first tried to include &callback=someFunctionName not realizing the significance of the ? in place of a function call.

**THE SOLUTION**

`var url = 'http://spreadsheets.google.com/feeds/worksheets/' + spreadsheetID + '/public/basic?alt=json&callback=?';`
`jQuery.getJSON(url, function(data){ /*DO STUFF WITH RESULT*/ });`

***
