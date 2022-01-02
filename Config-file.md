Podstawowa konfiguracja Emitera znajduje się w pliku `emiter.conf`. Szablon do pliku konfiguracyjnego znajduje się w pliku `emiter.conf.example`. Skonfigurowanie Emitera przed instalacją i pierwszym uruchomieniem sprowadza się do:

* Stworzenia (na bazie szablonu) pliku konfiguracyjnego na bazie `emiter.conf.example`
* Zedytowania pliku wg preferencji.
* (dla pracy w kontenerze) zbuildowania obrazu (`docker build .`)
* (dla pracy w podstawowym OSie) skopiowania pliku do `/etc` (`/etc/emiter.conf`) i uruchomieniu Emitera.

## Format

Plik `emiter.conf` jest w formacie JSON. 

```
{
    "telnet_port":"2137",

    "home_path": "/home/liquidsoap/emiter/",
    "path_schedules": "/home/liquidsoap/emiter_data/",
    "path_playlists": "/home/liquidsoap/emiter_data/",
    "path_auditions": "/srv/emiter/audycje/",
    "path_temp_records": "/srv/record/",
    "path_liquidsoap_bin": "/home/liquidsoap/.opam/4.08.0/bin/liquidsoap",
    "url_program_api":"https://cloud.radioaktywne.pl/api",

    "input_studio_prefix":"",
    "input_studio_user":"source",
    "input_studio_password": "####",

    "output_prefix":"ra",
    "output_host": "localhost",
    "output_port": "8000",
    "output_password": "####",
    
    "output_name": "Radio Aktywne",
    "output_desc": "Radio Aktywne",
    "output_url": "http://radioaktywne.pl",

    "default_user": "liquidsoap",
    "file_uid": 115,
    "file_gid": 33,

    "auto_playlist_config":{
        "music_containers": {
            "MUSD": "/srv/emiter/playlist/day/",
            "MUSN": "/srv/emiter/playlist/night/",
            "JIN": "/srv/emiter/playlist/jingles/"
        },

        "playlists": {
            "muzyka_dzien": {

                "description":"Muzyka w dzień (6-22)",
                "mixing": {
                    "JIN":{
                        "min":1,
                        "max":1,
                        "track_repeat":3
                    },
                    "MUSD":{
                        "min":1,
                        "max":3,
                        "track_repeat":200,
                        "album_repeat":100,
                        "artist_repeat":50 
                    }
                }
            },
            "muzyka_noc": {

                "description":"Muzyka w nocy (22-6)",
                "mixing":{
                    "JIN":{
                        "min":1,
                        "max":1,
                        "track_repeat":3
                    },
                    "MUSN":{
                        "min":2,
                        "max":5,
                        "track_repeat":200,
                        "album_repeat":100,
                        "artist_repeat":50 
                    }
                }
            }
        }
    }
}
```
## Opis ustawień

> **DISCLAIMER**: Niektóre ustawienia w pliku zostały pominięte. Są to ustawienia nieznaczące dla aktualnej wersji Emitera i pozostawione dla wsparcia starszych wersji


### Podstawowe ustawienia (root)
Podstawowe ustawienia - ścieżki do kluczowych plików/katalogów i URLe.

Niektóre ustawienia należy zostawić nienaruszone, gdy Emiter pracuje w kontenerze (patrz kolumna *Wrażliwe dla konenera*).

**Przy ścieżkach do katalogów należy pamiętać o zakończeniu kaźdej ścieżki slashem (`/path/to/some/dir/`)**.

**Klucz**|**Opis**|**Typ**|**Wrażliwe dla kontenera**|
--|--|--|--|
*home_path* | Ścieżka do podstawowej instalacji Emitera. W tym pliku znajduje się m.in. *emiter.py* | Str | Tak |
*path_playlists* | Ścieżka, w której Emiter przechowuje tymczasowe dane (bufory playlist) | Str | |
*path_schedules* | Ścieżka, w której Emiter przechowuje tymczasowe dane (cache ramówki z API) | Str | |
*path_auditions* | Ścieżka, w której Emiter przechowuje katalogi audycji (archiwum, powtórki, puszki). **Tu znajduje się najwięcej danych! Zapewnij odpowiednio duży rozmiar dysku** | Str | |
*path_temp_records* | Ścieżka, w której Emiter przechowuje cache nagrań audio | Str | Tak |
*path_spy* | Ścieżka, w której Emiter przechowuje nagrania ze szpiega. | Str | |
*path_liquidsoap_bin* | Ścieżka do pliku wykonywalnego liquidsoapa. Standardowo dla instalacji z OPAM to `/home/<user>/.opam/4.08.0/bin/liquidsoap`. | Str | Tak |
*url_program_api* | URL do pobierania zapytań API ramówki. | Str | |

### Konfiuracja wejścia ze studia

Emiter używa jednego wejścia ze studia do wszystkich audycji na żywo. Ustawienia w configu serwera należy ustawić również po stronie klienta.

**Klucz**|**Opis**|**Typ**|
--|--|--|
*input_studio_user* | User (zwykle *source*) | Str |
*input_studio_password* | Hasło | Str |

### Konfiguracja wyjścia Icecast2
Domyślnym wyjściem Emitera jest serwer Icecast2. System domyślnie generuje 2 streamy - mp3 i ogg.

**Klucz**|**Opis**|**Typ**|
--|--|--|
*output_prefix* | Prefix mountpountu. Mountpointy będą się nazywać `/<prefix>mp3` i `/<prefix>ogg` | Str |
*output_host* | IP/URL serwera Icecast2. W przypadku, gdy serwer Icecast pracuje na tej samej maszynie należy wpisać `localhost` lub `127.0.0.1` (dla pracy na natywnym OSie) i `172.17.0.1` dla pracy w kontenerze (jeśli standardowe ustawienia networku w Dockerze). | Str |
*output_port* | Port serwera Icecast2. Domyślnie `8000`. | Str (**nie int**) |
*output_password* | Hasło źródeł Icecast2. | Str |
*output_name* | Nazwa źródła (*Stream name*) Icecast2. | Str |
*output_password* | Opis źródła (*Stream Description*) Icecast2. | Str |
*output_url* | *Stream URL* Icecast2. | Str |

### Konfiguracja użytkowników i uprawnień
**Klucz**|**Opis**|**Typ**|
--|--|--|
*default_user* | Domyślny użytkownik (zwykle `liquidsoap`)| Str |
*file_uid* | UID plików i katalogów tworzonych przez emitera (zwykle UID usera `liquidsoap` | int |
*file_gid* | GID plików i katalogów tworzonych przez emitera (zwykle GID usera `www-data` (33), co pozwala na integrację z Nextcloudem | int |


### Konfiguracja playlist
Konfigurację playlist zbiera słownik `auto_playlist_config`.

#### Kontenery z muzyką
W `music_containers` definiujemy ścieżki do katalogów ze zbiorami plików audio.
```
"music_containers": {
   "MUSD": "/srv/emiter/playlist/day/",
   "MUSN": "/srv/emiter/playlist/night/",
   "JIN": "/srv/emiter/playlist/jingles/"
}
```

#### Konfiguracja automatycznego buildera playlist

Playlisty budowane są automatycznie z użyciem baz muzycznych zdefiniowanych w `music_containers`. Domyślnie są dwie playlisty: `muzyka_dzien` i `muzyka_noc`. Aktualnie nie ma możliwości dodania nowych playlist bez modyfikacji kodu w `radio.liq`. W kluczu `mixing` definiujemy, które kontenery używane są do buildowania playlist (patrz przykład):

```
            "muzyka_dzien": {

                "description":"Muzyka w dzień (6-22)",
                "mixing": {
                    "JIN":{
                        "min":1,
                        "max":1,
                        "track_repeat":3
                    },
                    "MUSD":{
                        "min":1,
                        "max":3,
                        "track_repeat":200,
                        "album_repeat":100,
                        "artist_repeat":50 
                    }
                }
            }
```


**Klucz**|**Opis**|**Typ**|**Wymagane**
--|--|--|--|
*min* | Minimalna liczba utworów z kontenera 'pod rząd' | int | **Tak** |
*max* | Maksymalna liczba utworów z kontenera 'pod rząd' | int | **Tak** |
*track_repeat* | Powtarzalnośc utworu (co ile odtworzeń może zostać powtórzony track) | int | |
*album_repeat* | Powtarzalnośc albumu (co ile odtworzeń może zostać powtórzony track z tego samego albumu) | int | |
*artist_repeat* | Powtarzalnośc artysty (co ile odtworzeń może zostać powtórzony track tego samego artysty) | int | |

> Aby działało wykrywanie powtórzeń, utwory muszą być otagowane.