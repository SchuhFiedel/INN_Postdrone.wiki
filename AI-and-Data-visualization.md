Aus der Recherche haben sich zwei vielversprechende Anleitungen herauskristallisiert.

1.https://github.com/mileyan/pseudo_lidar
Hier wird eine klare Anleitung geben wie man sich das KITTI Dataset herunterlädt. Wie man das Stereo Model trainiert.
Jedoch ist der große Vorteil, dass sie ein bereits zwei vortrainierte Modele namens AVOD und Frustum-PointNets zur Verfügung stellen. Damit erspart man sich die 
Zeit, um die Model selbst zu trainieren. Man muss dazu sagen, dass es sich bei beiden um ein 3D Objekt Detektion Model handelt.

2.https://github.com/maudzung/Complex-YOLOv4-Pytorch
Hierbei handelt es sich um ein Model basierend auf dem YOLOv4 Model um Objekte zu erkennen. Auch hier wird ein gute Installationsanleitung gegeben.
Auch hier wird zu Beginn das KITTI Dataset benötigt. In dieser Anleitung wird auch die Möglichkeit geboten, sich das bereits trainierte Model zu installieren. Weites wird auch beschrieben, wie man das Model parallel von verschiedenen Maschinen aus trainieren kann.

Im Grunde muss jetzt evaluiert werden -mit den Lidar-Daten von uns-, welches Model eine bessere Genauigkeit besitzt. Da es sich bei AVOD,Frustum-PointNets und YOLOv4 um vielversprechende Kandidaten handelt. Alle erkennen 3D Objekte und verwenden dasselbe Datenset zum Trainieren bzw. wurden damit trainiert. 

