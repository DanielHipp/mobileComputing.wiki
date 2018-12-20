Texte und Bilder werden als String versendet.
Texte müssen mit einem 'S' beginnen zb, der Text ="HalloWelt" wird versendet als "SHalloWelt"
Bilder werden als Binärbilder der größe 16x16 umgewandelt. Dieses Array wird zu einem 1x256 Vektor umgewandelt und als String dargestellt, z.B. = "00101001101..." dieser String muss mit einem führenden "I" versehen werden.
Der zu versendende String für die Darstellung eines Bildes ist demnach "I00101001101...".