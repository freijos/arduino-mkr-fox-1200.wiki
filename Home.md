# Prérequis
carte MKR FOX 1200 brancher au PC
compte sigfox : https://backend.sigfox.com/auth/login
posséder arduino : https://www.arduino.cc/en/software

# configuration
quand vous avez bracher la carte et que vous avez ouvert arduino, aller dans _outils_, _type de carte_ puis sélectionné la carte _MKR FOX 1200_.
Ensuite aller sur _outils_ puis _port_ et finalement sélectionné votre carte


# Device / Device type
## Device type
Il faudra créer un device type pour y mettre notre device pour lui envoyé la température et l'humidité
Dans _custom configuration_ ça serra comment sigfox va interprété ce qu'il reçois
## Device
Pour créer notre device, il faudra déjà avoir fait le device type avant.

pour l'identifier, il faudrat mettre le "code" qu'il y a sous la carte, ou alors si vous ne l'avez pas il faudra le récupérer par code
pour le PAC, il faudra le récupéré par code

