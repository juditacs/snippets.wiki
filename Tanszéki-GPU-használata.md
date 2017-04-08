# Linux

A gépen Ubuntu fut, amit mindenkinek legalább alapszinten ismernie kell.
Rengeteg bevezető található az interneten, ez pl. nagyjából lefedi a minimumot: https://learncodethehardway.org/unix/bash_cheat_sheet.pdf

# További eszközök

## Tmux

Érdemes mindent valamilyen terminál multiplexerben futtatni, hogy a processzek életciklusa nem kötődjön az SSH kapcsolathoz. Mi a tmuxot ajánljuk: https://tmux.github.io/

## Szövegszerkesztő

Ha jót akarsz magadnak, akkor nem használsz IDE-t minden minimális módosításhoz, mert jóval lassabban fogsz tudni fejleszteni. Érdemes megismerkedni valamelyik karakteres szövegszerkesztővel. Mi VIM-et használunk, itt egy online bevezető: http://www.openvim.com/

## Monitorozás

A futó processzeidet mindig érdemes monitorozni. Kézzel a `htop` segítségével tudod nézni, hogy CPU és memóriahasználatban hogy állsz, a GPU használatát pedeg az `nvidia-smi` jeleníti meg.

Hosszabb feldolgozások (sok millió soros fájlok) esetén mindig logold a haladást, különben nehéz megmondani, hogy mennyi van még hátra. Ennek legegyszerűbb módja egymillió soronként egy debug üzenet írása az STDERR-re (sosem az STDOUT-ra, tehát nem `print("{}".format(line_counter)` ). A Python `logging` modul biztosít további lehetőségeket.

# Python környezet

## virtualenv, virtualenvwrapper

A központ Python install helyett mindenkinek saját virtualenvben kell dolgoznia. A `virtualenv` egy olyan elkülönített Python környezet, amibe a rendszertől függetlenül, sudo jog nélkül lehet csomagokat telepíteni. A különböző virtualenvek egymást nem befolyásolják. A virtualenv dokumentációja itt található: https://virtualenv.pypa.io/en/stable/

Létezik egy `virtualenvwrapper` nevű scriptgyűjtemény, ami megkönnyíti a virtualenvek használatát (de nélküle se nehéz boldogulni), ennek dokumentációja itt található: https://virtualenvwrapper.readthedocs.io/en/latest/

Arra érdemes figyelni, hogy az `virtualenv`, illetve az `mkvirtualenv` (ezt a virtualenvwrapper szolgáltatja) alapértelmezetten Python2-es envet hoz létre. A `-p` kapcsolóval lehet megadni, hogy melyik python interpretert használja:

    mkvirtualenv azenpicienvem -p /usr/bin/python3

## pip

A Python alapértelmezett csomagkezelőjével sudo jog nélkül tudtok telepíteni csomagokat

    pip install tensorflow-gpu

## Jupyter

Jupytert (`pip install jupyter`) lehet a szerveren futtatni és port forwarddal lokális böngészőben használni.

Jupyter indítása a szerveren a 8088-as porton (ha foglalt a port, akkor a következőn indítja):

    jupyter notebook --port=8088 --ip=0.0.0.0 --no-browser

Port forward a lokális 8088-as portra (nem kötelező ugyanazt a portot használni, mint a szerveren, csak akkor a tokenes url-ben is át kell írni):

    ssh -L 8088:localhost:8088 <szerver elérhetőség> -N

Windows alatt nem tudom hogyan kell port forwardolni, ha valaki tudja, ne tartsa magában.

A jupyter új verziója betesz egy tokent az url-be, és kiírja a tokennel ellátott url-t indítás után. Ezt kell használni a lokál gépen a kedvenc böngészőnkben:

    http://0.0.0.0:8088/?token=<hosszú token>

A Jupyter hajlamos szépen lassan elfogyasztani a memóriát, főleg, ha GPU-t is használunk, ezért ha nem használod, kérlek állítsd le.

Jupyter témák: https://github.com/dunovank/jupyter-themes

Jupyter VIM plugin: https://github.com/lambdalisue/jupyter-vim-binding

## Keras futtatás egy GPU-n

A gépben két GPU van, amit a keras alapértelmezetten egyszerre használ. Azt kérjük, hogy egyelőre használjatok csak egyszerre egyet.

A `CUDA_VISIBLE_DEVICES` környezeti változóval lehet beállítani, hogy melyik kártyát használja. A kártyákat használatát az `nvidia-smi` paranccsal lehet megnézni.

Például az 0-s kártya foglaltsága esetén, a következő paranccsal lehet csak az 1-es kártyát használni:

    CUDA_VISIBLE_DEVICES="1" python szuperscriptem.py

# Kérdések

## Hogy érem el a gépet?

Kérésre készítek usert és megadom a gép elérhetőségét.

## Hová tehetem az adataimat?

A saját home-odba dolgozz. A `cd` parancs paraméter nélkül a saját home-odba lép be (egyébként belépés után is oda kerülsz).

## Szeretnék több napos processzt indítani, hogyan tehetem meg?

Amennyiben nem használt GPU-t a processzed és a memóriahasználat se lesz nagyon nagy, nyugodtan indíthatsz hosszabb feldolgozásokat, de állítsd a prioritását alacsonyabbra:

    nice -n 20 <parancs>

Már futó processz prioritását a `renice` paranccsal lehet megváltoztatni.

## Lefoglaltam X időszakra, de nem leszek gép előtt az időszak kezdetén.

Legegyszerűbben az `at` paranccsal lehet időzíteni egy adott parancsot, a `crontab` szolgáltat jóval több lehetőséget: https://www.howtogeek.com/101288/how-to-schedule-tasks-on-linux-an-introduction-to-crontab-files/

## Windows-om van, milyen ssh klienst használjak?

A MobaXterm-et szokták dícsérni.

## Lefoglaltam a gépet, de még valaki más használja VAGY mindjárt lejár az időm, de még nem fejeződött be a futtatásom.

Erre még nincs kialakult policy, nyilván nem fogjuk azonnal kilőni a processzeket, de nem is dícsérjük meg az illetőt, akinek túllóg. Ha nagyon belelóg valakiébe, akkor esetleg meg lehet beszélni egy cserét.