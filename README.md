# Oppdrag1

Brukerhandlinger
Brukere kan bytte mellom sider i nettstedet, lese om oss og lage en bruker. brukeren blir lagret i databasen.

Lage databasene
For att nettstedet skal fungere må den ha tilgang til databasene i database.sql filen.
Du må først laste ned og sette opp MariaDB
Du må kjøre komandoene som er skrevet i database.sql i rekkefølge top til bunn.
i den første komandoen skrev jeg "YourUserName" her må du skrive ditt eget brukernavn, ikke skriv "YourUserName" i komandoen, det vil ikke funke. (medmindre brukernavnet dit er YourUserName for en eller aen grunn.)
Etter du skriver den første komandoen så vil den be om passordet du lagde til MAriaDB. Når du skriver vil ingen
symbol som indikerer skrift dukke opp, men pc'en plukker fortsatt opp at du skriver. Skriv inn passord. 
derretter skriv de neste komandoene, en etter en.

Koble til
Etter du har skrevet alle sql komandoene må du gå inn på app.py filen.
i toppen av app.py vil du se "def koble_til_database():" 
forandre "host" til IP adressen du har MariaDB databasen på. Du kan finne din IP adresse ved å skrive "ipconfig" i terminalen. derretter må du se etter IPv4 adresse.
forandre "user" til ditt MariaDB brukernavn.
forandre "password" til dit MariaDB passord

Oppstart
Man starter nettsiden med å skrive "Flask run" i terminalen. Derreter vil en https// lenke dukke opp i terminalen.
Bruk den lenken til å åpne nettsiden. Du kan stoppe nettsiden ved å tykke i terminalen og trykke "Ctrl" + "C"


Universal Utforming
Texten er stor nokk til att alle skal klare å lese den.
Den er fargeblind vennlig, siden det er nesten ikke noe farger i den.
Host kan ikke stjele passordene til brukere siden passordet blir om thil en hash.