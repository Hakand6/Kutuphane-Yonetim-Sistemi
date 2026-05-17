# Kütüphane Yönetim Sini - Python OOP Ödevi

Bu proje, **Nesne Yönelimli Programlama (OOP)** dersi kapsamında, Python dili kullanılarak geliştirilmiş konsol tabanlı bir **Kütüphane Yönetim Sistemi** uygulamasıdır. 

Projede, kitaptaki hastane senaryosuna ait örnek kodlar kopyalanmadan, tamamen kütüphane, kitap ve dergi nesnelerine özel yeni bir mimari tasarlanmıştır.

## 🛠️ Uygulanan OOP Prensipleri & Kuralları

Ödev isterlerinde zorunlu tutulan tüm nesne yönelimli programlama kuralları koda yansıtılmıştır:

1. **Soyut Sınıflar (Abstract Classes):** `Kaynak` ve `Islem` sınıfları `ABC` modülü kullanılarak soyut olarak tanımlanmıştır. `Islem` sınıfındaki CRUD metotları (`ekle`, `sil`, `guncelle`, `listele`) `@abstractmethod` ile soyutlaştırılmıştır.
2. **Kapsülleme (Encapsulation):** Sınıf nitelikleri (`_baslik`, `_kayitNo` vb.) gizli tutulmuş; bu niteliklere güvenli erişim ve veri ataması sağlamak amacıyla her biri için `@property` (getter) ve `@setter` metotları yazılmıştır.
3. **Kalıtım (Inheritance):** `Kitap` ve `Dergi` sınıfları, ortak özellikleri barındıran `Kaynak` sınıfından türetilmiştir. Alt sınıfların yapıcı metotlarında `super().__init__()` kullanılarak üst sınıfın constructor'ı tetiklenmiştir.
4. **Menü Döngüsü:** Kullanıcı kapatmak isteyene kadar (`9. Çıkış`) sistemi sürekli aktif tutan bir `while True` kontrol döngüsü kurulmuştur.

## 🏆 Ek Özellikleri


* **Benzersiz Kayıt Numarası Kontrolü:** Sistemde mevcut olan bir `kayitNo` ile ikinci bir kitap veya dergi eklenmesi engellenmiştir.
* **Dinamik Sayaç Mekanizması:** Her başarılı ekleme ve silme işleminden sonra güncel toplam kitap ve dergi sayıları ekrana yazdırılmaktadır (`kitap_sayisi` ve `dergi_sayisi` metotları).
* **Boş Liste Kontrolü:** Veri tabanında (listelerde) hiç kayıt yokken listeleme yapılmak istendiğinde doğrudan `"Kayıt bulunamadı."` uyarısı verilmektedir.
* **Okunaklı Çıktı Düzeni:** Sınıfların içinde `__str__` metodu ezilerek (override edilerek), nesneler listelendiğinde ekrana karmaşık bellek adresleri yerine anlaşılır metinler basılması sağlanmıştır.

## 💻 Nasıl Çalıştırılır?

Proje dosyasını bilgisayarınızda çalıştırmak için terminal üzerinden şu komutu yazabilirsiniz:

```bash
python untitled0.py
