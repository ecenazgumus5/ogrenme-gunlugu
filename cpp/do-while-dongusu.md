# C++'ta while ve do-while Döngüsü Farkı

## Nerede karşılaştım?
Programlamaya Giriş dersinde kullanıcıdan en az bir kez sayı alıp sıfır girilene kadar toplama yapan bir konsol uygulaması yazarken karşılaştım.

## Ne öğrendim?
`while` döngüsünde koşul en başta kontrol edilir; koşul başlangıçta yanlışsa döngü gövdesi hiç çalışmaz. `do-while` döngüsünde ise koşul en sonda kontrol edildiği için koşul yanlış olsa bile döngü gövdesi mutlaka en az bir kez çalışır.

## Örnek
```cpp
#include <iostream>
using namespace std;

int main() {
    int sayi = 10;

    // Kosul bastan yanlis oldugu icin ekrana bir sey yazmaz
    while (sayi < 5) {
        cout << "while calisti" << endl;
    }

    // Kosul yanlis olsa bile en az bir kez calisir
    do {
        cout << "do-while calisti" << endl;
    } while (sayi < 5);

    return 0;
}
