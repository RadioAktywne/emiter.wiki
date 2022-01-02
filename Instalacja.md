# Instalacja Emitera

Emitera można zainstalować na dwa sposoby
* W kontenerze Dockera - **Rekomendowane**
* Na systemie Linux (preferowany Debian/Ubuntu)

## Instalacja w kontenerze

1. Jeśli na systemie nie ma Dockera, zainstaluj go (https://docs.docker.com/get-docker/).
2. Sklonuj repozytorium
```
git pull https://github.com/RadioAktywne/emiter.git
cd emiter
```
3. Skopiuj plik konfiguracyjny z szablonu i przygotuj go:
```
cp emiter.conf.example emiter.conf
nano emiter.conf 
```
(`nano` to tylko sugestia. Możesz użyć też innego edytora - `gedit`, `vim` itd.)

Dokładna intrukcja konfiguracji dostępna jest na stronie [Plik konfiguracyjny](Plik-konfiguracyjny)

4. Gdy plik jest gotowy, można stworzyć obraz
```
(sudo) docker build -t raktywne/emiter .
```
Ta operacja może potrwać od kilku minut do godziny.

5. Uruchom kontener
```
(sudo) docker run -dt --name emiter \ 
    --restart unless-stopped \
    -p 0.0.0.0:8009:8009 \
    -p 0.0.0.0:10000:10000 \
    -v /srv/myradio:/srv/emiter \
    -v /var/log/emiter:/var/log/emiter \
    raktywne/emiter
``` 

## Instalacja na systemie

TBD