Ans Q1.

CREATE OR REPLACE PROCEDURE Update_Salary(p_exec_id IN Executive.executive_id%TYPE) IS

v_exec_id Executive.executive_id%TYPE;
v_exec_sal Executive.executive_salary%TYPE;
v_exec_role Executive.executive_role%TYPE;
v_count number(2);
no_sal EXCEPTION;
inval_exeid EXCEPTION;
v_sal_incr_pct NUMBER(3,2);
BEGIN
SELECT count(*) INTO v_count 
FROM Executive WHERE Executive_Id=p_exec_id;

IF v_count = 0 THEN
raise inval_exeid;


SELECT executive_role, executive_salary INTO v_exec_role, v_exec_sal 
FROM Executive WHERE Executive_Id = p_exec_id;

IF v_exec_sal IS NULL THEN
RAISE no_sal;
END IF;

IF UPPER(v_exec_role)!='MANAGER' THEN
v_sal_incr_pct := 0.02;
ELSE
v_sal_incr_pct := 0.03;
END IF;

UPDATE Executive 
SET executive_salary=executive_salary * (1 + v_sal_incr_pct)
WHERE Executive_Id=p_exec_id;

DBMS_OUTPUT.PUT_LINE('Salary of the Executive Id: '||p_exec_id||
' successfully updated in the table Executive');
EXCEPTION
WHEN inval_exeid THEN
DBMS_OUTPUT.PUT_LINE('There is no executive associated with the given id');
WHEN no_sal THEN
DBMS_OUTPUT.PUT_LINE('The salary for the given executive id is null');
END;


Ans Q2.


CREATE OR REPLACE PACKAGE hotel_package IS
PROCEDURE Print_Report(p_Hotel_Code in Hotel.Hotel_Code%type);
END hotel_package;

CREATE OR REPLACE PACKAGE BODY hotel_package IS
FUNCTION Validate_Hotel(p_hotel_code in Hotel.hotel_code%type) 
RETURN BOOLEAN IS
v_hotel_code Hotel.hotel_code%TYPE;
BEGIN
SELECT hotel_code into v_hotel_code 
FROM Hotel WHERE hotel_code=p_hotel_code;

RETURN TRUE;
EXCEPTION
WHEN NO_DATA_FOUND THEN
RETURN FALSE;
END Validate_HOTEL;

PROCEDURE Print_Report(p_hotel_code in Hotel.hotel_code%type) IS
v_hotel_exists BOOLEAN;
v_hotel_rec Hotel%ROWTYPE;

CURSOR v_exec_cur(p_hotel_code in Hotel.hotel_code%type) IS 
SELECT E.Executive_Id,E.Executive_Name,R.Schedule_Start_Time,
R.Schedule_End_Time FROM Executive E,Executive_Roster R,Hotel H 
WHERE H.Hotel_Code=R.Hotel_Code 
AND E.Executive_Id=R.Executive_Id 
AND H.Hotel_Code=p_Hotel_Code;

BEGIN
v_hotel_exists := Validate_Hotel(p_Hotel_code);
IF v_hotel_exists THEN
SELECT * INTO v_hotel_rec
FROM Hotel WHERE hotel_code = p_hotel_code;
dbms_output.put_line('Hotel Code: '||v_hotel_rec.Hotel_Code);
dbms_output.put_line('Hotel Name: '||v_hotel_rec.Hotel_Name);
dbms_output.put_line('Hotel Address: '||v_hotel_rec.Hotel_Address);
dbms_output.put_line('Hotel City: '||v_hotel_rec.Hotel_City);
dbms_output.put_line('*****************************************************');
dbms_output.put_line('Sr.No'||chr(9)||'Executive Id'||chr(9)||'Executive Name'||
chr(9)||'Shift Start Time'||chr(9)||'Shift End Time');
FOR v_exec_rec in v_exec_cur(p_Hotel_code)
LOOP
dbms_output.put_line(v_exec_cur%ROWCOUNT||chr(9)||v_exec_rec.Executive_Id||chr(9)||
v_exec_rec.Executive_Name||chr(9)||v_exec_rec.Schedule_Start_Time||chr(9)||v_exec_rec.Schedule_End_Time);
END LOOP;
dbms_output.put_line('*****************************************************');
ELSE
dbms_output.put_line('Invalid hotel code: ' || p_hotel_code);
END IF;
END Print_Report;
END;


Ans Q3.


CREATE TYPE address_object AS OBJECT (houseno NUMBER,street VARCHAR2(30),city VARCHAR2(30),pincode NUMBER,state VARCHAR2(30));


CREATE TYPE AddressTab AS TABLE OF address_object;


CREATE TABLE student(student_id NUMBER PRIMARY KEY,
student_name VARCHAR2(30),
student_address AddressTab) 
NESTED TABLE student_address STORE AS student_table;


INSERT INTO student VALUES (101,'ram',
addresstab(address_object(101,'jubliee','hubli',
234,'karnataka'),address_object(15,'shivaji','dharwad',235,'karnataka')));

INSERT INTO student VALUES (102,'sham',	
addresstab(address_object(203,'keshwapur','hubli',
234,'karnataka'),address_object(20,'reddylayout','davangere',239,'karnataka')));

INSERT INTO student VALUES (103,'ali',
addresstab(address_object(190,'regal','hubli',
234,'karnataka'),address_object(15,'shivaji','bangalore',232,'karnataka')));

SELECT city, pincode, state
FROM TABLE(SELECT student_address FROM student WHERE student_id = 101);