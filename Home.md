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
A konténerizáció során alapvetően három konténert építettem egy hálózatba, egy Alpine-php-7.4-es a mongodb 4.18-as és az nginx stable image-eit, méghozzá úgy, hogy az nginx függ a php és a mongodb konténertől, ezek nélkül tehát az alkalmazás nem indítható. A hálózat összeállítását a Docker compose segítségével végeztem el.
Az operációs rendszer és a php 7.4-es telepítése
Ehhez alapvetőan saját image-et építettem, ami összerak egy oprendszert és egy php-7.4-est, éslefuttat néhány utasítást
Az operációs rendszernek a Linux Alpine-t választottam, mivel ez a legkisebb distro, ami elérhető, a php 7.4 a sajátgépemen adott választás, így a konténernek is ezt választottam. Az Alpine-t és a php 7.4-esból egy imageleírója a Dockerfile, ez előszöris összekombinál egy alpnie stable distrot a php 7.4 alapverziójával.
A php-7.4-es image önmagában nem tartalamazza a mongodb drivert, így ezt a pecl-el először le kell szedni, tehát a Dockerfile-on belül le kell futtatnunk a driver letöltését, a phpize-zal össze kell raknunk a drivert, majd a feleslegessé vált adatokat törölnünk kell, az alábbi utasítások szerint:
apk --update add --virtual build-dependencies build-base openssl-dev autoconf \
  && pecl install mongodb \
  && docker-php-ext-enable mongodb \
  && apk del build-dependencies build-base openssl-dev autoconf \
  && rm -rf /var/cache/apk/*
Ezután a php konténerünk már alkalmas lesz arra, hogy a mongodb-vel kommunikáljon. A létrehozott php konténert a 9000-es porton indítottam el.
A mongodb 4.4.18-as verziója a legfrissebb, ami még alkalmas a php-7.4-es driverével való kommunikációra, így ezt az image-et húztam le a docker compose segítségével.
A MONGO_INITDB_ROOT_USERNAME és a MONGO_INITDB_ROOT_PASSWORD környezeti változókban beállítottam a root felhasználónevet és a jelszavat, amivel a mongodb-hez hozzá lehet férni, majd a mongod utasítással ezeket betároltam az admin adatbázisba, innentől a teljes mongodb klaszter csak ezen adatok birtokában elérhető. A docker networkön belül a szokásos 27017-es portot, a külső elérési pontnak a 27018-as portot állítottam, be, így az applikáció a 17-es, a Compass a 18-as porton keresztül éri majd el az adatbázist.
Végül a webszervert készítettem el, erre az apache-nál kisebb nginx legfrissebb verziójának image-ét választottam. Az nginx beállításaira,mint a logfile-ok helye az Alpine distron, a kezdőoldal általános neve, és a root location, mivel laravel esetén ez mindenképpen a public könyvtár, ezért erre állítva a root-ot az nginx mindenfajta egyéb konfigurációk nélkül egyből a kezdőlapot fogja megjeleníteni. Az alkalmazás és a webszerver közötti kommunikációra a fastcgi-t állítottam be.
Az elkészült webszervert developmentben a 8080-as portra engedtem ki, productionben a 80-as portra állítva a továbbiakban nem lesz szükség arra, hogy a webcím mellé portot is megadjon a felhasználó, egyből be fog tölteni, de developmentben a 80-as portra állítani nem tartottam célszerűnek, mivel akkor más webszerver indítása esetén egyből konfliktusba kerülne.

A Laravel telepítése:
A php 7.4-es-hez a legfrissebb Laravel verzió a Laravel 8-as, így a munkámhoz ezt választottam, és a composer segítségével feltelepítettem.
Mivel az Eloquent nem tartalmaz MongoDB specifikus drivert, ezért a jenssegers/mongodb 3.8-as verzióját szedtem le a composer segítségével. a jenssegers/mongodb nagyon hasonlatos az Eloquenthez, azzal az egy határozott különbséggel, hogy nincs benne tranzakciókezelés.

A Codeception teszt framework telepítése:
Mivel a Codeception frameworkben nagyon egyszerűen lehet end-to-end teszteket is írni, amellett, hogy a unit és integrációs tesztekhez a phpunitot használja, és a phpunit szintaxisát is megérti, ezért emellett a teszt framework mellett döntöttem. A Codeception a teszteket suite-ekbe szervezi, minde suite-nek saját konfigurációs beállításai vannak, a megfelelő yaml file-okban pl.: unit.yml, functional.yml
A composer segítségével a Codeception 4.2-es verzióját telepítettem fel, ez a legfrissebb, ami még fut a php-7.4-essel. Az alap telepítés már alkalmas arra, hogy unit teszteket futtasson, mivel megvan benne a mockery és a phpunit, de ahhoz, hogy a tényleges adatbázissal és a browserrel kommunikálni tudjon további modulok telepítésére van szükség. Mindemellett, bár a unittester alkalmassá tehető arra, hogy adatbázist írjon,  úgy döntöttem, hogy egy teljesen külön suite-et csinálok ezeknek a teszteknek DatabaseIntegration suite névvel, így a unittesztek továbbra is egységbezárva maradnak, és a repository műveletek is ellenőrizhetőek. A DatabaseIntegration suite mindent a unittesztekből örököl, csak a Laravel és a Mongodb modulok segítségével hozzá tud férni az adatbázishoz is.
A laravel modul:
Minthogy nem szeretném, hogy az éles adatbázisomat a tesztek széttúrják, és mivel sajnos nincs tranzakciókezelésem, ezért felétlenül szükségem volt egy tesztadatbázisra, és arra a képességre, hogy a Laravel teszt módban ne az éles, hanem a tesztadatbázist érje el. Ehhez létrehoztam egy env.testing file-t,ami a tesztadatbázishoz való hozzáférési adatokat tartalmazza, viszont ahhoz, hogy a Codeception ezt az env file-t használja szükség van egy speciális laravel modulra. A modul composeren keresztül elérhető, telepítése után az adott suite-nek megfelelő environment tölthető be.  Az egyetlen probléma a codeceptionnel, hogy az adatbázisműveleteket tranzakciókkal akarja végrehajtani, ami alapesetben bölcs döntés lenne, mivel így ellenőrizhető az adatbázisművelet anélkül, hogy a tesztadat ténylegesen perzisztálásra kerülne,viszont mivel a MongoDB használata volt az alapkövetelmény,amin belül nincs tranzakciókezelés, ezért sajnos az eredeti 
vendor/codeception/codeception/src/Codeception/Module/Laravel.php fileban a cleanupot false-ra kell állítani a config tömbben.
$this->config = array_merge(
            [
                'cleanup' => true,
                'run_database_migrations' => false,
                'database_migrations_path' => null,
                'run_database_seeder' => false,
                'database_seeder_class' => '',
                'environment_file' => '.env',
                'bootstrap' => 'bootstrap' . DIRECTORY_SEPARATOR . 'app.php',
                'root' => '',
                'packages' => 'workbench',
                'vendor_dir' => 'vendor',
                'disable_exception_handling' => true,
                'disable_middleware' => false,
                'disable_events' => false,
                'disable_model_events' => false,
            ],
            (array)$config
Bár nagyon szerencsétlen megoldás a telepített forrásfájlokat változtatni, de sajnos sehogy máshogy nem lehet kiküszöbölni a problémát, hogy mindenáron tranzkciók segítségével akar a teszt adatbázisműveletet végrehajtani.
A MongoDB modul:
Az olyan tesztekben, amik hozzáférhetnek az adatbázisokhoz célszerű a használata, mivel egy az éles adatbázisból generált dump segítségével el tudja készíteni az éles adatbázis pontos másolatát a tesztadatbázisban, és ezt újra is tudja írni minden egyes teszt előtt. Ehhez csak egy a klaszter uri-jára a klaszter felhasználónevére és passwordjére van szükség. Helytakarékosság szempontjából úgy találtam célszerűnek, hogy a tesztadatbázist a sajátgépemen található mongo klaszterre állítom a mongo konténer helyett, mivel productionbe még véletlenül sem szeretném kideployolni. 
A Webdriver modul:
A Codeception alapból egy phpbrowser modullal érkezik, ami nagyon kis erőforrásigényű headless virtuális böngészőnek feleltethető meg, melyben html és php megjelenítések, akciók kattintások és egyebek tesztelhetőek, de CSS és javascript nem. A funkcionális tesztek csak a phpbrowsert tudják használni, viszont egy tényleges end-to-end teszthez szükség van egy valódi böngészőre is. Ehhez alapvetően két külön egységre van szükség, a selenium webdriverre, amin keresztül a tesztkörnyezet utasításokat tud adni a konkrét böngészőnek, és a codeception webdriver modulra, ami megmondja, hogy a codeception hogyan tudja elérni a selenium webdrivert. Ez többféle módon is történhet,a legegyszerűbb, ha a tesztelésre használt böngésző egzakt verziójához letöltjük a megfelelő selenium drivert, ez esetben azonban nagyon erősen függünk a böngészőverziótól, mivel ha a böngésző frissül, akkor új selenium webdrivert kell hozzá letölteni. A másik lehetőség, hogy a böngészőt egy docker és a selenium webdrivert egy konténerben indítjuk el, ez esetben a böngésző verziója nem fog megváltozni soha. A codeception dolga ebben az esetben az, hogy a megelelő porton futó selenium webdriverre küldje el a hostot, ami már a konténeren belül kommunikál a browserrel. Az akceptanciatesztek során a localhostot átküldtem a 4444-es portra, amin a selenium standalone fut, és amitől függ a Chrome-ot tartalmazó konténer. Ily módon bár sajnos nem látjuk ahogy a teszt végigmegy a honlapon, de sokkal fenntarhatóbb teszteket futtathatunk. A Docker konténerben, amit az alkalmazás konténerétől teljesne függetlenül hoztam létre helytakarékosság okán, a selenium standalone legfrissebb verziója fut, ami a 4444-es porton várja az inputot, és a selenium/node-chrome:3.12.0-cobalt böngészővel interaktál. Mivel a fejlesztést Firefoxban végzem, ezért választottam, a Chrome-ot, mint tesztböngészőt, így a munka két böngészőn is ellenőrizve van, másrészt mivel a Chrome Chromium alapú, ezért a többi Chromium alapú rokonböngészőktől, mint az Edge és az Opera is hasonló viselkedést várhatunk el. Természetesen az internet explorerre és a Safarira ez nem jelent garanciát, de igazi cross browser teszteket, bár meg lehetne elméletben egyszerűen valósítani, a gyakorlatban ezek túl erőforrásintenzívek lennének a saját számítógépemen.


