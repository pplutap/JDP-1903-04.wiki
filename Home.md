Welcome to the JDP-1903-04 wiki!

1. W projekcie używamy **LAMBOKA**

2. Przy tworzneiu encji dodajemy adnotacje zależności nad polami, np
     * @OneToOne(cascade = CascadeType = ALL, fetch = FetchType = EAGER)
     * @JoinColumn(name = "user_id")
     * private User user;  

3. Porady dotyczące nazewnictwa:
    * Nazwa encji z w *liczbie pojedynczej* ( w artykule wyjaśnienie, w skrócie niektore nazwy mają 
       ciezką liczbe mnogą, albo w tabeli może byc tylko jedna pozycja )
    * Wszystko piszemy *małą literą*. 
    * Klucz główny nazywamy poprostu *id*
    * Klucze obce nazywamy *nazwa_id

4. W domain dodajmy nowe katalogi według wzoru: **orders, products, groups, users, carts **




