### конвертнуть обратно в дату   
x = 123;
put (x,date.);
если там число больше то datetime

### connect to ms sql
proc sql;  
connect to odbc as mssql(DSN=MyDSN user=xxx pw=xx);  
execute ( select TABLE_NAME, COLUMN_NAME, CHARACTER_SET_NAME  
from INFORMATION_SCHEMA.COLUMNS where TABLE_NAME = 'dropme_12052017_01'   
) by mssql;  
quit;  

### connect to oracle  
proc sql noprint;  
connect to oracle as ora(AuthDomain=&CDM_AUTH Path=&CDM_PATH);  
execute( .... ) by ora;  
disconnect from ora;  
quit;  

### compare macroVar with string 
%if "&mvDeliveryDistribFlg" = "Y" %then %do;

### check if integer macroVar is null 

%if &mvPlannedPct =.

### check if  macroVar is null 

%local mvDeliveryDistribFlg;   
proc sql noprint;  
select ce.DELIVERY_DISTRIB  
into :mvDeliveryDistribFlg separated by ''  
			from cdm.CI_COMMUNICATION_EXT ce  
			where ce.COMMUNICATION_SK = 17983;  
quit;  
%if &mvDeliveryDistribFlg eq  %then %do;  

###Отнять дату
	%let mvRetentionPeriod = 2; /*in months*/

	/*get current date*/
	%LET DATE=%SYSFUNC(DATETIME());
    %LET MONTH_END_DT = %SYSFUNC(INTNX(DTMONTH, &DATE., -&mvRetentionPeriod,same));

	%PUT MONTH_END_DT = %SYSFUNC(PUTN(&MONTH_END_DT, DATETIME19.));