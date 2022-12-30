# Loose Notes
MYSQL mysql -u USERNAME -p

show databases;

SETTING TIMEZONES

o Get timezone = SELECT @@global.time_zone, @@session.time_zone;

o Get timestamp = SELECT CURRENT_TIMESTAMP(); o Set timestamp utc = SET @@session.time_zone='+00:00'; § You can set in my.cnf

o [mysqld]

                             **other variables**

             default_time_zone='+00:00'
-GET PATHS

MySQL import

LOAD DATA LOCAL INFILE 'C:/Groovy/englishData.csv' INTO TABLE original_data

FIELDS TERMINATED BY ','

ENCLOSED BY '"'

LINES TERMINATED BY '\r\n'

IGNORE 1 LINES