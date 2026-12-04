
# Sprawozdanie rekrutacyjne devops26

Wykonawca: **Mikołaj Bulzacki**

[TOC]

## Zadanie zerowe

![Raptors z statystykami systemu](img/z0.png)

*Rys. 1: Raptors z statystykami z vm*

## Zadanie pierwsze

Przełączenie z hosta `mikolaj-vm` na hosta `bulzacki-vm` zaprezentowano na **[Rys. 2]**. Natomiast z hosta `bulzacki-vm` na hosta `mikolaj-vm` na **[Rys. 3]**

![Przełączenie na host bulzacki-vm](img/switchToBulzacki.png)

*Rys. 2: Zbudowaniu systemu z konfiguracja hosta bulzacki-vm*

![Przełączenie na host mikolaj-vm](img/switchToMikolaj.png)

*Rys. 3: Zbudowaniu systemu z konfiguracja hosta mikolaj-vm*

Wykazanie poprawnie zainstalowanych pakietów dla hosta `mikolaj-vm` zaprezentowano na **[Rys. 4]**

![Zainstalowane pakiety dla mikolaj-vm](img/mikolajPackage.png)

*Rys. 4: Pakiety dla hosta mikolaj-vm*

Wykazanie poprawnie zainstalowanych pakietów dla hosta `bulzacki-vm` oraz aktywnej powłoki zsh wraz z aliasem `fast` zaprezentowano na **[Rys. 5]**

![Zainstalowane pakiety dla bulzacki-vm](img/bulzackiPackage.png)

*Rys. 5: Pakiety dla hosta bulzacki-vm*

Wykonanie połączenia ssh używając konta root zaprezentowano na **[Rys. 6]**, gdzie na górze znajduje się maszyna wirtualna z wyświetlonym adresem ipv4, a na dole dokonanie połączenia ssh.

![Połączenie ssh do root@mikolaj-vm](img/ssh.png)

*Rys. 6: Połączenie ssh do root dla hosta mikolaj-vm*


## Zadanie drugie

Wykazanie poprawnie działających serwisów:

![Serwisy](img/systemctl1.png)

![Serwisy](img/systemctl2.png)

Wykazanie poprawnie działającego traefiku z udostępnianiem serwisu umami:

![Traefik](img/umami-curl.png)







