# Linux / Mac Dev Setup

This document describes how I set up my developer environment on Linux. The steps outlined in this document should work on Mac OS X as well.

* Clone repository   
```
$ git clone git@git.assembla.com:bcuinfra.2.git
```

* Switch to the "develop" branch   
```$ git checkout develop```

* Unzip database backup   
```$ gunzip bcupldesign.sql.gz```

* Import the sql file provided into MySQL   
```$ mysql -uUSER -pPASS DB_NAME < db.sql```

* Install dependencies   
```$ composer install```

* Update .env file with your local settings (credentials)
```
$ vim .env

DB_NAME=ncoa
DB_USER=root
DB_PASSWORD=root
DB_HOST=127.0.0.1
WP_HOME=http://localhost:8000
WP_SITEURL=http://localhost:8000/cms
```