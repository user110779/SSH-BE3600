# SSH-BE3600
Команди та скрипти SSH BE3600
Скрипт для швидкого запуску
Створити в консолі (це гарантує правильне кодування):
* ** printf "#!/bin/sh\n/etc/init.d/miwifi-logd stop; /etc/init.d/milog stop; /etc/init.d/stat_chain stop; /etc/init.d/xq_info_sync_mqtt stop; /etc/init.d/miwifi-discovery stop; echo 3 > /proc/sys/vm/drop_caches; free -m; cat /sys/class/thermal/thermal_zone0/temp" > /data/clean.sh

Даємо йому права на запуск:
* ** chmod +x /data/clean.sh
або
* ** chmod 755 /data/clean.sh

Запускаємо все однією короткою командою:
* ** /data/clean.sh
або
* ** sh /data/clean.sh
---

Супер-команда «все в одному» (копіюєш, вставляєш у консоль, тиснеш Enter):
* ** echo "127.0.0.1 data.mistat.xiaomi.com log.ad.xiaomi.com stat.miwifi.com" >> /etc/hosts && killall -9 miwifi-logd milog && free -m
---

універсальна команда

* ** echo "127.0.0.1 data.mistat.xiaomi.com log.ad.xiaomi.com stat.miwifi.com api.miwifi.com" >> /etc/hosts && killall -9 miwifi-logd milog stat_chain 2>/dev/null; sync && echo 3 > /proc/sys/vm/drop_caches && free -m && echo "Temp: $(( $(cat /sys/class/thermal/thermal_zone0/temp) / 1000 ))°C"

* ** echo "127.0.0.1 data.mistat.xiaomi.com log.ad.xiaomi.com stat.miwifi.com api.miwifi.com" >> /etc/hosts && killall -9 miwifi-logd milog stat_chain; sync && echo 3 > /proc/sys/vm/drop_caches && free -m && echo "Temp: $(cat /sys/class/thermal/thermal_zone0/temp | cut -c1-2)°C" ;
або
* ** echo "192.168.31.254 data.mistat.xiaomi.com log.ad.xiaomi.com stat.miwifi.com api.miwifi.com" >> /etc/hosts && for p in miwifi-logd milog stat_chain; do killall -STOP $p || killall -9 $p; done && sync && echo 3 > /proc/sys/vm/drop_caches && free -m && echo "Temp: $(cat /sys/class/thermal/thermal_zone0/temp | cut -c1-2)°C"
або +++
* ** echo "192.168.31.254 data.mistat.xiaomi.com log.ad.xiaomi.com stat.miwifi.com api.miwifi.com" >> /etc/hosts && ps | grep -E 'log|stat' | grep -v grep | awk '{print $1}' | xargs kill -STOP 2>/dev/null && sync && echo 3 > /proc/sys/vm/drop_caches && free -m && echo "Temp: $(( $(cat /sys/class/thermal/thermal_zone0/temp) / 1000 ))°C"

---

Що це дасть?
Ця команда одразу заблокує рекламу, вб'є логери та покаже, скільки пам'яті звільнилося і температуру процессора.
Процесор: Звільниться кілька відсотків потужності, які раніше йшли на шифрування звітів для Китаю.
Трафік: Роутер перестане постійно «стукати» за кордон.
Безпека: Менше шансів, що прилетить якесь "криве" оновлення без твого відома.
---


Перевірка блокування телеметрії:
* ** ping data.mistat.xiaomi.com
Має показувати PING data.mistat.xiaomi.com (127.0.0.1).

очищення кешу пам'яті: 
* ** echo 3 > /proc/sys/vm/drop_caches

Перевірка вільної пам'яті:
* ** free -m
63836 - 68504 зафіксовано

Температура процесора (якщо підтримується моделлю):
* ** t_sensor
або
* ** cat /sys/class/thermal/thermal_zone0/temp
* ** echo $(cat /sys/class/thermal/thermal_zone0/temp | cut -c1-2)°C
* ** echo $(($(cat /sys/class/thermal/thermal_zone0/temp) / 1000))°C
 62000 зафіксовано 65700

Перевірка вмісту hosts (чи нічого не злетіло):
* ** cat /etc/hosts

Перевірка останніх подій у системі:
* ** dmesg | tail -n 20

Навантаження на процесор в реальному часі:
* ** top
(Натисни Q, щоб вийти. Дивись на CPU usage та процеси, які їдять найбільше).

Статус Wi-Fi клієнтів (хто підключений і з яким сигналом):
* ** iwinfo

Перевірка аптайму (скільки працює без перезавантаження):
* ** uptime

------------------------------------------------------------

Все разом що я тестував і з чого склав чітку інструкцію вище

------------------------------------------------------------

Твій фінальний "удар" по сміттю (виконай ці команди):
# full універсальний скрипт
/etc/init.d/miwifi-logd stop; /etc/init.d/miwifi-logd disable; /etc/init.d/milog stop; /etc/init.d/milog disable; /etc/init.d/stat_chain stop; /etc/init.d/stat_chain disable; /etc/init.d/xq_info_sync_mqtt stop; /etc/init.d/xq_info_sync_mqtt disable; /etc/init.d/auto_speedtest stop; /etc/init.d/auto_speedtest disable; /etc/init.d/miwifi-discovery stop; /etc/init.d/miwifi-discovery disable; /etc/init.d/messagingagent.sh stop; echo -e "127.0.0.1 data.mistat.xiaomi.com\n127.0.0.1 api.io.mi.com\n127.0.0.1 log.ad.xiaomi.com\n127.0.0.1 register.xiaoqiang.miwifi.com\n127.0.0.1 api.miwifi.com\n127.0.0.1 update.miwifi.com\n127.0.0.1 log.miwifi.com\n127.0.0.1 wifi.api.xiaomi.com\n127.0.0.1 stat.miwifi.com" >> /etc/hosts; /etc/init.d/network restart; echo 3 > /proc/sys/vm/drop_caches; free -m; echo "CPU Temp: $(cat /sys/class/thermal/thermal_zone0/temp | cut -c1-2)°C"

# Вирубаємо хмарних агентів та логування (основне навантаження)
/etc/init.d/miwifi-logd stop; /etc/init.d/miwifi-logd disable; /etc/init.d/milog stop; /etc/init.d/milog disable; /etc/init.d/stat_chain stop; /etc/init.d/stat_chain disable; /etc/init.d/xq_info_sync_mqtt stop; /etc/init.d/xq_info_sync_mqtt disable; /etc/init.d/auto_speedtest stop; /etc/init.d/auto_speedtest disable

# Дискавері, месенджер та блокування телеметрії
/etc/init.d/miwifi-discovery stop; /etc/init.d/miwifi-discovery disable; /etc/init.d/messagingagent.sh stop; echo -e "127.0.0.1 data.mistat.xiaomi.com\n127.0.0.1 api.io.mi.com\n127.0.0.1 log.ad.xiaomi.com\n127.0.0.1 register.xiaoqiang.miwifi.com\n127.0.0.1 api.miwifi.com\n127.0.0.1 update.miwifi.com\n127.0.0.1 log.miwifi.com\n127.0.0.1 wifi.api.xiaomi.com\n127.0.0.1 stat.miwifi.com" >> /etc/hosts

# Фінальне прибирання та моніторинг
/etc/init.d/network restart; echo 3 > /proc/sys/vm/drop_caches; free -m; echo "Temp: $(cat /sys/class/thermal/thermal_zone0/temp | cut -c1-2)°C"

/etc/init.d/miwifi-logd stop; /etc/init.d/miwifi-logd disable; /etc/init.d/milog stop; /etc/init.d/milog disable
/etc/init.d/stat_chain stop; /etc/init.d/stat_chain disable; /etc/init.d/xq_info_sync_mqtt stop; /etc/init.d/xq_info_sync_mqtt disable; /etc/init.d/miwifi-discovery stop; /etc/init.d/miwifi-discovery disable
echo 3 > /proc/sys/vm/drop_caches; free -m; cat /sys/class/thermal/thermal_zone0/temp
---

Створи його заново прямо в консолі (це гарантує правильне кодування):
printf "#!/bin/sh\n/etc/init.d/miwifi-logd stop; /etc/init.d/milog stop; /etc/init.d/stat_chain stop; /etc/init.d/xq_info_sync_mqtt stop; /etc/init.d/miwifi-discovery stop; echo 3 > /proc/sys/vm/drop_caches; free -m; cat /sys/class/thermal/thermal_zone0/temp" > /etc/clean.sh

Даємо йому права на запуск:
chmod +x /etc/clean.sh
chmod 755 /etc/clean.sh

Запускаємо все однією короткою командою:
/etc/clean.sh
sh /etc/clean.sh

Тепер тобі не треба нічого копіювати. Коли захочеш почистити роутер — просто пиши /etc/clean.sh.
---

# Зупиняємо логування (бережемо MTD25 і флеш)
/etc/init.d/miwifi-logd stop
/etc/init.d/miwifi-logd disable
/etc/init.d/milog stop
/etc/init.d/milog disable

# Зупиняємо тільки збір статистики
/etc/init.d/stat_chain stop
/etc/init.d/stat_chain disable

# Прибираємо непотрібну хмарну активність
/etc/init.d/xq_info_sync_mqtt stop
/etc/init.d/xq_info_sync_mqtt disable
/etc/init.d/messagingagent.sh stop

# Вимикаємо авто-спідтест
/etc/init.d/auto_speedtest stop
/etc/init.d/auto_speedtest disable

# Прибираємо хмарних агентів
/etc/init.d/messagingagent.sh stop
/etc/init.d/xq_info_sync_mqtt stop
/etc/init.d/xq_info_sync_mqtt disable

# Зупиняємо discovery (пошук інших девайсів Xiaomi в мережі)
/etc/init.d/miwifi-discovery stop
/etc/init.d/miwifi-discovery disable

# Перезавантажуємо мережеві служби
/etc/init.d/network restart

# Додаємо список адрес для блокування телеметрії
127.0.0.1 data.mistat.xiaomi.com
127.0.0.1 api.io.mi.com
127.0.0.1 log.ad.xiaomi.com
127.0.0.1 register.xiaoqiang.miwifi.com
127.0.0.1 api.miwifi.com
127.0.0.1 update.miwifi.com
127.0.0.1 log.miwifi.com
127.0.0.1 wifi.api.xiaomi.com
127.0.0.1 stat.miwifi.com

# очищення кешу пам'яті: 
echo 3 > /proc/sys/vm/drop_caches
# Перевірка вільної пам'яті:
free -m
# Температура процесора
cat /sys/class/thermal/thermal_zone0/temp
---

1. Головні шпигуни та збирачі логів:
miwifi-logd — головний демон логування. Саме він пише сміття в mtd25.
milog — ще один збирач логів.
xq_info_sync_mqtt — синхронізація інфо через протокол MQTT (активно стукає в хмару).
messagingagent.sh — агент повідомлень.
2. Сервіси, які можна "приспати" (якщо не користуєшся специфічними фішками):
auto_speedtest — автоматичний замір швидкості (навіщо він тобі в фоні?).
miio_client та miot — це якраз зв'язок з розумним домом Xiaomi. Якщо їх зупиниш — Mi Home може перестати бачити роутер. Якщо Mi Home потрібен — їх не чіпай!
---
безпечний скрипт "оптимізації" v1.81(виконуй по черзі в консолі):
# Зупиняємо логування (бережемо MTD25 і флеш)
/etc/init.d/miwifi-logd stop
/etc/init.d/miwifi-logd disable
/etc/init.d/milog stop
/etc/init.d/milog disable
# Прибираємо непотрібну хмарну активність
/etc/init.d/xq_info_sync_mqtt stop
/etc/init.d/xq_info_sync_mqtt disable
/etc/init.d/messagingagent.sh stop
# Вимикаємо авто-спідтест
/etc/init.d/auto_speedtest stop
/etc/init.d/auto_speedtest disable
Що це дасть:
Після зупинки miwifi-logd та milog навантаження на процесор у стані спокою має впасти ще нижче, а вільна пам'ять — підрости
Спробуй спочатку miwifi-logd. Це найжирніший сервіс у плані запису сміття. Як введеш — глянь free -m. Цікаво, скільки він "віддасть" пам'яті.
---

Крок 1: Блокування адрес через hosts
Просто скопіюй цей блок повністю і встав у консоль SSH:
# Створюємо резервну копію
cp /etc/hosts /etc/hosts.bak
# Додаємо список адрес для блокування телеметрії
cat <<EOT >> /etc/hosts
# [BLOCK TELEMETRY START]
127.0.0.1 data.mistat.xiaomi.com
127.0.0.1 api.io.mi.com
127.0.0.1 log.ad.xiaomi.com
127.0.0.1 register.xiaoqiang.miwifi.com
127.0.0.1 api.miwifi.com
127.0.0.1 update.miwifi.com
127.0.0.1 log.miwifi.com
127.0.0.1 wifi.api.xiaomi.com
127.0.0.1 stat.miwifi.com
# [BLOCK TELEMETRY END]
EOT
# Перезавантажуємо мережеві служби
/etc/init.d/network restart
---

Крок 2: Зупинка непотрібних процесів (автоматизація)
Ці команди зупинять «збирачів статистики», які люблять вантажити процесор. Виконай їх по черзі:
# Зупиняємо збір статистики та вимикаємо автозапуск
/etc/init.d/stat_chain stop
/etc/init.d/stat_chain disable
# Зупиняємо хмарний агент (якщо не користуєшся Mi Home через інет)
/etc/init.d/xq_cloud_v2 stop
/etc/init.d/xq_cloud_v2 disable
# Вимикаємо демон оновлень (про всяк випадок, хоча ти в меню вже вимкнув)
/etc/init.d/otad stop
/etc/init.d/otad disable
---

"лайт-версія" з робочим Mi Home:
# Блокуємо тільки статистику та рекламу (Mi Home працюватиме)
cat <<EOT >> /etc/hosts
127.0.0.1 data.mistat.xiaomi.com
127.0.0.1 log.ad.xiaomi.com
127.0.0.1 stat.miwifi.com
EOT
# Зупиняємо тільки збір статистики
/etc/init.d/stat_chain stop
/etc/init.d/stat_chain disable
---

Варіант А: Через вбудований редактор (найлегше)
У лівій або правій панелі WinSCP знайди файл /etc/hosts.
Натисни на нього правою кнопкою миші -> Правка (Edit).
У вікні, що відкрилося, просто встав ці три рядки в самий кінець:
Plaintext
127.0.0.1 data.mistat.xiaomi.com
127.0.0.1 log.ad.xiaomi.com
127.0.0.1 stat.miwifi.com
Натисни Зберегти (іконка дискети). WinSCP сам завантажить оновлений файл на роутер.

Варіант Б: Через консоль по одній команді
Якщо дуже хочеться через консоль (Ctrl+T), вводи їх по одній. WinSCP так не "подавиться":

echo "127.0.0.1 data.mistat.xiaomi.com" >> /etc/hosts
echo "127.0.0.1 log.ad.xiaomi.com" >> /etc/hosts
echo "127.0.0.1 stat.miwifi.com" >> /etc/hosts

Варіант В: Зупинка сервісів
Це теж вводи по одній команді в консоль WinSCP:
/etc/init.d/stat_chain stop — (натисни Enter, почекай відповідь)
/etc/init.d/stat_chain disable — (натисни Enter)
Як перевірити результат?
В тій же консолі WinSCP напиши:
cat /etc/hosts
Якщо в кінці бачиш наші адреси — все пройшло успішно.
---

Те, що ти бачиш помилки про права доступу (bad file mode), це «захист від дурня», який Xiaomi вшила в скрипти, щоб ми не могли їх легко вимкнути. 
Але для технаря з SSH це не перепона.
Що робимо зараз (до ребуту):
Оскільки ти в WinSCP, найзручніше зробити так:
Відкрий файл /etc/rc.local (подвійним кліком прямо в WinSCP).
Додай ці рядки ПЕРЕД останнім рядком exit 0 (якщо він там є):

# Блокування телеметрії при старті
echo "127.0.0.1 data.mistat.xiaomi.com" >> /etc/hosts
echo "127.0.0.1 log.ad.xiaomi.com" >> /etc/hosts
echo "127.0.0.1 stat.miwifi.com" >> /etc/hosts

# Жорстке вбивство логерів (якщо скрипти disable не спрацюють)
killall -9 miwifi-logd
killall -9 milog
Збережи файл.
---

повний "набір виживання" для твого BE3600 в одному повідомленні. 
основні інструменти для технаря, щоб тримати роутер під контролем.


3. "Заначка" на випадок оновлення або збою
Якщо ти колись помітиш, що телеметрія знову "заговорила" (наприклад, після оновлення прошивки), ось швидкий шлях все виправити:
Швидко додати блокування в hosts (одним рядком):
echo -e "127.0.0.1 data.mistat.xiaomi.com\n127.0.0.1 log.ad.xiaomi.com\n127.0.0.1 stat.miwifi.com" >> /etc/hosts

Примусова зупинка логера:
/etc/init.d/miwifi-logd stop && /etc/init.d/miwifi-logd disable

4. Робота з розділами (MTD)
Ти вже знаєш про свій full_info.txt, але ось як глянути список розділів прямо в консолі:
cat /proc/mtd
Це нагадає тобі, де лежить bdata (mtd21) та overlay (mtd23).
---
