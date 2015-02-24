###Upgrade NPS Points Table in MySQL

DELETE FROM nps.points;  
LOAD DATA LOCAL INFILE '~/desktop/points2b.csv' INTO TABLE nps.points FIELDS TERMINATED BY ',' LINES TERMINATED BY '\r';  
SELECT * FROM nps.points;  

