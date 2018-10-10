    $ sudo apt-get install xfonts-base
    $ sudo echo vga16fb >> /etc/modules
    ( /etc/modules: Permission denied な場合は $ su して # echo vga16fb >> /etc/modules する )
    $ sudo reboot
    $ sudo aptitude install jfbterm
    $ jfbterm -q