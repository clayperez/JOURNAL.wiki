# Cross Domain bullshit

### jQuery.getJSON and Google Spreadsheets.

The following code:
`var url = 'http://spreadsheets.google.com/feeds/worksheets/' + spreadsheetID + '/public/basic?alt=json&callback=?';`
`		jQuery.getJSON(url, function(data){`
Worked fine in Chrome, but failed in Safari and Firefox (and probably elsewhere too). The issue had to do with no &callback=? being applied. I got lost when I first tried to include &callback=someFunctionName not realizing the significance of the ? in place of a function call.