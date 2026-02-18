[Comandos utilizados en el modulo III.txt](https://github.com/user-attachments/files/25381326/Comandos.utilizados.en.el.modulo.III.txt)


Comandos usados practica 1

1) sudo nano /etc/default/ grub
2)20 
3) control + x
4) sudo grub2-mkconfig -o /boot/grub2/grub.cfg
5)reboot
6)E
7)init =/bin/sh + control x
8)mount -0 remount,rw /
9)passed root
10 )1234 + 1234
11)touch /.autorelabel
12) exec /sbin/init

Comandos usados practica 2

scrip #1

1) sudo nano (respaldo.sh)
2) #!/bin/bash

3)fecha=$(date +%d-%m-%Y%H%M%)

4) tar -czvf /home/ $(whoami)/backup_& fecha.tar.gz /home/$(whoami) control + 0 

5) sudo chmod 777 respaldo.sh

6)./respaldo.sh

script#2

1)sudo nano ipconfig .sh

2) #!/bin/bas 

3) read -P "ingrese el nombre del archivo sin la extensión:" nombre 

4)CD Desktop 

Ifconfig >> "$nombre.txt"

5) cat "$nombre"

6) sudo chmod 777

7)ipconfig.sh


Comandos usados practica 3

1) sudo systemctl status sshd 

2)ssh robert@+ dirreción IP

3)yes + contraseña 

4) ssh-keygen -t rsa -b 4096

5) SCP copiar la dirección de la llave + robert@192.168.1.12: home/robert

6)fedora: mkdir  -p  ~/.ssh

7) cat  ~/id_rsa.pub + copiar 


8)CD .ssh 

9) nano authorized_keys 

10) pegar la clave 

11) ipconfig/ifconfig 
