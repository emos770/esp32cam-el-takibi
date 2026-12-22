# ESP32-CAM ve Pan-Tilt Servo ile El Takibi

Kamera, eli algılayıp onu görüntünün ortasında tutacak şekilde hareket eder.

![Devre](el_takibi.jpg)

## Malzemeler
- ESP32-CAM
- Pan-tilt servo mekanizması
- 2 adet 18650 pil
- Voltaj düşürücü modül
- Breadboard, kondansatör ve jumper kablolar

## Kullanılan yazılımlar
- Python
- OpenCV

## Çalışma mantığı
1. ESP32-CAM görüntüyü hotspot üzerinden bilgisayara aktarır.
2. Bilgisayardaki program eli algılar.
3. Elin görüntü merkezine uzaklığı hesaplanır.
4. Servolar kamerayı ele doğru çevirir.

## Demo Videosu

https://github.com/user-attachments/assets/f06aa1af-de38-433c-b812-65866a5951c3
