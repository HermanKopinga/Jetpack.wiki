|GSM|GPS|9DOF|
|---|---|---|
|imei|latitude|accelero_x|
|battery|longitude|accelero_y|
||elevation|accelero_z|
||sattelites|gyro_x|
||fix_time|gyro_y|
||accuracy|gyro_z|
||date|magneto_x|
|||magneto_y|
|||magneto_z|
|||temperature|

String format:

version\n

%sensor\n

%variable1value;%variable2value\n

Some sort of encryption is needed with a shared secret to keep the public internet from spoofing.