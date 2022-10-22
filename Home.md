Welcome to the ARMA3DEBUG wiki!


## FireGBU12 with any gun
if (isNil "B0X_CANN0N_T0GGLE") then { B0X_CANN0N_T0GGLE = 0; }; if (B0X_CANN0N_T0GGLE == 0) then { B0X_CANN0N_T0GGLE = 1; hint parseText "<t color='#FFFFFF' font='TahomaB' size='1' align='center'>Credits to Jme</t><br/>"; ["TaskSucceeded", ["", "Box Cannon Activated"]] call BIS_fnc_showNotification; player addEventHandler ["Fired", { _null = _this spawn { _missile = _this select 6; _VEH = "Bo_GBU12_LGB" createVehicle position player; waitUntil { _VEH attachto [_missile,[0,0,0]]; }; }; }]; } else { B0X_CANN0N_T0GGLE = 0; ["TaskFailed", ["", "Box Cannon Removed"]] call BIS_fnc_showNotification; { deleteVehicle _x; } forEach (position player nearObjects ["Land_CargoBox_V1_F",1000]); player removeEventHandler ["Fired", 0] };


## Super Offroad
QS_BOOMAH = "B_GEN_Offroad_01_comms_F" createVehicle(position player);
QS_BOOMAH setdir 120; 
QS_BOOMAH allowDamage True; 
QS_BOOMAH setFuel 100; 
_expl1 = "B_AAA_System_01_F" createVehicle position player; 
_expl1 attachTo [QS_BOOMAH, [0, -2, 2.15], "Pelvis"]; 
_expl1 setVectorDirAndUp [ [0, 0, 0], [0, 0, 0] ]; 
createVehicleCrew _expl1;



## SUPER GHOSTHAWK



QS_BOOMAH = "B_Heli_Transport_01_F" createVehicle(position player); 
QS_BOOMAH setdir 120;
QS_BOOMAH allowDamage True;
QS_BOOMAH setFuel 100;
QS_BOOMAH addWeaponTurret ['rockets_Skyfire',[0]];
QS_BOOMAH addWeaponTurret ['gatling_20mm',[1]];
QS_BOOMAH addWeaponTurret ['gatling_20mm',[2]];
QS_BOOMAH addWeaponTurret ['Mk82BombLauncher',[0]];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['2Rnd_Mk82',[0],48];
QS_BOOMAH addMagazineTurret ['38Rnd_80mm_rockets',[0],48];
QS_BOOMAH addMagazineTurret ['38Rnd_80mm_rockets',[0],48];
QS_BOOMAH addMagazineTurret ['38Rnd_80mm_rockets',[0],48];
QS_BOOMAH addMagazineTurret ['38Rnd_80mm_rockets',[0],48];
QS_BOOMAH addMagazineTurret ['38Rnd_80mm_rockets',[0],48];
QS_BOOMAH addMagazineTurret ['38Rnd_80mm_rockets',[0],48];
QS_BOOMAH addMagazineTurret ['38Rnd_80mm_rockets',[0],48];
QS_BOOMAH addMagazineTurret ['38Rnd_80mm_rockets',[0],48];
QS_BOOMAH addMagazineTurret ['38Rnd_80mm_rockets',[0],48];
QS_BOOMAH addMagazineTurret ['38Rnd_80mm_rockets',[0],48];
QS_BOOMAH addMagazineTurret ['38Rnd_80mm_rockets',[0],48];
QS_BOOMAH addMagazineTurret ['38Rnd_80mm_rockets',[0],48];
QS_BOOMAH addMagazineTurret ['38Rnd_80mm_rockets',[0],48];
QS_BOOMAH addMagazineTurret ['38Rnd_80mm_rockets',[0],48];
QS_BOOMAH addMagazineTurret ['38Rnd_80mm_rockets',[0],48];
QS_BOOMAH addMagazineTurret ['2000Rnd_20mm_shells',[1],2000];
QS_BOOMAH addMagazineTurret ['2000Rnd_20mm_shells',[1],2000];
QS_BOOMAH addMagazineTurret ['2000Rnd_20mm_shells',[1],2000];
QS_BOOMAH addMagazineTurret ['2000Rnd_20mm_shells',[1],2000];
QS_BOOMAH addMagazineTurret ['2000Rnd_20mm_shells',[1],2000];
QS_BOOMAH addMagazineTurret ['2000Rnd_20mm_shells',[1],2000];
QS_BOOMAH addMagazineTurret ['2000Rnd_20mm_shells',[1],2000];
QS_BOOMAH addMagazineTurret ['2000Rnd_20mm_shells',[1],2000];
QS_BOOMAH addMagazineTurret ['2000Rnd_20mm_shells',[1],2000];
QS_BOOMAH addMagazineTurret ['2000Rnd_20mm_shells',[2],2000];
QS_BOOMAH addMagazineTurret ['2000Rnd_20mm_shells',[2],2000];
QS_BOOMAH addMagazineTurret ['2000Rnd_20mm_shells',[2],2000];
QS_BOOMAH addMagazineTurret ['2000Rnd_20mm_shells',[2],2000];
QS_BOOMAH addMagazineTurret ['2000Rnd_20mm_shells',[2],2000];
QS_BOOMAH addMagazineTurret ['2000Rnd_20mm_shells',[2],2000];
QS_BOOMAH addMagazineTurret ['2000Rnd_20mm_shells',[2],2000];
QS_BOOMAH addMagazineTurret ['2000Rnd_20mm_shells',[2],2000];



