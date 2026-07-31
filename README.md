# Создаём образ для wfbng на raspberry
    с гита качаем образ и через pi imager загружаем
        https://github.com/svpcom/wfb-ng

# Подключаем ssh к распберри для более удобной работы
    sudo nmcli connection add \
        type ethernet \
        ifname enx00e04c211e6d \        // Название лан конекта
        con-name raspberry-shared \
        ipv4.method shared \
        ipv4.addresses 10.42.0.1/24 \
        ipv6.method disabled

    sudo nmcli connection up raspberry-shared


    Режим shared автоматически:
        назначит ПК адрес 10.42.0.1;
        выдаст Raspberry адрес 10.42.0.x;
        включит маршрутизацию и NAT;
        даст Raspberry доступ в интернет через ПК.


    повторяем для второй

    sudo nmcli connection add \
        type ethernet \
        ifname enxf8e43bbb8aaf \        // Название лан конекта / меняем
        con-name raspberry2-shared \    // меняем
        ipv4.method shared \
        ipv4.addresses 10.43.0.1/24 \   // меняем
        ipv6.method disabled

    sudo nmcli connection up raspberry2-shared  // меняем
    
    В моём случае:
    первая Raspberry: 10.42.0.80        // пароль raspberry
    вторая Raspberry: 10.43.0.211       // пароль raspberry
    
    соответственно:
    ssh pi@10.43.0.211
    ssh pi@10.42.0.80

# Проверим на какой расберри стоит камера
    sudo apt update
    sudo apt install --only-upgrade libcamera0.3 rpicam-apps
    sudo ldconfig // обновим пакеты

    Затем проверьте:
        rpicam-hello --list-cameras

# Для AWUS036ACH нужен драйвер RTL8812AU
    Требуется установка обновлённого драйвера т.к. лежащий в образе драйвер устарел и не собриается с Linux 6.1. 
        https://github.com/svpcom/rtl8812au

    cd ~
    git clone --branch v5.2.20 https://github.com/svpcom/rtl8812au.git rtl8812au-wfb
    cd rtl8812au-wfb
    git checkout be10cbbbd9b6b5325554a06a0132985a6b890175

    sed -i 's/CONFIG_PLATFORM_I386_PC = y/CONFIG_PLATFORM_I386_PC = n/' Makefile
    sed -i 's/CONFIG_PLATFORM_ARM_RPI = n/CONFIG_PLATFORM_ARM_RPI = y/' Makefile

    make -j4
    sudo install -D -m 0644 88XXau_wfb.ko \
    "/lib/modules/$(uname -r)/updates/88XXau_wfb.ko"

    sudo depmod -a
    sudo modprobe 88XXau_wfb
    

    Но скорее всего сборка не пройдёт, тогда после нужно выполнить ряд команд

    Откройте:
        sudo nano /boot/config.txt

    В секции [all] добавьте:
        arm_64bit=0

    sudo reboot

    После повторного SSH-подключения обязательно проверьте:
        uname -m
        uname -r
        ls -ld /lib/modules/$(uname -r)/build
    Ожидается:
        armv7l
        6.1.21-v7l+
        /lib/modules/6.1.21-v7l+/build

    Только после этого продолжайте — заново клонировать репозиторий не нужно:
        cd ~/rtl8812au-wfb

        make -j4

        sudo install -D -m 0644 88XXau_wfb.ko \
        "/lib/modules/$(uname -r)/updates/88XXau_wfb.ko"

        sudo depmod -a
        sudo modprobe 88XXau_wfb

    Проверим:
        iw dev
        ethtool -i wlan0

# Далее надо выставить одинаковые радиоконфигурации на Raspberry
    На обеих откройте:
        sudo nano /etc/wifibroadcast.cfg
    
    Установите:
        wifi_channel = 1

        [base]
        bandwidth = 20
        force_vht = False
        short_gi = False
        stbc = 0
        ldpc = 0
        mcs_index = 1

    На обеих в /etc/default/wifibroadcast замените автопоиск:
        #WFB_NICS="$(wfb-nics)"
        WFB_NICS="wlan0"

# Настроить камеру и зеркало TX
    На 10.42.0.80:
        sudo nano /etc/systemd/system/fpv-camera.service
    В секции [Service] оставьте только один активный ExecStart:
        ExecStart=/bin/sh -c 'rpicam-vid --width 1280 --height 720 --framerate 30 --bitrate 4000000 --codec h264 --profile high --inline --intra 30 -t 0 -n -o - | gst-launch-1.0 fdsrc fd=0 do-timestamp=true ! video/x-h264,stream-format=byte-stream,framerate=30/1 ! h264parse ! rtph264pay config-interval=1 pt=96 mtu=1400 aggregate-mode=zero-latency ! tee name=t t. ! queue ! udpsink host=127.0.0.1 port=5602 sync=false async=false t. ! queue ! udpsink host=127.0.0.1 port=5600 sync=false async=false'
    Запустите передатчик:
        sudo systemctl daemon-reload
        sudo systemctl disable --now wifibroadcast@gs fpv-video osd
        sudo systemctl enable --now wifibroadcast wifibroadcast@drone
        sudo systemctl enable --now fpv-camera rtsp@h264
    На приёмнике:
        sudo systemctl disable --now wifibroadcast@drone fpv-camera
        sudo systemctl enable --now wifibroadcast wifibroadcast@gs
        sudo systemctl enable --now rtsp@h264
    Проверка радиолинии на приёмнике:
        wfb-cli gs

# Просмотр что выводят распберри на эфир
    Терминал 1:
        ffplay -fflags nobuffer -flags low_delay -framedrop \
        -window_title "TX DIRECT" \
        rtsp://10.42.0.80:8554/wfb &
    Терминал 2:
        ffplay -fflags nobuffer -flags low_delay -framedrop \
        -window_title "RX WFB" \
        rtsp://10.43.0.211:8554/wfb &

# Для смены длины пакеты нужно
    На передатчике откройте службу:
        sudo systemctl edit --full fpv-camera

    И нужно поменять значение mtu на длину, которая нужна. Н-р: 
        mtu=600

    Затем:
        sudo systemctl daemon-reload
        sudo systemctl restart fpv-camera
        sudo systemctl status fpv-camera

    Проверить фактические размеры UDP-пакетов:
        sudo tcpdump -ni lo udp port 5600 -c 30

    Рекомендуемые начальные значения:
        DSSS 1 Мбит/с: mtu=400–500, битрейт видео около 250–300 кбит/с;
        DSSS 2 Мбит/с: mtu=600–800, битрейт около 500–600 кбит/с;
        CCK 5.5/11 Мбит/с: mtu=1000–1400.


# Важное уточнение
    Для того чтобы на канале 2.4 ГГц был DSSS, а не OFDM нужно поставить модуль AWUS036NHA на передатчик.
