# EzoraDOM The Functions 
## Print Fonksiyonları 

Print fonksiyonları EzoraDOM'da çıktı alabilmenin en kolay yoludur. 

### 1. ez.print()
ez.print() fonksiyonu dokümana **inline** olarak mesaj basar.
```JavaScript 
ez.print("Hello world!");
ez.print("Hello world!");
ez.print("Hello world!");
```
Çıktı:  
Hello world!Hello world!Hello world!


### 2. ez.printBl()
ez.printBl() fonksiyonu ise dokümana **block** olarak mesaj basar.
```JavaScript 
ez.printBl("Hello world!");
ez.printBl("Hello world!");
ez.printBl("Hello world!");
```
Çıktı:  
Hello world!  
Hello world!  
Hello world!  

Bilgilendirme: Print fonksiyonları prototip amaçlıdır. Genellikle kullanılmaz.

Ek bilgi: v1 sürümünde print fonksiyonları document.write() kullandıkları için sayfayı sıfırlıyordu. Artık sıfırlamıyor.
  
  
Copyright ©2025 EzoraDOM The Functions 