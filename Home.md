# WIKI Star

# Project 2: Using a set of raspberry PI to compose, record,encode and stream a set of camera streams.

## Liens importants

Lien 1 : [Create a mosaic out of several input videos](https://trac.ffmpeg.org/wiki/Create%20a%20mosaic%20out%20of%20several%20input%20videos)

Lien 2 : [Gstreamer cheat sheet](http://wiki.oz9aec.net/index.php/Gstreamer_cheat_sheet#Text_Overlay)

Lien 3 : [Comparaison des solutions de vidéo-streaming sur Raspberry Pi 2](http://stephane.lavirotte.com/perso/rov/video_streaming_pi2.html)

Lien 4 : [Example 17 : Webinars and Video Conferences in Full HD with the Janus WebRTC Gateway](http://www.linux-projects.org/modules/sections/index.php?op=viewarticle&artid=16#example17)

Lien 5 : [Building a Raspberry Pi 2 WebRTC camera](http://www.rs-online.com/designspark/electronics/blog/building-a-raspberry-pi-2-webrtc-camera)

Lien 6 : [Github : Janus WebRTC Gateway](https://github.com/meetecho/janus-gateway)

Video 1 : [Webcam server Raspberry Pi](https://www.youtube.com/watch?v=1yGi7_bWbFU)


## Tâches


### Partie 1

#### Camera -> Rasp 

* Découvrir caméra
* Récupérer le flux provenant de la caméra
* Envoyer le flux sur le client

#### Client (Partie graphique)

* Montage vidéo web

#### VM (Partie non-graphique) : attention à la CPU et la RAM

Technologie au choix : Java, NodeJS.

* Décodage du format
* Recevoir le flux
* Envoyer flux aux clients