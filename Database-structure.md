Voor mijn database heb ik gekozen om het voorgestelde systeem aan te houden. Ik heb dus MongoDB gebruikt en voor het aanspreken van deze database heb ik MongoDB hun eigen implementatie gebruikt binnen in mijn code. 

# Eerste opzet

Mijn eerste opzet van de database was dat ik 4 collections had dat ik allemaal wou aanvullen met de benodigde data:

![image](https://user-images.githubusercontent.com/46448370/229814726-7ab8ce2e-f869-48c5-8313-eedf78aa88bf.png)

Mijn idee was dan om de data te pakken uit de activities collection en dit te sturen naar de andere collections om die collections aan te vullen en daar dan alle data vanuit te pakken om dat te stoppen in het design

![image](https://user-images.githubusercontent.com/46448370/229815334-53723cd8-c214-42d2-adb1-c52abde1b45e.png)

Na een feedback gesprek heb ik dit heel anders aangepakt. 

# Tweede opzet
Na een feedback gesprek heb ik met 1 collection gewerkt. Dit betekende dat ik niet de activiteit in 3 verschillende dagdelen kon stoppen maar wel dat het op een goede en snelle manier werkte. Ik heb nu alleen nog maar de activities collection over waar ik de timeOfDay veranderde naar de waar de gebruiker het gezet wilt hebben.

<img width="325" alt="image" src="https://user-images.githubusercontent.com/46448370/229815497-4bf34a2c-6f70-45c6-8797-1feadd21f617.png">

Het ziet er nu zo uit en het is veel minder ingewikkeld. Nu door het gebruiken van de radiobuttons zet je de TimeOfDay naar wat de gebruiker wilt.
