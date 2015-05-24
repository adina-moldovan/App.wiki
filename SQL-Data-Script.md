 -------------Table 1: EVIDSTUD (Stocheaza informatii despre studenti)---------------
 
CREATE TABLE EVIDSTUD(
									
      CNP VARCHAR(15),              -- Codul numeric personal al stdentului
      NUME_FAM VARCHAR(30),			-- Numele de familie al studentului/ei
	  PRENUME VARCHAR(40),			-- Prenumele studentului/studentei
	  LOCALIT_D VARCHAR(40),        -- Localitatea de domiciliu
	  JUDET_D VARCHAR(2),           -- Judeţul de domiciliu
	  STR_D VARCHAR(30),            -- Strada de domiciliu
	  BL_D VARCHAR(7),              -- Blocul de domiciliu
	  NR_D VARCHAR(5),				-- Numărul străzii de domiciliu
	  SC_D VARCHAR(2),				-- Scara de domiciliu
	  ET_D VARCHAR(2),				-- Etajul de domiciliu
	  AP_D VARCHAR(3),				-- Apartamentul de domiciliu
	  TELEFON_D VARCHAR(10),        -- Telefonul de domiciliu sau mobil

	  PRIMARY KEY (CNP)
      
);

 -------------Table 2: SIT_SC (Stocheaza situatia scolara a studentilor)---------------
 
CREATE TABLE SIT_SC(
									
      CNP VARCHAR(15),              -- Codul numeric personal al stdentului
      UNIV VARCHAR(2),              -- Codul universităţii
	  F_INV VARCHAR(1),				-- Forma de invatamint (Z-zi,S-seral,F-fără frecvenţă,D-învăţământ la distanţă,R-frecvenţă redusă
	  MARCA VARCHAR(8),             -- Numărul matricol al studentului
	  FAC VARCHAR(2),				-- Codul facultăţii
	  DOMENIU VARCHAR(2),			-- Domeniul
	  PROFIL VARCHAR(3),			-- Profilul
	  SPEC VARCHAR(2),              -- Specializarea
	  AN_UNIV VARCHAR(4),           -- Anul universitar
	  AN_STUD VARCHAR(1),           -- Anul de studiu 
	  STATUT1 VARCHAR(1),           -- Statutul studentului la început de an universitar
	  STATUT2 VARCHAR(1),           -- Statutul studentului la sfîrşit de an universitar
	  SURSA_FIN VARCHAR(1),         -- Regimul de finanţare

      FOREIGN KEY (CNP) REFERENCES evidstud(CNP)
);

  -------------Table 3: FOI_MATR (Stocheaza foile matricole ale studentilor)---------------
 
CREATE TABLE FOI_MATR(
									
      CNP VARCHAR(15),              -- Codul numeric personal al stdentului 
	  DEN_DISC VARCHAR(132),        -- Denumirea disciplinei
	  SEM  VARCHAR(2),              -- Semestrul de funcţionare
	  AN_STUD VARCHAR(1),            -- Anul de studiu
	  PREZ1 NUMERIC(5,2),          -- Nota la prima programare
	  PREZ2 NUMERIC(5,2),			-- Nota la cea de-a doua programare
	  PREZ3 NUMERIC(5,2),			-- Nota la cea de-a treia programare
	  NP NUMERIC(5,2),             -- Nota pe parcurs
	  CREDIT NUMERIC(4,0),          -- Numarul de credite alocat disciplinei
	  COD_DEP VARCHAR(2),           -- Codul departamentului/catedrei care susţine disciplina
	  
	  FOREIGN KEY (CNP) REFERENCES evidstud(CNP)
);

-------------Table 4: UTILIZ (Stocheaza utilizatorii inregistrati)---------------
 
CREATE TABLE UTILIZ(
									
      CNP VARCHAR(15),              -- Codul numeric personal al stdentului   
      EMAIL  VARCHAR(50),           -- Adresa de email a studentului
      PAROLA VARCHAR(200),          -- Parola
	  SALT VARCHAR(200),	        -- Salt-ul generat pentru parola studentului
	  FOREIGN KEY (CNP) REFERENCES evidstud(CNP)
);
  
  -------------Table 5: CERERI (Stocheaza cererile inregistrate)---------------
 
CREATE TABLE CERERI(
									
	  CNP VARCHAR(15),              -- Codul numeric personal al stdentului   
	  ADRESANT VARCHAR(30),         -- Persoana/Institutia careia i se adreseaza cererea
	  SOLICIT VARCHAR(300),			-- Solicitarea 
	  MENT TEXT,                    -- Mentiuni
	  DATA DATE,                    -- Data completarii cererii

	  FOREIGN KEY (CNP) REFERENCES evidstud(CNP)
);

  -------------Table 6: ADEV (Stocheaza adeverintele inregistrate)---------------
 
CREATE TABLE ADEV(
									
      CNP VARCHAR(15),              -- Codul numeric personal al stdentului   
	  MOTIV VARCHAR(40),            -- Motivul pentru care se solicita cererea   
	  DATA DATE,					-- Data completarii cererii

	  FOREIGN KEY (CNP) REFERENCES evidstud(CNP)
);


  -------------Table 7: CHITANTE (Stocheaza evidenta chitantelor platite de studenti)---------------
 
CREATE TABLE CHITANTE(
									
      CNP VARCHAR(15),              -- Codul numeric personal al stdentului          
	  NUME_DIS VARCHAR(132),        -- Numele disciplinei
	  PROF_TIT VARCHAR(1),          -- Numele profesorului titular
	  DATA DATE,					-- Data la care a fost facuta plata 
	  
	  FOREIGN KEY (CNP) REFERENCES evidstud(CNP)
);

----------------------Insert data to EVIDSTUD Table------------------
 
INSERT INTO evidstud VALUES ('2920729156498','NumeFam1', 'Prenume1', 'Localitate1','J1', 'Strada1', 'Bl1', 'nr1', 'S1', 'E1', 'Ap1', '0785896457');
INSERT INTO evidstud VALUES ('2920729123498','NumeFam2', 'Prenume2', 'Localitate2','J2', 'Strada2', 'Bl2', 'nr2', 'S2', 'E2', 'Ap2', '0785896457');
INSERT INTO evidstud VALUES ('1920714565498','NumeFam3', 'Prenume3', 'Localitate3','J3', 'Strada3', 'Bl3', 'nr3', 'S3', 'E3', 'Ap3', '0784496457');
INSERT INTO evidstud VALUES ('2920729556498','NumeFam4', 'Prenume4', 'Localitate4','J4', 'Strada4', 'Bl4', 'nr4', 'S4', 'E4', 'Ap4', '0785563967');
INSERT INTO evidstud VALUES ('1920729115498','NumeFam5', 'Prenume5', 'Localitate5','J5', 'Strada5', 'Bl5', 'nr5', 'S5', 'E5', 'Ap5', '0785896447');
INSERT INTO evidstud VALUES ('1924429115498','NumeFam6', 'Prenume6', 'Localitate6','J6', 'Strada6', 'Bl6', 'nr6', 'S6', 'E6', 'Ap6', '0796523140');

----------------------Insert data to SIT_SC Table------------------
 
INSERT INTO sit_sc VALUES ('2920729156498','U1', 'D', 'M1', 'F1', 'D1', 'P1', 'S1', '2011','2', '1', '2', 'B');
INSERT INTO sit_sc VALUES ('2920729123498','U2', 'D', 'M2', 'F2', 'D2', 'P2', 'S2', '2013','1', '1', '2', 'B');
INSERT INTO sit_sc VALUES ('1920714565498','U3', 'Z', 'M3', 'F3', 'D3', 'P3', 'S3', '2010','1', '1', '2', 'B');
INSERT INTO sit_sc VALUES ('2920729556498','U4', 'Z', 'M4', 'F4', 'D4', 'P4', 'S4', '2014','3', '1', '2', 'B');
INSERT INTO sit_sc VALUES ('1920729115498','U5', 'Z', 'M5', 'F5', 'D5', 'P5', 'S5', '2010','4', '1', '2', 'B');
INSERT INTO sit_sc VALUES ('1924429115498','U6', 'D', 'M6', 'F6', 'D6', 'P6', 'S6', '2011','2', '1', '2', 'B');

----------------------Insert data to FOI_MATR Table------------------

INSERT INTO foi_matr VALUES ('2920729156498','Materie1.1.1', '1', '1', 4, 6, 0, 8, 4, '01');
INSERT INTO foi_matr VALUES ('2920729156498','Materie2.1.1', '1', '1', 7, 0, 0, 9, 4, '01');
INSERT INTO foi_matr VALUES ('2920729156498','Materie3.1.1', '1', '1', 7, 0, 0, 10, 4,'01');
INSERT INTO foi_matr VALUES ('2920729156498','Materie4.1.1', '1', '1', 7, 0, 0, 9, 4, '01');
INSERT INTO foi_matr VALUES ('2920729156498','Materie5.1.1', '1', '1', 9, 0, 0, 9, 4,'01');
INSERT INTO foi_matr VALUES ('2920729156498','Materie6.1.1', '1', '1', 3, 6, 0, 8, 4, '01');
INSERT INTO foi_matr VALUES ('2920729156498','Materie1.1.2', '2', '1', 4, 4, 7, 10, 4, '01');
INSERT INTO foi_matr VALUES ('2920729156498','Materie2.1.2.', '2', '1', 5, 8, 0, 10, 4, '01');
INSERT INTO foi_matr VALUES ('2920729156498','Materie3.1.2', '2', '1', 8, 0, 9, 5, 4, '01');
INSERT INTO foi_matr VALUES ('2920729156498','Materie4.1.2', '2', '1', 4, 8, 0, 5, 4, '01');
INSERT INTO foi_matr VALUES ('2920729156498','Materie5.1.2', '2', '1', 6, 0, 9, 10, 4, '01');
INSERT INTO foi_matr VALUES ('2920729156498','Materie6.1.2', '2', '1', 4, 8, 0, 9, 4, '01');
INSERT INTO foi_matr VALUES ('2920729156498','Materie1.2.1', '1', '2', 4, 6, 0, 6, 4, '01');
INSERT INTO foi_matr VALUES ('2920729156498','Materia2.2.1', '1', '2', 4, 5, 7, 5, 4, '01');
INSERT INTO foi_matr VALUES ('2920729156498','Materie3.2.1', '1', '2', 6, 8, 0, 9, 4,'01');
INSERT INTO foi_matr VALUES ('2920729156498','Materie4.2.1', '1', '2', 9, 10, 0, 5, 4, '01');
INSERT INTO foi_matr VALUES ('2920729156498','Materie5.2.1', '1', '2', 4, 0, 10, 10, 4, '01');
INSERT INTO foi_matr VALUES ('2920729156498','Materie6.2.1', '1', '2', 7, 8, 0, 8, 4, '01');
INSERT INTO foi_matr VALUES ('2920729156498','Materie1.2.2', '2', '2', 4, 8, 0, 9, 4, '01');
INSERT INTO foi_matr VALUES ('2920729156498','Materie2.2.2', '2', '2', 4, 5, 0, 5, 4, '01');
INSERT INTO foi_matr VALUES ('2920729156498','Materie3.2.2', '2', '2', 10, 8, 0, 5, 4,'01');
INSERT INTO foi_matr VALUES ('2920729156498','Materie4.2.2', '2', '2', 4, 9, 0, 8, 4, '01');
INSERT INTO foi_matr VALUES ('2920729156498','Materie5.2.2', '2', '2', 4, 10, 0, 5, 4, '01');
INSERT INTO foi_matr VALUES ('2920729156498','Materie6.2.2', '2', '2', 4, 8, 0, 10, 4, '01');
INSERT INTO foi_matr VALUES ('2920729123498','Materie1.1.2', '2', '1', 4, 8, 0, 5, 4, '01');
INSERT INTO foi_matr VALUES ('2920729123498','Materie1.1..1', '1', '1', 5, 7, 0, 8, 4, '01');
INSERT INTO foi_matr VALUES ('2920729123498','Materie2.1.1', '1', '1', 3, 4, 5, 5, 4, '01');
INSERT INTO foi_matr VALUES ('2920729556498','Materie1.1.1', '1', '1' , 3, 4, 5, 8, 4, '01');
INSERT INTO foi_matr VALUES ('2920729556498','Materie2.1.1', '1', '1', 3, 4, 5, 8, 4, '01');
