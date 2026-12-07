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
<h4> <a id="Idee"> &#10122; &nbsp Die Idee</a> </h4>
Mit der Ideenfindung haben wir uns am Anfang sehr schwergetan. Unser Problem war nicht, dass wir keine Ideen hatten, sondern vielmehr der noch fehlende Überblick, was in dieser Zeit umsetzbar ist und was uns auch über den gesamten Zeitraum Spaß machen könnte. Zuerst hatten wir überlegt, ob wir nicht ein Videospiel programmieren wollen, aber uns ist schnell aufgefallen, dass wir lieber auch mit etwas Hardware arbeiten wollten. Schließlich haben wir einen Roboterarm aus einem Holzbauset gesehen. Dadurch sind wir dann auf die Idee gekommen, einen Roboterarm zu unserem Projekt zu machen. Diese Idee schien für uns perfekt. Unser Plan war es, einen Arduino als Herzstück des Roboterarms zu benutzen, da wir mit dem Arduino schon in den letzten Schuljahren vertraut gemacht wurden. Als Ziel hatten wir uns gemacht, einen Roboter zu kreieren, der Gegenstände aufheben kann und sie an anderer Stelle wieder absetzen kann. Dazu sollte er sich weitestgehend in alle Richtungen drehen können und eine möglichst lange Reichweite haben.
<h4> <a id="Arduino"> &#10122; &nbsp Arduino & Servosteckboard PCA9685</a> </h4>

Für das Projekt haben wurde ein Arduino Uno verwendet. Dieser bot aufgrund seiner Variabilität und den bereits in der 9. Klasse erworbenen Kenntnissen im Informatikunterricht die beste Grundlage für einen schnellen Start in das Projekt. Dieser stößt allerdings beim Betreiben von Servos schnell and seine Grenzen, weshalb ein Servosteckboard PCA9685 angeschlossen werden musste, um alle Servos gleichzeitig zu betreiben, ohne eine Überlastung des Arduinos zu riskieren. Das Servosteckboard benötigt allerdings eine andere Programmierung, die über die Adafruit_PWMServoDriver Bibliothek definiert wird. Die Verbindung von Servosteckboard und Arduino wird über die Wire Bibliothek geregelt.

<h4> <a id="Programm"> &#10122; &nbsp Verwendete Programme</a> </h4>
<li>Arduino IDE</li>
Durch das Wählen des Arduinos als Mikrocontroller und unser Vorwissen aus der 9. Klasse war Arduino IDE als Programm gesetzt. Dort wurde der Code geschrieben und auf den Arduino gespielt, weshalb es den Hauptteil unseres Projektes beinhaltet.
<li>GitHub</li>
<h4> <a id="Programmierung"> &#10122; &nbsp Die Programmierung</a> </h4>
Zuerst wurde das Proof of Concept für das Steuern von Servos mit einem Joystick programmiert. Dies konnte noch mit dem Vorwissen und ohne das Servosteckboard gelöst werden.

<details> 
	<summary> 1. Proof of Concept</summary>
	
<img width="951" height="662" alt="image" src="https://github.com/user-attachments/assets/69ddf18d-9de7-4c1a-a346-c0b968a4eec1" />

</details>

Stundenblog: https://github.com/ThiloConrad/Profilseminar-Stundenblog-FieteThilo
