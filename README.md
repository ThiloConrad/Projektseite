<html>
<head>
<h1 align="center">Der fantastische Roboterarm - Projektseite</h1> 
</head>
<h3 align="center"> Ein Projekt von Thilo Conrad und Fiete Oldenettel</h3>
<h3 align="left">Stormarnschule Ahrensburg <br/> Informatik, Bl <br/> Schuljahr 2026/27, 1. Halbjahr </br> </h3> </div>
<h3 align="left"> &#10132; <a href="https://github.com/ThiloConrad/Profilseminar-Stundenblog-FieteThilo"> Stundenprotokolle</a> </h3> 
<br>
<img align="center" width="500" height="800" src="IMG_20261027_101406.jpg">



<br>
<hr>
<h3>Navigation</h3>

<b>1. Grundlagen</b>	

<ul>
	<li> <a href="#Arduino"> Arduino & Servosteckboard PCA9685 </a> </li>
	<li> <a href="#Programm"> Verwendete Programme </a> </li>
	<li> <a href="#Lernprozess"> Erlenen der benötigten Fähigkeiten </a> </li>
</ul>

<b>2. Das Projekt</b>	

<ul>
	<li> <a href="#Idee"> Die Idee </a> </li> 
	<li> <a href="#Entwicklungsprozess"> Entwicklungsprozess </a> </li>
	<li> <a href="#Software"> softwaretechnische Umsetzung </a> </li> 
	<li> <a href="#Hardware"> hardwaretechnische Umsetzung </a> </li>
	<li> <a href="#Produkt"> Das Endprodukt </a> </li>
</ul>

<b>3. Reflexion</b>

<ul>
	<li> <a href="#Reflexion"> Reflexion und Fazit des Projektes </a> </li>
	<li> <a href="#Ausblick"> Ausblick auf kommende Veränderungen </a> </li>
</ul>

<hr>
<h4> <a id="Arduino"> &#10122; &nbsp Arduino & Servosteckboard PCA9685</a> </h4>

Für das Projekt haben wurde ein Arduino Uno verwendet. Dieser bot aufgrund seiner Variabilität und den bereits in der 9. Klasse erworbenen Kenntnissen im Informatikunterricht die beste Grundlage für einen schnellen Start in das Projekt. Dieser stößt allerdings beim Betreiben von Servos schnell and seine Grenzen, weshalb ein Servosteckboard PCA9685 angeschlossen werden musste, um alle Servos gleichzeitig zu betreiben, ohne eine Überlastung des Arduinos zu riskieren. Das Servosteckboard benötigt allerdings eine andere Programmierung, die über die Adafruit_PWMServoDriver Bibliothek definiert wird. Die Verbindung von Servosteckboard und Arduino wird über die Wire Bibliothek geregelt.

<h4> <a id="Programm"> &#10122; &nbsp Verwendete Programme</a> </h4>
<li>Arduino IDE</li>
Durch das Wählen des Arduinos als Mikrocontroller und unser Vorwissen aus der 9. Klasse war Arduino IDE als Programm gesetzt. Dort wurde der Code geschrieben und auf den Arduino gespielt, weshalb es den Hauptteil unseres Projektes beinhaltet.

<li>GitHub</li>

Stundenblog: https://github.com/ThiloConrad/Profilseminar-Stundenblog-FieteThilo
