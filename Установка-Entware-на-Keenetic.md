# Кратко об Entware

Entware - это репозиторий программного обеспечения для сетевых хранилищ, маршрутизаторов и других встроенных устройств.

Доступно более 2500 пакетов для разных платформ.

Пакеты Entware - это полные версии программ / команд, встречающихся в распространенных дистрибутивах Linux.

Офф.сайт：[Entware](https://entware.net/)

# Форматирование диска

Как правило, роутеры имеют незначительный объем памяти, и, если хранилище вдруг выйдет из строя, есть риск, что данные невозможно будет восстановить.

Поэтому пакеты Entware обычно устанавливают на внешних носителях, таких, как USB-накопители.

USB-накопитель следует отформатировать, и при этом файловая система NTFS не рекомендуется для накопителя с пакетами Entware.

[Как отформатировать флешку в ext4 на роутере](https://github.com/MikhZo/ONMP_RU/wiki/%D0%9A%D0%B0%D0%BA-%D0%BE%D1%82%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D1%82%D1%8C-%D1%84%D0%BB%D0%B5%D1%88%D0%BA%D1%83-%D0%BA%D0%B0%D0%BA-ext4-%D0%BD%D0%B0-%D1%80%D0%BE%D1%83%D1%82%D0%B5%D1%80%D0%B5)

# Подготовка роутера

Необходимо установить пакеты:
![storage](https://github.com/user-attachments/assets/38092bcf-8410-41f7-85a4-38355c1d953b)

# Установка Entware

## Способ 1

Начиная с KeeneticOS 4.2 появилась возможность установки в одну команду через CLI. Для этого необходимо зайти в [веб-интерфейс CLI](http://192.168.1.1/a):
![rci](https://github.com/user-attachments/assets/651e7e79-9ffd-4b8b-902d-975730deca04)

Подключаем размеченный диск. Проверяем имя раздела в системе:
![приложения](https://github.com/user-attachments/assets/84f8261e-bf04-425c-b05b-1aaf824aa318)

![storage](https://github.com/user-attachments/assets/1c81e8ee-12a3-4b88-86c2-7fba162466d7)

Вводим команду, используя имя раздела. Для внутреннего накопителя используем имя `storage:`

* Для архитектуры Mipsel

`opkg disk storage:/ https://bin.entware.net/mipselsf-k3.4/installer/mipsel-installer.tar.gz`

* Для архитектуры Arch

`opkg disk storage:/ https://bin.entware.net/aarch64-k3.10/installer/aarch64-installer.tar.gz`

* Для других архитектур самостоятельно подберите инсталлер.

В данном примере установка будет на внутренний накопитель роутера.

Дожидаемся окончания установки в Журнале
![done_install](https://github.com/user-attachments/assets/fc37f6c2-af8c-4ee0-bb76-3f1e074b04a5)

## Способ 2

Скачиваем инсталлер:

* Для архитектуры [MIPSEL](https://bin.entware.net/mipselsf-k3.4/installer/mipsel-installer.tar.gz)

* Для архитектуры [ARCH](https://bin.entware.net/aarch64-k3.10/installer/aarch64-installer.tar.gz)

* Для других архитектур самостоятельно подберите инсталлер.

В разделе "Приложения" раскрыть "Встроенное хранилище" или внешний накопитель, отформатированный в ext4, если установка планируется на него.
![1](https://github.com/user-attachments/assets/aaf9d835-fec7-41cc-a11a-89321fd7660e)

Создать папку `install`
![2](https://github.com/user-attachments/assets/394bd1a8-b5a4-4bec-b6e8-f8bc55a0f26f)

Внутрь папки поместить нужный архив с инсталлером
![3](https://github.com/user-attachments/assets/b92cc4d1-cef0-450c-a706-40a40ff60935)

В разделе "OPKG" / "Накопитель" выбрать "Встроенное хранилище" или внешний накопитель и сохранить.
Внимание! Если накопитель ранее уже был выбран, необходимо убрать, а затем снова выбрать.
![4](https://github.com/user-attachments/assets/592ef568-1570-4aba-80ac-e411b01ae0d6)

Entware развернута на накопителе!
![5](https://github.com/user-attachments/assets/b829e1bb-fb83-452e-9a27-b698780caa79)

