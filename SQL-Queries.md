# SQL Queries

## User

### Sign up
```SELECT * FROM acc_user WHERE email = &var1 and password = &var2
INSERT INTO acc_user VALUES (&var1, &var2, &var3, &var4, &var5, &var6, &var7)
INSERT INTO seller VALUES (&var1)
INSERT INTO buyer VALUES (&var1)
```
### Login
```
SELECT * FROM acc_user WHERE email = &var1 and password = &var2
SELECT * FROM seller WHERE u_id = &var1
SELECT * FROM buyer WHERE u_id = &var1
```

### Fetch user's information
```
SELECT * FROM acc_user WHERE u_id = &var1
SELECT * FROM seller WHERE u_id = &var1
SELECT * FROM buyer WHERE u_id = &var1
```

### Update user's information
```
SELECT * FROM acc_user WHERE u_id = &var1
UPDATE acc_user SET username = &var1, password = &var2, age = &var3, area = &var4, bio = &var5 WHERE u_id = &var6
```
### Fetch information of a single house
```
SELECT * FROM house WHERE h_id = &var1
```

### Fetch information of regional houses
```
SELECT *
FROM (
	SELECT h_id, latitude, longitude
	FROM house
	WHERE latitude < &var1 and latitude > &var2 and longitude < &var3 and longitude > &var4
	ORDER BY DBMS_RANDOM.VALUE)
WHERE ROWNUM <= &var5
```

### Fetch information of top liked houses
```
SELECT *
FROM
	(SELECT h_id, latitude, longitude, count(*) as num
	FROM
		(SELECT h_id, latitude, longitude
		FROM house 
		WHERE latitude < &var1 and latitude > &var2 and longitude < &var3 and longitude > &var4)
		NATURAL JOIN
		likes
	GROUP BY h_id, latitude, longitude
	ORDER BY num DESC)
WHERE ROWNUM <= &var5
```


### Fetch information of top viewed houses
```
SELECT *
FROM
	(SELECT h_id, latitude, longitude, count(*) as num
	FROM
		(SELECT h_id, latitude, longitude
		FROM house 
		WHERE latitude < &var1 and latitude > &var2 and longitude < &var3 and longitude > &var4)
		NATURAL JOIN
		(SELECT * FROM viewed
		UNION
		SELECT * FROM FANG.viewed)
	GROUP BY h_id, latitude, longitude
	ORDER BY num DESC)
WHERE ROWNUM <= &var5
```
