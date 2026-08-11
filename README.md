# e.v. (wydania)

Tu leza gotowe pliki programu **e.v.**, polskiego asystenta glosowego na Windows 11.
Kod zrodlowy jest w osobnym, prywatnym repozytorium: tutaj sa wylacznie wydania.

## Pierwsza instalacja

1. Pobierz `ev.exe` z zakladki **Releases** (po prawej).
2. Zainstaluj **Ollame** ze strony ollama.com, a potem w wierszu polecen:

       ollama pull qwen3:8b
       ollama pull qwen3:4b
       ollama pull moondream:1.8b

3. Uruchom `ev.exe`.

Wszystko inne (polski glos, silnik mowy, biblioteki) jest juz w srodku pliku.
Python nie jest potrzebny.

## Aktualizacje

W panelu, w prawym gornym rogu, kliknij **sprawdz aktualizacje**.
Program sam pobierze nowa wersje, podmieni sie i uruchomi ponownie.
Twoje ustawienia i lista znajomych zostaja nietkniete.
