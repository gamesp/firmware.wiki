# Interface

To send messages between robot and app we use [json](http://www.json.org/) data interchange standard.

## Keys-values (Robot to App):

"idRobota": id of the robot, the ssid of the access point. Ex: "Robota-E823"

"mov": Command executed, see below

"X": Coordenate X (integer) at the board

"Y": Coordenate Y (integer) at the board

"compass": Cardinal point pointing the front of robot. Values N(orth), S(outh), E(ast), W(est).

"state": keep alive every five seconds, broadcast to all clients. Ex: "ON 23"


###  Commands

Letters upcase
* "F" : forward, go forward
* "R" : right, turn right
* "L" : left, turn left
* "B" : back, go back
* "S" : Sleep/Stop the robot

## Keys-values (App to Robot):

"UD": didactic unit. Ex: "Free", "1", "2", "Zleep"

"X": Coordenate X (integer) at the board

"Y": Coordenate Y (integer) at the board

"compass": Cardinal point pointing the front of robot. Values N(orth), S(outh), E(ast), W(est).

"comands": String with the all of commands. Ex: "FFLFRB"

"cell": Type of cell for each command. Ex: "AAWXWO"


### Cell type

* "A" : smile

![smile](https://github.com/gamesp/firmware-WS/blob/onlyAP/images/smile.jpg)
* "X" : wrong cell

![disgust](https://github.com/gamesp/firmware-WS/blob/onlyAP/images/disgust.jpg)
* "O" : surprise

![ok](https://github.com/gamesp/firmware-WS/blob/onlyAP/images/ok.jpg)
* "W" : wait

![wait](https://github.com/gamesp/firmware-WS/blob/onlyAP/images/wait.jpg)
* "H" : home

![logo](https://github.com/gamesp/firmware-WS/blob/onlyAP/images/logo.jpg)
* "Z" : sleep

![sleep](https://github.com/gamesp/firmware-WS/blob/onlyAP/images/sleep.jpg)
