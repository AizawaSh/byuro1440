# Настройка Ubuntu в GNS3 через встроенный QEMU (Linux-хост)

**Окружение:**
- Хост-система: Linux (Ubuntu/Debian)
- GNS3-сервер: локальный (запущен на той же машине)
- Тип консоли: SPICE (клиент `remote-viewer`)
- Гостевая ОС: Ubuntu (vmdk)
- Версия GNS3: 2.2.51

## Предварительные требования

### Проверка флагов CPU

~~~bash
grep -E 'vmx|svm' /proc/cpuinfo
~~~

- Если в выводе есть `vmx` — это Intel VT-x.
- Если есть `svm` — это AMD-V.
- Если вывод пуст — процессор не поддерживает виртуализацию либо она отключена в BIOS/UEFI.

### Проверка готовности KVM

Установите утилиту `cpu-checker` и запустите проверку:

~~~bash
sudo apt install cpu-checker
sudo kvm-ok
~~~

Если виртуализация доступна, вывод будет содержать:

~~~text
INFO: /dev/kvm exists
KVM acceleration can be used
~~~

<p align="center">
  <img src="../images/gns3-1.png" alt="gns3-1" />
</p>

 Все современные процессоры Intel и AMD (за последние ~10 лет) поддерживают виртуализацию, но она часто отключена в BIOS по умолчанию . Если виртуализация отключена перезагрузите хост, войдите в BIOS/UEFI (обычно `F2`, `Del` или `Esc`) и найдите опцию:

- **Intel**: `Intel Virtualization Technology`, `VT-x` или `Virtualization`
- **AMD**: `AMD-V`, `SVM Mode` или `Secure Virtual Machine`

Установите значение **Enabled**, сохраните настройки и перезагрузитесь. После этого повторите проверку.

### Установка пакетов

Установите на хост-машине необходимые пакеты:

~~~bash
sudo add-apt-repository ppa:gns3/ppa
sudo apt update
sudo apt install gns3-gui gns3-server qemu-system-x86 qemu-utils virt-viewer
~~~

## 1. Добавление образа в GNS3

Запустите GNS3.

<p align="center">
  <img src="../images/gns3-2.png" alt="gns3-2" />
</p>

**File → New template**

<p align="center">
  <img src="../images/gns3-3.png" alt="gns3-3" />
</p>

В качестве сервера используется хост, поэтому устанавливаем тоже на него.

<p align="center">
  <img src="../images/gns3-4.png" alt="gns3-4" />
</p>

Ищем Ubuntu Desktop Guest, выделяем его и нажимаем **Install**.

<p align="center">
  <img src="../images/gns3-6.png" alt="gns3-6" />
</p>

Далее **Next**.

<p align="center">
  <img src="../images/gns3-7.png" alt="gns3-7" />
</p>

Выбираем **Qemu binary - /bin/qemu-system-x86_64**. Нажимаем **Next**.

<p align="center">
  <img src="../images/gns3-8.png" alt="gns3-8" />
</p>

Выбираем образ `.vmdk` и нажимаем **Download**.

<p align="center">
  <img src="../images/gns3-9.png" alt="gns3-9" />
</p>

Нас перенаправляет на сайт `https://www.osboxes.org/ubuntu/`.

<p align="center">
  <img src="../images/gns3-5.png" alt="gns3-5" />
</p>

Находим нужный образ VMware и нажимаем **Download**. 

<p align="center">
  <img src="../images/gns3-10.png" alt="gns3-10" />
</p>

После скачивания возвращаемся в GNS3 и нажимаем **Import**, находим образ и добавляем его.

<p align="center">
  <img src="../images/gns3-11.png" alt="gns3-11" />
</p>

После того, как образ добавлен вместо `Missing Files` будет `Ready to install`. Нажимаем **Next**.

<p align="center">
  <img src="../images/gns3-12.png" alt="gns3-12" />
</p>

Подтверждаем установку.

<p align="center">
  <img src="../images/gns3-13.png" alt="gns3-13" />
</p>

В появившемся окне видим логин и пароль пользователя. Нажимаем **Finish**.

<p align="center">
  <img src="../images/gns3-14.png" alt="gns3-14" />
</p>

`Ubuntu Desktop Guest` появляется в списке устройств.

<p align="center">
  <img src="../images/gns3-15.png" alt="gns3-15" />
</p>

## 2. Настройка параметров QEMU для SPICE

Для копирования необходим общий буфер обмена. Консоль по умолчанию `vnc` не поддерживает эту функцию, поэтому для удобства работы необходимо настроить консоль `spice`.

В списке устройств выберите созданную Ubuntu, нажмите правой кнопкой мыши → **Configure template**.

<p align="center">
  <img src="../images/gns3-16.png" alt="gns3-16" />
</p>

На вкладке **General settings** в поле **Console type** выберите `spice`.

<p align="center">
  <img src="../images/gns3-17.png" alt="gns3-17" />
</p>

<p align="center">
  <img src="../images/gns3-18.png" alt="gns3-18" />
</p>

Перейдите на вкладку **Advanced**

<p align="center">
  <img src="../images/gns3-19.png" alt="gns3-19" />
</p>

В поле **Additional settings** добавьте строку:

~~~text
-vga qxl -device virtio-serial-pci -chardev spicevmc,id=spicechannel0,name=vdagent -device virtserialport,chardev=spicechannel0,name=com.redhat.spice.0
~~~

Нажмите **OK**.

<p align="center">
  <img src="../images/gns3-20.png" alt="gns3-20" />
</p>
