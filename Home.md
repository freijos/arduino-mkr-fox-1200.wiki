# Prérequis
carte MKR FOX 1200 brancher au PC
compte sigfox : https://backend.sigfox.com/auth/login
posséder arduino : https://www.arduino.cc/en/software
![download arduino image](https://github.com/divtec-cejef/2022-msc-32-iot-arduino-freijos/blob/Master/image/downoal%20arduino.PNG)

# configuration
quand vous avez bracher la carte et que vous avez ouvert arduino, aller dans _outils_, _type de carte_ puis sélectionné la carte _MKR FOX 1200_.
Ensuite aller sur _outils_ puis _port_ et finalement sélectionné votre carte


# Device / Device type
## Device type
Il faudra créer un device type pour y mettre notre device pour lui envoyé la température et l'humidité
Dans _custom configuration_ ça serra comment sigfox va interprété ce qu'il reçois
![device type image](https://github.com/divtec-cejef/2022-msc-32-iot-arduino-freijos/blob/Master/image/device%20type.PNG)
## Device
Pour créer notre device, il faudra déjà avoir fait le device type avant.
![device image](https://github.com/divtec-cejef/2022-msc-32-iot-arduino-freijos/blob/Master/image/device.PNG)

pour l'identifier, il faudrat mettre le "code" qu'il y a sous la carte, ou alors si vous ne l'avez pas il faudra le récupérer par code
pour le PAC, il faudra le récupéré par code
![PAC image](https://github.com/divtec-cejef/2022-msc-32-iot-arduino-freijos/blob/Master/image/code%20r%C3%A9cupe%20PAC.PNG)

# envoyer les information grâce à arduino
voici le code pour envoyer les information que la carte reçois
![code température 1 image](https://github.com/divtec-cejef/2022-msc-32-iot-arduino-freijos/blob/Master/image/code%20temp%C3%A9rature%201.PNG)
![code température 2 image](https://github.com/divtec-cejef/2022-msc-32-iot-arduino-freijos/blob/Master/image/code%20temp%C3%A9rature%202.PNG)

# Schéma communication Arduino avec backend.sigfox
![schéma communication image](https://github.com/divtec-cejef/2022-msc-32-iot-arduino-freijos/blob/Master/image/Sh%C3%A9mat%20IOT.PNG)