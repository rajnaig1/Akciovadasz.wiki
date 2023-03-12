Felhasznált keretrendszerek programnyelvek és verzióadatok:
Az alkalmazás backendje a php 7.4-es verziójával készült, a Laravel 8-as keretrendszerére támaszkodik.
Az operációs rendszer Linux Alpine 
A webszerver nginx
A háttértadatbázis mongodb 4.18-as verzió.
A tesztelés a Codeception 4.2-es verziójával készült, unit, adatbázis-integrációs, funkcionális és end-to-end akceptanciateszteket tartalmaz.
A frontend általános stílusa a Bootstrap 5.
A frontend táblázatait a Datatable 4-es verziója kezeli.
Az AJAX kéréseket a jquery-3.6.3 keretrendszerrel kezelem.
Konténerizációra a docker engine 23.01-es verziójával készült

Telepítési és alkalmazásutasítások:
A konténerizáció során alapvetően három image-et építettem egybe, a php-7.4-es a mongodb 4.18-as és az nginx-alpine stable image-eit, méghozzá úgy, hogy az nginx függ a php és a mongodb konténertől, ezek nélkül tehát az alkalmazás nem indítható. A konténer összeállítását a Docker compose segítségével végeztem el.
Az operációs rendszer és a php 7.4-es telepítése
Az operációs rendszernek a Linux Alpine-t választottam, mivel ez a legkisebb distro, ami elérhető, a php 7.4 a sajátgépemen adott választás, így a konténernek is ezt választottam. A telepítéshez egy dockerfile-t hoztam létre, ami 
A php-7.4-es image önmagában nem tartalamazza a mongodb drivert, így ezt a pecl-el először fel kell telepíteni az alpine-ra, az alábbi utasítások szerint:




