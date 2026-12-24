# ESP32-CAM ve Pan-Tilt Servo ile El Takibi

Kameranın eli algılayıp görüntünün ortasında tutacak şekilde kendi kendine döndüğü bir görüntü işleme ve gömülü sistem projesi.

![Devre](el_takibi.jpg)

## Demo Videosu

https://github.com/user-attachments/assets/f06aa1af-de38-433c-b812-65866a5951c3

## Projenin amacı
Sabit bir kamera sadece önünü görür. Bu projede kamera hareketli bir düzeneğe takıldı ve elin konumuna göre yön değiştiriyor. Böylece görüntü işleme, kablosuz haberleşme ve motor kontrolü tek sistemde birleşiyor.

## Malzemeler
| Parça | Görevi |
|---|---|
| ESP32-CAM | Görüntüyü alır ve Wi-Fi ile gönderir |
| Pan-tilt servo mekanizması | Kamerayı sağa-sola ve yukarı-aşağı çevirir |
| 2 adet 18650 pil | Güç kaynağı |
| Voltaj düşürücü modül | Pil gerilimini devreye uygun seviyeye indirir |
| Breadboard, kondansatör, jumper kablolar | Bağlantılar ve besleme desteği |

## Yazılım
- Python
- OpenCV
- C++

## Çalışma mantığı
1. ESP32-CAM görüntüyü hotspot üzerinden bilgisayara aktarır.
2. Bilgisayardaki program her karede eli arar.
3. Elin görüntü merkezine yatay ve dikey uzaklığı hesaplanır.
4. Bu sapmaya göre servolar kamerayı ele doğru çevirir.
5. El merkeze gelene kadar işlem tekrarlanır.

## Geliştirme fikirleri
- Hareketi yumuşatmak için PID kontrol
- Görüntü işlemeyi daha hızlı hale getirmek

## Geliştirici
Emirhan Yeğenoğlu · [Web sitem](https://emirhanye.netlify.app/) · [GitHub](https://github.com/emos770)

![Devre](el_takibi.jpg)

## Malzemeler
- ESP32-CAM
- Pan-tilt servo mekanizması
- 2 adet 18650 pil
- Voltaj düşürücü modül
- Breadboard, kondansatör ve jumper kablolar


## Demo Videosu

https://github.com/user-attachments/assets/f06aa1af-de38-433c-b812-65866a5951c3
