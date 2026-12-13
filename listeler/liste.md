# C++'ta if-else Yapısı
## Nerede karşılaştım?
Programlama dilleri dersinde programın bir koşula göre farklı işlemler yapmasını öğrenirken if-else yapısıyla karşılaştım.
## Ne öğrendim?
if-else yapısı, bir koşul doğru olduğunda bir kod bloğunu, yanlış olduğunda ise başka bir kod bloğunu çalıştırır.
## Örnek
```cpp
#include <iostream>

int main() {
    int sayi = 7;

    if (sayi % 2 == 0) {
        std::cout << "Çift";
    } else {
        std::cout << "Tek";
    }

    return 0;
}
```
## Kaynak
[Learn C++: If statements and blocks](https://www.learncpp.com/cpp-tutorial/if-statements-and-blocks/)
