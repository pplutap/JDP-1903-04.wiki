Welcome to the JDP-1903-04 wiki!

1. W projekcie używamy **LAMBOKA**

_2. Przy tworzneiu encji dodajemy adnotacje zależności nad polami, np_
     _* @OneToOne(cascade = CascadeType = ALL, fetch = FetchType = EAGER)_
     _* @JoinColumn(name = "user_id")_
     _* private User user;_  - **jeszcze nie dogadane**

3. Porady dotyczące nazewnictwa:
    * Nazwa encji z w *liczbie pojedynczej* ( w artykule wyjaśnienie, w skrócie niektore nazwy mają 
       ciezką liczbe mnogą, albo w tabeli może byc tylko jedna pozycja )
    * Wszystko piszemy *małą literą*. 
    * Klucz główny nazywamy poprostu *id*
    * Klucze obce nazywamy *nazwa_id



