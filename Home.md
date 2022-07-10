Welcome to the ARMA3DEBUG wiki!

QS_BOOMAH = "B_GEN_Offroad_01_comms_F" createVehicle(position player);
QS_BOOMAH setdir 120; 
QS_BOOMAH allowDamage True; 
QS_BOOMAH setFuel 100; 
_expl1 = "B_AAA_System_01_F" createVehicle position player; 
_expl1 attachTo [QS_BOOMAH, [0, -2, 2.15], "Pelvis"]; 
_expl1 setVectorDirAndUp [ [0, 0, 0], [0, 0, 0] ]; 
createVehicleCrew _expl1;



