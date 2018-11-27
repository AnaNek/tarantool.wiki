# DB2

### Main features

Current review doesn't touch distinct (aka user-defined) types.

List of types promotion:
https://www.ibm.com/support/knowledgecenter/SSEPEK_10.0.0/sqlref/src/tpc/db2z_promotionofdatatypes.html

List of all supported casts:
https://www.ibm.com/support/knowledgecenter/SSEPEK_10.0.0/sqlref/src/tpc/db2z_castingbetweendatatypes.html

As far as we are interested only in four types (INT, FLOAT, VARCHAR and BLOB) summary is following:
INT, FLOAT and VARCHAR are compatible among each other; BLOB is not compatible with any of these types.

DB2 supports implicit cast between numeric data and string data:
https://www.ibm.com/support/knowledgecenter/SSEPEK_10.0.0/sqlref/src/tpc/db2z_implicitcastnum2str.html
https://www.ibm.com/support/knowledgecenter/SSEPEK_10.0.0/sqlref/src/tpc/db2z_implicitcaststr2num.html

Implicit cast of numeric value to a string results in type VARCHAR.
Implicit cast of string value to a numeric results in type DECFLOAT(34).

During arithmetic operations (unary arithmetic operators + and - and infix arithmetic operators +, -, *, and /) DB2 implicitly casts string (but not BLOB) operand to the DECFLOAT data type.

Also, note that DB2 lacks of type BOOL.

By default floating point constants are represented as DECFLOAT(34).

Floating point special values: INF (INFINITY), -INF (INFINITY), NAN, -NAN, -0

Non-floating point special values: -SNaN, SNaN

-NaN < -SNaN < -INF < -0 < 0 < INF < SNaN < NaN

INF is equal to INF, -0 is equal to 0.

Assignment to INT from FLOAT takes place with truncation (1.9 -> 1).

### Test results

Queries which lead to raise of error are marked with corresponding error message.

CREATE TABLE tf (id INT PRIMARY KEY NOT NULL, f FLOAT)

CREATE TABLE tc (id INT PRIMARY KEY NOT NULL, c CHAR(20))

CREATE TABLE ti (id INT PRIMARY KEY NOT NULL, i INT)

CREATE TABLE tb (id INT PRIMARY KEY NOT NULL, b BLOB)

INSERT INTO tf VALUES (1, 1)

INSERT INTO tf VALUES (2, '2')

INSERT INTO tf VALUES (3, '2.0')

INSERT INTO tf VALUES (4, '2.123')

INSERT INTO tf VALUES (5, CAST (2 AS BLOB)) -- A value with data type "INTEGER" cannot be CAST to type "BLOB".

INSERT INTO tf VALUES (6, CAST (2.123 AS BLOB)) -- A value with data type "DECIMAL" cannot be CAST to type "BLOB".

INSERT INTO tf VALUES (7, 9007199254740993)

INSERT INTO tf VALUES (8, '1e+52')

INSERT INTO tf VALUES (9, '1e-52')

INSERT INTO tf VALUES (10, '1e+520') -- Overflow occurred during numeric data type conversion.

INSERT INTO tf VALUES (11, '1e-520') -- Overflow occurred during numeric data type conversion.

INSERT INTO tf VALUES (12, INF) -- Overflow occurred during numeric data type conversion.

INSERT INTO tf VALUES (13, -INF) -- Overflow occurred during numeric data type conversion.

INSERT INTO ti VALUES (1, 1.0)

INSERT INTO ti VALUES (2, 1.5)

INSERT INTO ti VALUES (3, '2')

INSERT INTO ti VALUES (4, '2.0')

INSERT INTO ti VALUES (5, '2.123')

INSERT INTO ti VALUES (6, CAST (2 AS BLOB)) -- A value with data type "INTEGER" cannot be CAST to type "BLOB".

INSERT INTO ti VALUES (7, CAST (2.123 AS BLOB)) -- A value with data type "DECIMAL" cannot be CAST to type "BLOB".

INSERT INTO ti VALUES (8, 9223372036854775808) -- Overflow occurred during numeric data type conversion.

INSERT INTO ti VALUES (9, INF) -- Overflow occurred during numeric data type conversion.

INSERT INTO tc VALUES (1, 1)

INSERT INTO tc VALUES (2, 1.0)

INSERT INTO tc VALUES (3, 1.5)

INSERT INTO tc VALUES (6, CAST (2 AS BLOB)) -- A value with data type "INTEGER" cannot be CAST to type "BLOB".

INSERT INTO tc VALUES (7, CAST ('abc' AS BLOB)) --  A value is not compatible with the data type of its assignment target. Target name is "C"

INSERT INTO tc VALUES (8, INF)

INSERT INTO tc VALUES (9, 9223372036854775808)

SELECT * FROM tf WHERE f = 1

SELECT * FROM tf WHERE f = '2'

SELECT * FROM tf WHERE f = '2.0'

SELECT * FROM tf WHERE f = '2.123'

SELECT * FROM tf WHERE f = '1e+52'+1

SELECT * FROM tf WHERE f = INF

SELECT * FROM tf WHERE f > 1

SELECT * FROM tf WHERE f > '1'

SELECT * FROM tf WHERE f > '1.0'

SELECT * FROM tf WHERE f > '2.122'

SELECT * FROM tf WHERE f < '1e+52'

SELECT * FROM tf WHERE f < '1e+54'

SELECT * FROM ti WHERE i = 1.0

SELECT * FROM ti WHERE i = '2'

SELECT * FROM ti WHERE i = '2.0'

SELECT * FROM ti WHERE i = '2.123'

SELECT * FROM ti WHERE i = 9223372036854775808

SELECT * FROM ti WHERE i = INF

SELECT * FROM ti WHERE i > 1.0

SELECT * FROM ti WHERE i > '1'

SELECT * FROM ti WHERE i > '1.0'

SELECT * FROM ti WHERE i > '2.122'

SELECT * FROM ti WHERE i < 9223372036854775808

SELECT * FROM ti WHERE i < INF

SELECT * FROM tc WHERE c = 1

SELECT * FROM tc WHERE c = 1.0

SELECT * FROM tc WHERE c = '1.5'

SELECT * FROM tc WHERE c = 1.5

SELECT * FROM tc WHERE c = INF

SELECT * FROM tc WHERE c > 1

SELECT * FROM tc WHERE c > '1'

SELECT * FROM tc WHERE c > '1.0'

SELECT * FROM tc WHERE c > '2.122'

SELECT * FROM tc WHERE c < INF

SELECT * FROM tf WHERE f IN (1, '2', '2.0', '2.123')

SELECT * FROM tf WHERE f BETWEEN 1 AND '2'

SELECT * FROM tf WHERE f BETWEEN '2.0' AND '2.123'

SELECT f + '10' FROM tf

SELECT * FROM ti WHERE i IN (1.0, '2', '2.0', '2.123', 9223372036854775808)

SELECT * FROM ti WHERE i BETWEEN '2' AND '2.0'

SELECT * FROM ti WHERE i BETWEEN '2.0' AND '2.123'

SELECT i + '10' FROM ti

SELECT * FROM tc WHERE c IN (1, 1.0, '1.5', 1.5)

SELECT * FROM tc WHERE c BETWEEN 1 AND 1.5

SELECT * FROM tc WHERE c BETWEEN '1' AND '1.5'

SELECT c + '10' FROM tc

SELECT c + 10 FROM tc

SELECT * FROM tf, ti WHERE f = i

SELECT * FROM tf, ti WHERE i = f

SELECT * FROM tf, tc WHERE f = c

SELECT * FROM tf, tc WHERE c = f

SELECT * FROM ti, tc WHERE i = c

SELECT * FROM ti, tc WHERE c = i

SELECT * FROM tf WHERE INF = INF

SELECT * FROM tf WHERE INF = -INF

SELECT * FROM tf WHERE 0 = -0

UPDATE tf SET f = 1

UPDATE tf SET f = '2'

UPDATE tf SET f = '2.0'

UPDATE tf SET f = '2.123'

UPDATE tf SET f = CAST(2 AS BLOB) -- A value with data type "INTEGER" cannot be CAST to type "BLOB".

UPDATE tf SET f = CAST(2.123 AS BLOB) -- A value with data type "DECIMAL" cannot be CAST to type "BLOB".

UPDATE tf SET f = 9007199254740993

UPDATE tf SET f = '1e+52'

UPDATE tf SET f = '1e-52'

UPDATE tf SET f = INF -- Overflow occurred during numeric data type conversion.

UPDATE ti SET i = 1.0

UPDATE ti SET i = 1.9

UPDATE ti SET i = '2'

UPDATE ti SET i = '2.0'

UPDATE ti SET i = '2.123'

UPDATE ti SET i = CAST (2 AS BLOB) -- A value with data type "INTEGER" cannot be CAST to type "BLOB".

UPDATE ti SET i = CAST (2.123 AS BLOB) -- A value with data type "DECIMAL" cannot be CAST to type "BLOB".

UPDATE ti SET i = 9223372036854775808 -- Overflow occurred during numeric data type conversion.

UPDATE tc SET c = 1

UPDATE tc SET c = 1.0

UPDATE tc SET c = 1.5

UPDATE tc SET c = '2.0'

UPDATE tc SET c = '2.123'

UPDATE tc SET c = CAST (2 AS BLOB) -- A value with data type "INTEGER" cannot be CAST to type "BLOB".

UPDATE tc SET c = CAST (2.123 AS BLOB) -- A value with data type "DECIMAL" cannot be CAST to type "BLOB".

UPDATE tc SET c = 9223372036854775808
