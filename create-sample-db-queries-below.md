[sample db](https://www.w3resource.com/sql/sql-table.php)


<pre>
select * from tab;


CREATE TABLE  "AGENTS" 
   (	
   "AGENTS_IDPK"  NUMBER(10)  NOT NULL PRIMARY KEY,
    "AGENT_CODE" VARCHAR2(60), 
	"AGENT_NAME" VARCHAR2(40), 
	"WORKING_AREA" VARCHAR2(25), 
	"COMMISSION" NUMBER(10,2), 
	"PHONE_NO" VARCHAR2(25), 
	"COUNTRY" VARCHAR2(25) 
	 );
     
     
     INSERT INTO AGENTS VALUES ('1','A007', 'Ramasundar', 'Bangalore', '0.15', '077-25814763', '');
INSERT INTO AGENTS VALUES ('2','A003', 'Alex ', 'London', '0.13', '075-12458969', '');
INSERT INTO AGENTS VALUES ('3','A008', 'Alford', 'New York', '0.12', '044-25874365', '');
INSERT INTO AGENTS VALUES ('4','A011', 'Ravi Kumar', 'Bangalore', '0.15', '077-45625874', '');
INSERT INTO AGENTS VALUES ('5','A010', 'Santakumar', 'Chennai', '0.14', '007-22388644', '');
INSERT INTO AGENTS VALUES ('6','A012', 'Lucida', 'San Jose', '0.12', '044-52981425', '');
INSERT INTO AGENTS VALUES ('7','A005', 'Anderson', 'Brisban', '0.13', '045-21447739', '');
INSERT INTO AGENTS VALUES ('8','A001', 'Subbarao', 'Bangalore', '0.14', '077-12346674', '');
INSERT INTO AGENTS VALUES ('9','A002', 'Mukesh', 'Mumbai', '0.11', '029-12358964', '');
INSERT INTO AGENTS VALUES ('10','A006', 'McDen', 'London', '0.15', '078-22255588', '');
INSERT INTO AGENTS VALUES ('11','A004', 'Ivan', 'Torento', '0.15', '008-22544166', '');
INSERT INTO AGENTS VALUES ('12','A009', 'Benjamin', 'Hampshair', '0.11', '008-22536178', '');

select * from agents;



CREATE TABLE  "CUSTOMER" 
   (	"CUSTOMER_IDPK" NUMBER(12)  NOT NULL PRIMARY KEY ,
   "CUSTOMER_CODE" VARCHAR2(60) , 
	"CUSTOMER_NAME" VARCHAR2(60) NOT NULL, 
	"CUSTOMER_CITY" VARCHAR2(40), 
	"WORKING_AREA" VARCHAR2(35) , 
	"CUSTOMER_COUNTRY" VARCHAR2(25) , 
	"GRADE" NUMBER, 
	"OPENING_AMT" NUMBER(12,2) , 
	"RECEIVE_AMT" NUMBER(12,2) , 
	"PAYMENT_AMT" NUMBER(12,2) , 
	"OUTSTANDING_AMT" NUMBER(12,2) , 
	"PHONE_NO" VARCHAR2(60) , 
	"AGENTS_IDPK"  NUMBER(10) NOT NULL REFERENCES AGENTS
);   





INSERT INTO CUSTOMER VALUES ('1','C00013', 'Holmes', 'London', 'London', 'UK', '2', '6000.00', '5000.00', '7000.00', '4000.00', 'BBBBBBB', '1');
INSERT INTO CUSTOMER VALUES ('2','C00001', 'Micheal', 'New York', 'New York', 'USA', '2', '3000.00', '5000.00', '2000.00', '6000.00', 'CCCCCCC', '2');
INSERT INTO CUSTOMER VALUES ('3','C00020', 'Albert', 'New York', 'New York', 'USA', '3', '5000.00', '7000.00', '6000.00', '6000.00', 'BBBBSBB', '2');
INSERT INTO CUSTOMER VALUES ('4','C00025', 'Ravindran', 'Bangalore', 'Bangalore', 'India', '2', '5000.00', '7000.00', '4000.00', '8000.00', 'AVAVAVA', '3');
INSERT INTO CUSTOMER VALUES ('5','C00024', 'Cook', 'London', 'London', 'UK', '2', '4000.00', '9000.00', '7000.00', '6000.00', 'FSDDSDF', '4');
INSERT INTO CUSTOMER VALUES ('6','C00015', 'Stuart', 'London', 'London', 'UK', '1', '6000.00', '8000.00', '3000.00', '11000.00', 'GFSGERS', '4');
INSERT INTO CUSTOMER VALUES ('7','C00002', 'Bolt', 'New York', 'New York', 'USA', '3', '5000.00', '7000.00', '9000.00', '3000.00', 'DDNRDRH', '5');
INSERT INTO CUSTOMER VALUES ('8','C00018', 'Fleming', 'Brisban', 'Brisban', 'Australia', '2', '7000.00', '7000.00', '9000.00', '5000.00', 'NHBGVFC', '6');
INSERT INTO CUSTOMER VALUES ('9','C00021', 'Jacks', 'Brisban', 'Brisban', 'Australia', '1', '7000.00', '7000.00', '7000.00', '7000.00', 'WERTGDF', '7');
INSERT INTO CUSTOMER VALUES ('10','C00019', 'Yearannaidu', 'Chennai', 'Chennai', 'India', '1', '8000.00', '7000.00', '7000.00', '8000.00', 'ZZZZBFV', '8');
INSERT INTO CUSTOMER VALUES (11,'C00005', 'Sasikant', 'Mumbai', 'Mumbai', 'India', '1', '7000.00', '11000.00', '7000.00', '11000.00', '147-25896312', '9');
INSERT INTO CUSTOMER VALUES (12,'C00007', 'Ramanathan', 'Chennai', 'Chennai', 'India', '1', '7000.00', '11000.00', '9000.00', '9000.00', 'GHRDWSD', '10');
INSERT INTO CUSTOMER VALUES (13,'C00022', 'Avinash', 'Mumbai', 'Mumbai', 'India', '2', '7000.00', '11000.00', '9000.00', '9000.00', '113-12345678','11');
INSERT INTO CUSTOMER VALUES (14,'C00004', 'Winston', 'Brisban', 'Brisban', 'Australia', '1', '5000.00', '8000.00', '7000.00', '6000.00', 'AAAAAAA', '12');
INSERT INTO CUSTOMER VALUES (15,'C00023', 'Karl', 'London', 'London', 'UK', '0', '4000.00', '6000.00', '7000.00', '3000.00', 'AAAABAA', '12');
INSERT INTO CUSTOMER VALUES (16,'C00006', 'Shilton', 'Torento', 'Torento', 'Canada', '1', '10000.00', '7000.00', '6000.00', '11000.00', 'DDDDDDD', '11');
INSERT INTO CUSTOMER VALUES (17,'C00010', 'Charles', 'Hampshair', 'Hampshair', 'UK', '3', '6000.00', '4000.00', '5000.00', '5000.00', 'MMMMMMM', '10');
INSERT INTO CUSTOMER VALUES (18,'C00017', 'Srinivas', 'Bangalore', 'Bangalore', 'India', '2', '8000.00', '4000.00', '3000.00', '9000.00', 'AAAAAAB', '10');
INSERT INTO CUSTOMER VALUES (19,'C00012', 'Steven', 'San Jose', 'San Jose', 'USA', '1', '5000.00', '7000.00', '9000.00', '3000.00', 'KRFYGJK', '10');
INSERT INTO CUSTOMER VALUES (20,'C00008', 'Karolina', 'Torento', 'Torento', 'Canada', '1', '7000.00', '7000.00', '9000.00', '5000.00', 'HJKORED', '10');
INSERT INTO CUSTOMER VALUES (21,'C00003', 'Martin', 'Torento', 'Torento', 'Canada', '2', '8000.00', '7000.00', '7000.00', '8000.00', 'MJYURFD', '9');
INSERT INTO CUSTOMER VALUES (22,'C00009', 'Ramesh', 'Mumbai', 'Mumbai', 'India', '3', '8000.00', '7000.00', '3000.00', '12000.00', 'Phone No', '9');
INSERT INTO CUSTOMER VALUES (23,'C00014', 'Rangarappa', 'Bangalore', 'Bangalore', 'India', '2', '8000.00', '11000.00', '7000.00', '12000.00', 'AAAATGF', '12');
INSERT INTO CUSTOMER VALUES (24,'C00016', 'Venkatpati', 'Bangalore', 'Bangalore', 'India', '2', '8000.00', '11000.00', '7000.00', '12000.00', 'JRTVFDD', '12');
INSERT INTO CUSTOMER VALUES (25,'C00011', 'Sundariya', 'Chennai', 'Chennai', 'India', '3', '7000.00', '11000.00', '7000.00', '11000.00', 'PPHGRTS', '8');




commit;


select * from CUSTOMER;



CREATE TABLE  "ORDERS" 
   (
       "ORDERS_IDPK" NUMBER(12) NOT NULL PRIMARY KEY,
        "ORDER_NUMER" NUMBER(6,0) , 
	"ORDER_AMOUNT" NUMBER(12,2) , 
	"ADVANCE_AMOUNT" NUMBER(12,2) , 
	"ORDER_DATE" DATE , 
	"CUSTOMER_IDFK" NUMBER(12) NOT NULL REFERENCES CUSTOMER, 
	"AGENTS_IDFK" NUMBER(10) NOT NULL REFERENCES AGENTS, 
	"ORDER_DESCRIPTION" VARCHAR2(60) 
   );
   
   
   commit;
   
   
   
   INSERT INTO ORDERS VALUES(1,'200100', '1000.00', '600.00', '08/01/2008', '1', '1', 'SOD');
INSERT INTO ORDERS VALUES(2,'200110', '3000.00', '500.00', '04/02/2008', '1', '1', 'SOD');
INSERT INTO ORDERS VALUES(3,'200107', '4500.00', '900.00', '08/03/2008', '2', '2', 'SOD');
INSERT INTO ORDERS VALUES(4,'200112', '2000.00', '400.00', '05/04/2008', '3', '2', 'SOD'); 
INSERT INTO ORDERS VALUES(5,'200113', '4000.00', '600.00', '06/05/2008', '2', '2', 'SOD');
INSERT INTO ORDERS VALUES(6,'200102', '2000.00', '300.00', '05/06/2008', '1', '1', 'SOD');
INSERT INTO ORDERS VALUES(7,'200114', '3500.00', '2000.00', '08/07/2008', '8', '6', 'SOD');
INSERT INTO ORDERS VALUES(8,'200122', '2500.00', '400.00', '09/08/2008', '10', '8', 'SOD');
INSERT INTO ORDERS VALUES(9,'200118', '500.00', '100.00', '07/09/2008', '25', '8', 'SOD');
INSERT INTO ORDERS VALUES(10,'200119', '4000.00', '700.00', '09/10/2008', '23', '12', 'SOD');
INSERT INTO ORDERS VALUES(11,'200121', '1500.00', '600.00', '09/12/2008', '7', '5', 'SOD');
INSERT INTO ORDERS VALUES(12,'200130', '2500.00', '400.00', '07/11/2008', '6', '4', 'SOD');


commit;







</pre>