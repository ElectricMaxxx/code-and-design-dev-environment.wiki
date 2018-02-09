# Infrastruktur

## Ziel

Wir wollen unser erstes Lauffähiges `PHP` haben, welches mit hilfe eines Servers ein HTML File ausliefert. Das sollte so nah wie Möglich am realen WebServer sein.

## Herleitung

Unser Ziel hat nun wohl doch einige Buzz-Words, die einigen vielleicht noch nicht so bekannt vorkommen könen.
Darum lasst uns mal ein kleines Spiel spielen.

Idee: Wie funktioniert die Kommunikation einer Web-Applikation. Wer könnte da noch mit spielen wollen?

Weiter Fragen, die wir klären sollten:

- Warum will ich das Setup auf dem eigenen Rechner aufsetzen?
- Warum haben wir uns gestern beim Javascript (React) dazu keine Gedanken gemacht?

## Der Tweet

Bis gestern Abend wusste ich wie ich euch das Setup aufsetzen lassen würde wollen. Dann habe ich einmal die Power meiner Twitter Follower eingesetzt: https://twitter.com/ElectricMaxxx/status/961706497532145664

Nun haben wir ein paar mehr Möglichkeiten:

- [Homestead](https://github.com/ElectricMaxxx/code-and-design-dev-environment/wiki/Homestead)
- [VirtualBox + Ubuntu.iso + Installieren](https://github.com/ElectricMaxxx/code-and-design-dev-environment/wiki/Virtualbox-mit-einer-Ubuntu-ISO)
- [XAMPP](https://github.com/ElectricMaxxx/code-and-design-dev-environment/wiki/XAMPP)
- [Docker + docker-compose.yml](https://github.com/ElectricMaxxx/code-and-design-dev-environment/wiki/docker-und-docker-compose)
- [EasyPHP](https://github.com/ElectricMaxxx/code-and-design-dev-environment/wiki/EasyPHP)

Wir nehmen uns jetzt 30 Minuten Zeit mit eine Idee pro Team und setzen es einfach auf. Danach hätte ich gerne Feedback in Form von Noten:

1. Aufwand in der Instellation
2. Funktionsfähigkeit
3. Dokumentation
b

Bitte gebt zu jedem Punkt auch noch eine kurze Erklärung. Was hätte euch gefehlt, was hat euch enttäuscht. Was hat super geklappt.

Ziel solle es sein, dass ihr eine Datei `index.php` anlegt mit folgendem Inhalt:
```php
<?php

echo "<h1>Hello World</h1>",
```

Das Ergebniss soll der Server ausspielen können.