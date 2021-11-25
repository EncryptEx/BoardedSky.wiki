# Voluntariat a Neuroscape
Durant l'estiu, vaig estar programant un videojoc per [Neuroscape](https://neuroscape.ucsf.edu/), amb l'ajuda de en [Roger](https://neuroscape.ucsf.edu/profile/roger-anguera/), el director del departament d'Interactive Media al departament de tecnologia del laboratori. 

Durant les primeres sessions, en Roger m'explicava les bases del Unity i repassàvem conceptes de programació, compartíem dubtes i m'ajudava en la creació de l’esquema del videojoc. 

Les eines més útils durant aquest projecte han sigut:
- [Trello](https://trello.com/)
- [GitHub](https://github.com/)
- [Zoom](https://zoom.com/)

A part de [Unity](https://unity.com/), és clar. 

Ens vam inspirar amb alguns jocs retro com pot ser:
- [Atari Breakout](https://en.wikipedia.org/wiki/Breakout_(video_game))
<img src="https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fi.ytimg.com%2Fvi%2FAMUv8KvVt08%2Fmaxresdefault.jpg&f=1&nofb=1" width="40%">

- [Bubble Break](https://en.wikipedia.org/wiki/Bubble_Shooter)

<img src="https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Falt-til-windows.dk%2Fwp-content%2Fuploads%2F2020%2F03%2FBubble-Shooter.jpg&f=1&nofb=1" width="40%">

- [Pong](https://en.wikipedia.org/wiki/Pong)

<img src="https://external-content.duckduckgo.com/iu/?u=http%3A%2F%2F2.bp.blogspot.com%2F-zz8jemH2Qks%2FULeVoe6_p-I%2FAAAAAAAAAGE%2FScFyprVIG2A%2Fs1600%2FPong-game.jpg&f=1&nofb=1" width="40%">
<br>
<br>
<br>

Aleshores, després de decidir que faria una remasterització de l'Atari Breakout, vaig començar el projecte de Unity i programant les físiques principals del joc. Amb una perspectiva 3D. El jugador colors, llums i una pilota que rebotava contra les parets. 

<img src="https://i.imgur.com/0iWBZY3.png" width="40%">
<br>
<br>
<br>

A continuació vaig decidir afegir-li més interactivitat fent possible la detecció dels controls del jugador per tal de controlar el videojoc. A més, vaig crear els blocs o maons a destruir amb un script de generació similar a una graella utilitzant coordenades cartesianes. 

<img src="https://i.imgur.com/TPP9zPg.png" width="40%">
<br>
<br>
<br>

Una altra millora va ser afegir un marcador per comptar els punts, juntament amb un cronòmetre de partida. També es va afegir la pantalla final (Game Over) amb una animació per part dels maons i la gravetat. 

<img src="https://i.imgur.com/uF9dV2R.png" width="40%">

<img src="https://i.imgur.com/bqso3sC.png" width="40%">

<img src="https://i.imgur.com/KSNBaKL.png" width="40%">
<br>
<br>
<br>

Després vaig decidir dissenyar i programar una pantalla inicial per al joc, però com no sabia quin nom li posaria, vaig decidir deixar-ho per al final. Tanmateix, vaig crear un triangle amb una pilota que idíl·licament hauria d'haver rebotat infinitament, cosa que no va ser i, per tant, vaig decidir canviar completament l'animació física. 

<img src="https://i.imgur.com/SEFVoln.png" width="40%">

<img src="https://i.imgur.com/TBNTuXb.png" width="40%">
<br>
<br><br>


A part de tot això, mitjançant l'eina [Bosca Cecoil](https://boscacecoil.net) vaig crear una melodia retro. A més, vaig millorar la interfície d'usuari (partida) i vaig canviar l'animació de la introducció del joc, que, com havia dit abans, no funcionava l'anterior. 

<img src="https://i.imgur.com/nw94n1S.png" width="40%">

<img src="https://i.imgur.com/96wroJr.png" width="40%">
<br>
<br><br>


En aquest punt del projecte vaig posar-me a treballar amb els menús de joc, opcions, sliders (barres de volum, dificultat)... Amb un fons animat, és clar!

<img src="https://i.imgur.com/JFeafEW.png" width="40%">

<img src="https://i.imgur.com/eji0tCv.png" width="40%">
<br>
<br>
<br>

Com a altra millora important, cal destacar les vides en format gràfic i la traça visual (com si tingués cua o si fos un cometa) de la pilota que el jugador interactua. Es va afegir un sistema de recompenses per a donar continuïtat al joc a l’hora d'aconseguir l'objectiu principal: destruir tots els maons de la pantalla. Si s'aconseguia, n'apareixien de nous i guanyaves una vida extra. 

<img src="https://i.imgur.com/4nwmwlR.png" width="40%">

<img src="https://i.imgur.com/C1Knzss.png" width="20%">
<br>
<br><br>


Més tard, vaig decidir afegir la funció per poder reiniciar el joc un cop la partida s'acabava juntament amb un top 5 de les millors puntuacions de tots els temps. Aquest sistema de Top 5 el vaig programar amb PHP creant una ruta accessible, una contrasenya (similar a una API privada) per tal de fer INSERT (inserir) o SELECT (seleccionar) (llenguatge SQL) elements de la base de dades. 

<img src="https://i.imgur.com/nWiWydq.png" width="40%">

<img src="https://i.imgur.com/02CYOKF.png" width="40%">
<br>
<br>
<br>

Com a toc decoratiu vaig inventar-me un sistema per fer un Fade-In i un Fade-Out (transicions) entre escenes del videojoc insirades en [Overcooked](https://es.wikipedia.org/wiki/Overcooked)

<img src="https://i.imgur.com/2qtSKtZ.png" width="40%">

<img src="https://i.imgur.com/1LT0fP5.png" width="40%">
<br>
<br>
<br>

Per acabar i poder fer el joc més fàcil d'entendre, vaig preparar un tutorial interactiu per a ensenyar al jugador els controls bàsics, les mecàniques, així com els PowerUPs i el turbo (nitro)

<img src="https://i.imgur.com/TohL6nK.png" width="40%">

<img src="https://i.imgur.com/9h0pKpE.png" width="40%">

<img src="https://i.imgur.com/Yf4xxoJ.png" width="40%">
<br>
<br><br>


Vull agrair-li a en Roger d'haver pogut gaudir d'una experiència tan útil, divertida i sobretot, única, així com la meva escola i el professorat que ha fet la part logística per dur-ho a terme: [Sant Andreu de Natzaret](https://standreu.org) i [FabLab Badalona](https://bdnlab.org/fablab/). 

Podeu descarregar el videojoc en aquest enllaç (Windows, descomprimir i executar): [Clic aquí](https://github.com/EncryptEx/BoardedSky/releases/download/v.1.0/BoardedSky.1.0.Binary.Executable.zip)

També el podeu gaudir en versió en línia (per a qualsevol ordinador): [Clic Aquí](https://unity.encryptex.me/) (triga una mica a carregar)
