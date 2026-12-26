Samba Share Ansible Playbook
Интерактивный Ansible-playbook для идемпотентной настройки SMB/Samba-шары на Ubuntu/Debian.

Требования
Ansible 2.14+

Коллекции: community.general, ansible.posix

Целевой хост: Ubuntu/Debian с SSH-доступом и sudo

На целевом хосте не должно быть конфликтующих ручных правок в /etc/samba/smb.conf (playbook добавляет include в конец файла)

Установка коллекций:

bash
ansible-galaxy collection install community.general ansible.posix
Состав
Файл	Назначение
samba_share.yml	Основной playbook: интерактивный ввод, валидация, установка Samba, пользователи, папка, конфиг, UFW, сервисы, проверка
templates/smb_share.conf.j2	Шаблон drop-in конфига /etc/samba/smb.conf.d/share_<имя>.conf
inventory.ini	Пример инвентаря (создаётся вручную)
Быстрый старт
1. Инвентарь
Создайте inventory.ini:

ini
[samba_servers]
samba-host ansible_host=192.168.9.140 ansible_user=van ansible_become=yes
2. Запуск
bash
ansible-playbook -i inventory.ini samba_share.yml -K
Флаг -K запросит пароль become (sudo). Playbook интерактивно задаст вопросы:

share_mode — 1 (существующая папка) или 2 (создать новую)

share_path — путь к папке

share_owner — владелец новой папки (только для режима 2; пусто = smb_user)

share_permissions — права папки, например 0775 или 775

home_permissions — права домашней директории пользователя, например 0755 или 0700

smb_user — имя Samba-пользователя (Linux-пользователь)

smb_password — пароль Samba (скрытый ввод)

share_name — имя шары в сети (пусто = basename от share_path)

allowed_network — разрешённая подсеть (hosts allow), по умолчанию 10.0.0.0/24

3. Проверка
Playbook сам проверяет:

testparm -s — синтаксис конфигурации Samba

systemctl is-active smbd — активность службы

Выводит итоговую информацию: имя шары, путь, IP, команды подключения

Что делает playbook
Валидация ввода — assert для режима, путей, формата прав (^0?[0-7]{3}$), нормализация прав к 4 цифрам.

Проверка папки — в режиме 1 проверяет stat, что путь существует и является директорией.

Установка пакетов — samba, samba-common-bin, smbclient.

Linux-пользователи — создаёт smb_user (если нет) с shell=/usr/sbin/nologin; в режиме 2 создаёт владельца папки и добавляет smb_user в его группу.

Права — применяет share_permissions к папке и home_permissions к домашней директории smb_user.

Конфигурация Samba — создаёт /etc/samba/smb.conf.d/, добавляет include = /etc/samba/smb.conf.d/*.conf в smb.conf (с timestamped-бэкапом при изменении), генерирует drop-in конфиг шары из шаблона.

Samba-пользователь — community.general.smbpasswd с no_log: true.

UFW — если установлен, открывает 445/tcp и 139/tcp с ограничением по allowed_network.

Службы — включает и запускает smbd и nmbd, перезапускает при изменении конфига через handlers.

Валидация — testparm -s, systemctl is-active smbd, итоговый debug
