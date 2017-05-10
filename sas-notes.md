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