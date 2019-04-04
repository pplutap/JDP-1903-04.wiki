Welcome to the JDP-1903-04 wiki!

1. W projekcie używamy **LAMBOKA**
2. Przy tworzneiu encji **dodajemy adnotacje zależności nad polami**, np
     * @OneToOne(cascade = CascadeType = ALL, fetch = FetchType = EAGER)
     * @JoinColumn(name = "user_id")
     * private User user;
3. Porady dotyczące nazewnictwa:
    1. Nazwa encji z w *liczbie pojedynczej* ( też mnie to dziwiło, w artykule wyjaśnienie, w skrócie niektore nazwy mają 
       ciezką liczbe mnogą, albo w tabeli może byc tylko jedna pozycja )
    2. wszystko piszemy *małą literą*. 
    3. Klucz główny nazywamy poprostu *id*
    4. Klucze obce nazywamy *nazwa_id



