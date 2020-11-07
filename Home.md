1. Skład grupy: Łukasz Magierowicz oraz Sebastian Czubak
2. Temat projektu: Gra RPG
3. Rodzaj aplikacji: desktopowa
4. Języki programowania: Java
5. Gra typu retro oparka na silniku Unity, który będzie powiązany z bazą SQL
Chcemy skupic się w pierwszej kolejności na mechaniźmie walki oraz fabule (zakładając, że bohater porusza się po 1 Mapie, która jest podzielona na X poziomów zmieniając widok kamery w zalezności od poziomu (poziomu == kawałka obecnej lokalizacji bohatera)

Statystyki przeciwników/postaci beda przechowywane i wczytywane z tabel mdf dla której zamieścimy najważniejsze informacje, tj:

Bohater:
1. nazwa
2. ID_TYP
3. ID_statystyki (bazowa wartość zwiększana co n poziomów)
4. ID_Umiejętności (tabela przechowujaca 3 ID umiejetnosci danego bohatera)
5. ID_crit (zależnie od poziomu umiejętność statycznie zwiększana (ID_POZIOM powiązanie)

Kazda postać będzie rozwijana, spełniając założenie że na X poziom przypada Y doświadczenia do zdobycia, zwiększenie poziomu będzie powodowało zwiększenie bazowych statystyk bohatera

Tabelka dla ZAPISYWANIA aktualnego progressu:
1. ID_POZIOM
2. ID_umiejętności


Potwory:
1. nazwa
2. ID_TYP
3. ID_statystyki 
4. ID_Umiejętności 


Algorytm walki ma działać w oparciu o kultową grę pokemony, tj. podchodząc do przeciwnika uruchamiamy system walki turowy.

Jeżeli grfiki do gry muszą być koniecznie autorskie, to użyjemy w tym celu darmowego narzędzia PIXILART.
