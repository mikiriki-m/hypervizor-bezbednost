# 

# Bezbednost Hipervizora

## Ranjivosti i Strategije Odbrane

Mila Deusic

Decembar 2026

SADRZAJ

[UVOD	3](#uvod)

[TYPE 1 HIPERVIZORI	3](#type-1-hipervizori)

[TYPE 2 HIPERVIZORI	3](#type-2-hipervizori)

[ARHITEKTURA I ATTACK SURFACE	3](#arhitektura-i-attack-surface)

[GLAVNE RANJIVOSTI HIPERVIZORA	4](#glavne-ranjivosti-hipervizora)

[VM ESCAPES	4](#vm-escapes)

[DEVICE EMULATION I GREšKE VIRTUELNOG HARDVERA	6](#device-emulation-i-greške-virtuelnog-hardvera)

[SIDE-CHANNEL I SPECULATIVE EXECUTION NAPADI	7](#side-channel-i-speculative-execution-napadi)

[RANJIVOSTI U MANAGEMENT INTERFACE I API	8](#ranjivosti-u-management-interface-i-api)

[POGREŠNE KONFIGURACIJE I SLABA IZOLACIJA	9](#pogrešne-konfiguracije-i-slaba-izolacija)

[SNAPSHOTING	10](#snapshoting)

[STRATEGIJE ODBRANE I TEHNIKE OJAČAVANJA HIPERVIZORA	11](#strategije-odbrane-i-tehnike-ojačavanja-hipervizora)

[PATCHOVANJE I AŽURIRANJE HIPERVIZORA I GUEST-ova	11](#patchovanje-i-ažuriranje-hipervizora-i-guest-ova)

[MINIMALIZACIJA ATTACK SURFACE	11](#minimalizacija-attack-surface)

[JAKO UPRAVLJANJE PRISTUPOM I SIGURNI MANAGEMENT PLANE	12](#jako-upravljanje-pristupom-i-sigurni-management-plane)

[MREŽNA IZOLACIJA I SEGMENTACIJA	12](#mrežna-izolacija-i-segmentacija)

[ŠIFROVANJE I SIGURNO SKLADIŠTENJE	12](#šifrovanje-i-sigurno-skladištenje)

[NISKONIVOJSKI MEHANIZMI OJAČAVANJA	12](#niskonivojski-mehanizmi-ojačavanja)

[ZAKLJUČAK	13](#zaključak)

[GLOSSARY	14](#glossary)

[REFERENCES	17](#reference)

# UVOD {#uvod}

Virtualizacija je metoda pokretanja više instanci operativnih sistema istovremeno na jednom fizičkom računaru, a ova mogućnost se ostvaruje putem hipervizora, softverskog ili firmverskog sloja koji upravlja i izoluje ova virtuelna okruženja \[1\]. Kako je virtualizacija postala centralna komponenta cloud computinga, data centara i container-based platformi, ona se vrednuje zbog svoje isplativosti, skalabilnosti, unapređenog disaster recovery-ja i snažne izolacije radnih opterećenja (workload isolation) \[2\]. Poslednjih godina, Advanced Persistent Threats (APT) sve češće ciljaju sloj virtualizacije kako bi zaobišle standardne odbrambene mehanizme i ostvarile gotovo potpunu kontrolu, kao i dugotrajnu, često neotkrivenu postojanost u sistemu. Zbog toga je neophodno da hipervizori budu projektovani i održavani uz snažne bezbednosne mere sposobne da se suprotstave ovakvim pretnjama.

U oblasti sajber-bezbednosti, hipervizori se često smatraju bezbednim po dizajnu, jer implementiraju strogu separaciju između virtualnih mašina i poseduju minimalnu attack surface. Međutim, njihova kritična uloga ih istovremeno čini i jedinstvenom tačkom otkaza (single point of failure) unutar sistema, što ih čini atraktivnom i visoko vrednom metom za maliciozne aktere \[1\]. Uspešan napad na hipervizor može omogućiti VM escape, privilege escalation, curenje podataka i potencijalno potpunu kompromitaciju host okruženja. Shodno tome, razumevanje tehnika koje protivnici koriste za eksploataciju slabosti hipervizora, kao i odgovarajućih zaštitnih mehanizama, od ključnog je značaja za obezbeđivanje virtualizovanih okruženja.

## TYPE 1 HIPERVIZORI {#type-1-hipervizori}

Virtualizacija se ostvaruje apstrakcijom fizičkog hardvera putem Type 1 ili Type 2 hipervizora. Type 1 hipervizor, poznat i kao bare-metal hipervizor, radi direktno na hardveru, zamenjujući tradicionalni operativni sistem, i integriše mehanizme za sprovođenje izolacije i unapređenje bezbednosti \[2\]. Type 1 hipervizori obezbeđuju snažniju izolaciju zahvaljujući manjoj attack surface, hardverski potpomognutim funkcijama virtualizacije i namenskom privilegovanom nivou izvršavanja. Takođe, oni uglavnom pružaju bolje performanse kroz direktan pristup uređajima, efikasno raspoređivanje resursa (scheduling) i pojednostavljeno, optimizovano jezgro (kernel) \[2\]. Iz tih razloga, Type 1 hipervizori predstavljaju standard u enterprise virtualizaciji, nudeći pouzdanost, skalabilnost, napredne mogućnosti upravljanja i snažnu bezbednost. Najpoznatiji primeri uključuju VMware ESXi, Microsoft Hyper-V, Xen i KVM.

## TYPE 2 HIPERVIZORI {#type-2-hipervizori}

Nasuprot tome, Type 2 hipervizori se instaliraju povrh postojećeg operativnog sistema i funkcionišu oslanjajući se na softversku infrastrukturu i servise host OS-a, umesto direktno na hardver. Oni se ponašaju kao obične aplikacije, pri čemu se oslanjaju na host OS za CPU scheduling, upravljanje memorijom i pristup uređajima. Gostujuće virtualne mašine (guest VMs) tretiraju se kao procesi unutar hosta, a hipervizor prevodi zahteve gostujućih sistema u pozive ka host OS-u \[2\]. Kao posledica toga, memorijska izolacija kod Type 2 hipervizora je slabija, budući da host OS predstavlja znatno veću attack surface koja može biti kompromitovana, dok su tehnike virtualne memorije generalno manje efikasne nego kod Type 1 hipervizora. Pored toga, hardverski potpomognute funkcije izolacije ne mogu se u potpunosti iskoristiti, što dodatno ograničava performanse \[2\]. Iz tih razloga, Type 2 hipervizori, kao što su VMware Workstation, VirtualBox i Parallels, najpogodniji su za desktop virtualizaciju, testiranje softvera ili obrazovna okruženja.

## ARHITEKTURA I ATTACK SURFACE {#arhitektura-i-attack-surface}

Hipervizori se oslanjaju na više slojeva apstrakcije kako bi virtualizovali fizički hardver, pri čemu svaki od tih slojeva uvodi potencijalne ranjivosti. Attack surface jednog hipervizora obuhvata sve interfejse i komponente koje povezuju gostujuće virtualne mašine (guest VMs) sa hipervizorom, host operativnim sistemom i osnovnim hardverom. Ovo uključuje CPU i memorijsku virtualizaciju, device emulation, virtuelno umrežavanje (virtual networking) i management plane \[3\]. Kompleksnost ovih međusobno povezanih sistema povećava broj potencijalnih ranjivosti i mogućnosti za eksploataciju, zbog čega su robusna izolacija i bezbednosni mehanizmi od ključnog značaja.

CPU virtualization omogućava da više virtualnih mašina deli fizičke procesore uz očuvanje izolacije između njih \[3\]. Mehanizmi kao što su privilegovani nivoi, hipervizor root mode i CPU scheduling obezbeđuju da guest VM-ovi ne mogu izvršavati privilegovane instrukcije niti međusobno ometati rad jedni drugih \[4\]. Ovi mehanizmi takođe omogućavaju pravičnu raspodelu procesorskih resursa svakoj virtualnoj mašini, iako svaka slabost u scheduling-u ili separaciji privilegija može dovesti do rizika od privilege escalation-a ili side-channel napada \[4\].

Upravljanje memorijom u hipervizorima koristi hardverski potpomognutu translaciju adresa, guest page tables i dvoslojno straničenje (two-level paging) kako bi se obezbedilo da svaka virtualna mašina pristupa isključivo memoriji koja joj je dodeljena \[5\]. TLB tagging i TLB flushing tokom VM context switch-eva sprečavaju curenje memorije između virtualnih mašina \[5\]. Uprkos ovim zaštitama, ranjivosti u mehanizmima upravljanja memorijom mogu izložiti osetljive podatke ili omogućiti neovlašćen pristup između VM-ova.

Device emulation predstavlja još jednu kritičnu komponentu, pri čemu softverska emulacija, paravirtualized drivers i IOMMU zajedno rade na izolaciji memorije kojoj uređaji mogu pristupati između različitih virtualnih mašina. IOMMU mapira memorijske regione na konkretne VM, sprečavajući neovlašćen pristup između njih \[3\]. Međutim, neadekvatne konfiguracije ili ranjivosti u emulacionom softveru mogu dovesti do eksploatacije deljenih hardverskih resursa, potencijalno omogućavajući jednoj virtualnoj mašini da pristupi memoriji ili uređajima druge \[3\].

Mehanizmi virtuelnog umrežavanja, uključujući software-defined prekidače, VLAN-ove i filtriranje paketa, sprovode mrežnu izolaciju između virtualnih mašina i sprečavaju neovlašćeno presretanje ili manipulaciju saobraćajem \[3\]. Iako ovi mehanizmi pružaju neophodnu bezbednost, pogrešne konfiguracije ili propusti u virtuelnom mrežnom stack-u mogu izložiti VM mrežnim napadima \[3\].

Management plane, koji je zadužen za zadatke kao što su VM provisioning, snapshot-ovi i migracija virtualnih mašina, uvodi dodatne softverske zaštitne mehanizme \[6\]. Na primer, tehnike poput memory zeroing-a, ballooning-a za kooperativno upravljanje memorijom i VMExit handling-a pomažu u očuvanju izolacije i bezbednosti tokom životnog ciklusa virtualnih mašina \[6\]. Uprkos ovim zaštitama, ranjivosti unutar management plane-a ili slabosti u migracionim protokolima mogu omogućiti napadačima da iskoriste upravljačke interfejse, što može dovesti do neovlašćenog pristupa ili manipulacije konfiguracijama VM.

Na kraju, savremeni hipervizori integrišu napredne bezbednosne funkcije, uključujući mitigacije za side-channel napade i tehnologije confidential computinga \[3\]. Ove tehnologije obuhvataju tehnike kao što su cache partitioning i hardverski potpomognute secure enclave-ove, koje štite osetljive podatke čak i od niskonivojskih napada. Rastuća kompleksnost arhitekture hipervizora zahteva kontinuiranu inovaciju u oblasti bezbednosnih mehanizama kako bi se osiguralo da virtualne mašine ostanu izolovane i bezbedne u odnosu na nove i nastajuće pretnje.

# GLAVNE RANJIVOSTI HIPERVIZORA {#glavne-ranjivosti-hipervizora}

## VM ESCAPES {#vm-escapes}

VM escape je vrsta bezbednosne eksploatacije u kojoj napadač uspeva da “izađe” iz virtualne mašine i ostvari neovlašćen pristup osnovnom host sistemu ili drugim VM-ovima koji se izvršavaju na istom hostu. Ovakav proboj narušava izolaciju između virtualizovanih okruženja i omogućava napadaču potencijalnu privilege escalation, izvršavanje proizvoljnog koda ili eksfiltraciju osetljivih podataka \[7\], \[8\]. Kada napadač jednom dobije pristup hostu, može se lateralno kretati kroz sistem, kompromitujući više virtualnih mašina ili čak ceo host \[9\].

U multi-tenant cloud okruženjima, gde više organizacija deli istu fizičku infrastrukturu, VM escape napadi su naročito opasni. Jedan uspešan proboj može dovesti u rizik više zakupaca (tenants), omogućavajući napadaču da istovremeno cilja više organizacija \[8\]. Pored toga, ovakav eksploatacioni scenario predstavlja ozbiljnu pretnju i za cloud service providere, jer kompromitacija cloud management plane može ugroziti čitavo cloud okruženje \[9\]. Zbog toga su VM escape napadi izuzetno privlačni napadačima, jer omogućavaju izazivanje široko rasprostranjene štete uz relativno mali napor \[10\].

Iako su relativno retki zbog visoke tehničke složenosti, VM escape napadi se najčešće zasnivaju na zero-day ranjivostima u hipervizor-u ili virtualizacionom softveru, što ih čini teškim za detekciju i odbranu \[7\]. Ove ranjivosti se obično brzo zakrpljuju nakon otkrivanja, ali potencijalna šteta tokom perioda eksploatacije ostaje značajan bezbednosni problem \[11\].

VM escape se može ostvariti kroz više tehničkih puteva, uključujući ranjivosti u upravljanju memorijom (memory corruption), propuste u device emulation-u, neadekvatno rukovanje hypercall-ovima i VMExit-ima, Direct Memory Access (DMA) i IOMMU pogrešne konfiguracije, kao i neodgovarajuću izolaciju deljenih resursa \[9\], \[12\].

Ranjivosti tipa memory corruption, kao što su buffer overflow, use-after-free greške, integer overflow i out-of-bounds upisi, predstavljaju česte metode za ostvarivanje VM escape napada \[10\]. Ove ranjivosti omogućavaju napadačima da prepišu ili oštete strukture podataka u memoriji hipervizora, što može dovesti do izvršavanja proizvoljnog koda ili code injection \[13\]. Kada guest VM uspešno kompromituje memoriju hipervizora, ona može preuzeti kontrolu nad njegovim izvršavanjem i zaobići izolaciju između VM-a i host sistema \[7\].

Značajan primer ranjivosti zasnovane na memory corruption-u je CVE-2025-2509, koja uključuje out-of-bounds read i omogućava guest VM-u da pristupi memorijskim adresama izvan dodeljenog opsega \[14\]. Ovaj propust nastaje usled neadekvatnog rukovanja podacima o vertex elementima, gde posebno konstruisani ulazi mogu izazvati out-of-bounds read u funkciji util\_format\_description \[14\].

Ranjivosti u device emulation predstavljaju užu klasu propusta koji nastaju u softveru zaduženom za emulaciju virtuelnih hardverskih uređaja. Iako mnoge od ovih ranjivosti takođe uključuju memory corruption, one su specifične po tome što se attack surface nalazi direktno u sloju emulacije uređaja. Kako se emulirani uređaji izvršavaju u privilegovanom kontekstu unutar hipervizora, eksploatacija ovih propusta omogućava malicioznom guestu da direktno manipuliše hipervizorom i potencijalno zaobiđe izolaciju između virtualnih mašina \[7\], \[9\].

Primer device emulation ranjivosti koja je dovela do VM escape je CVE-2015-5154, heap-based buffer overflow u QEMU emulaciji virtuelnog CD-ROM uređaja \[15\]. Aktiviranjem virtuelnog CD-ROM-a unutar guest VM, napadači su mogli da šalju posebno oblikovane ATAPI (Advanced Technology Attachment Packet Interface) komande hipervizoru, izazivajući buffer overflow i omogućavajući izvršavanje proizvoljnog koda na host sistemu \[15\]. Pošto se emulacija izvršava u privilegovanom kontekstu, ova ranjivost je omogućila probijanje VM izolacije i preuzimanje kontrole nad hostom \[7\].

Hypercalls predstavljaju privilegovane zahteve koje guest VM upućuje hipervizoru radi izvršavanja privilegovanih operacija. Ukoliko hipervizor ne validira pravilno ove hypercall-ove ili stanje guest VM-ova, može doći do privilege escalation, što dalje može omogućiti VM escape \[9\]. VMExit je proces tokom kojeg se kontrola prenosi sa guest VM nazad na hipervizor, najčešće radi obrade privilegovanih operacija. Zlonamerno konstruisani hypercall zahtevi ili VMExit stanja mogu navesti hipervizor da izvrši neželjene operacije ili dodeli neovlašćene privilegije, čime se zaobilazi VM izolacija i potencijalno omogućava izvršavanje proizvoljnog koda na hostu \[11\].

DMA (Direct Memory Access) i IOMMU (Input-Output Memory Management Unit) pogrešne konfiguracije mogu dodatno olakšati VM escape napade, jer omogućavaju guest VM da zaobiđe memorijsku izolaciju i pristupi neovlašćenim memorijskim regionima. IOMMU  je zadužen za mapiranje memorije uređaja na adresne prostore pojedinačnih VM i sprovođenje kontrola pristupa za DMA operacije. Kada je IOMMU pogrešno konfigurisan ili sadrži ranjivosti, može doći do neadekvatne izolacije DMA transakcija, što omogućava guest VM da pristupi memoriji izvan dodeljenih granica \[9\]. Na taj način, guest može čitati ili menjati memoriju drugih VM ili čak hosta, čime se narušava izolacija i kompromituje bezbednost hipervizora.

CVE-2024-40923 je DMA ranjivost u vmxnet3, VMware-ovom virtuelnom mrežnom drajveru \[16\]. Do propusta dolazi kada AX data ring nije pravilno onemogućen nakon neuspele DMA alokacije. Ukoliko funkcija vmxnet3\_rq\_create() ne uspe da alocira memoriju, vmxnet3\_rq\_destroy\_all\_rxdataring ne resetuje desc\_size, što dovodi do referenciranja nevalidne memorije od strane hipervizora \[16\]. Maliciozni guest VM može iskoristiti ovu grešku za manipulaciju DMA operacijama i pristup memoriji izvan svog dodeljenog regiona, što potencijalno može dovesti do VM escape.

Eksploatacija deljenih resursa u virtualizaciji, kao što su deljena memorija ili ring buffer, takođe može dovesti do VM escape napada ukoliko ne postoje adekvatni mehanizmi kontrole pristupa i validacije. Mnogi hipervizori koriste deljene memorijske regione ili bafere za komunikaciju između guest VM, hosta, a ponekad i između više VM-ova. Ako hipervizor ne sprovodi stroge granice i validaciju nad ovim deljenim resursima, maliciozni guest VM može manipulisati sadržajem bafera kako bi ubacio zlonamerne podatke ili narušio tok izvršavanja, što može dovesti do zaobilaženja izolacije i eskalacije privilegija \[8\], \[9\].

CVE-2019-14821 je out-of-bounds ranjivost u KVM hipervizor-u unutar Linux kernela \[17\]. Problem nastaje tokom obrade coalesced MMIO write operacija, gde indekse ring buffer-a može kontrolisati neprivilegovani korisnik sa pristupom uređaju /dev/kvm. Eksploatacija ove ranjivosti može dovesti do out-of-bounds pristupa memoriji, rezultujući denial of service ili potencijalnom privilege escalation na host sistemu \[17\].

## DEVICE EMULATION I GREšKE VIRTUELNOG HARDVERA {#device-emulation-i-greške-virtuelnog-hardvera}

Kao što je prethodno razmatrano, ranjivosti u device emulation predstavljaju značajan bezbednosni rizik, jer se emulacija virtuelnih uređaja izvršava sa privilegovanim pristupom u sistemu, najčešće na ring-0 nivou (kernel nivo) ili u hipervizor mode \[9\]. Ovakav privilegovani pristup omogućava hipervizoru direktno upravljanje interakcijama sa uređajima, kao što su I/O operations, pristup memoriji i alokacija resursa. Samim tim, svi propusti ili pogrešne konfiguracije u kodu za device emulation izlažu sistem potencijalnoj eksploataciji od strane napadača \[7\]. S obzirom na to da emulacija virtuelnih uređaja često komunicira sa kritičnim sistemskim komponentama i resursima, ranjivosti u ovom sloju postaju naročito atraktivne mete za maliciozne aktere koji teže privilege escalation ili narušavanju izolacije \[8\].

Hipervizori podržavaju više nivoa virtualizacije, pri čemu su full virtualization i para-virtualization dva osnovna pristupa \[18\]. Kod full virtualization, hipervizor emulira kompletno hardversko okruženje, omogućavajući pokretanje neizmenjenih guest operating system-a bez ikakvih modifikacija. Ovaj pristup pruža veliku fleksibilnost, ali uvodi i performansni overhead, jer hipervizor mora da presreće i prevodi operacije guesta u odgovarajuće akcije nad fizičkim hardverom \[19\].

Nasuprot tome, para-virtualization zahteva da guest OS bude svestan hipervizora, odnosno da bude modifikovan kako bi komunicirao sa hipervizorom putem jasno definisanog interfejsa \[18\]. Ovakav pristup omogućava efikasnije upravljanje resursima, jer hipervizor i guest OS direktno komuniciraju, smanjujući overhead povezan sa potpunom hardverskom emulacijom \[19\]. Međutim, ova efikasnost dolazi po cenu kompatibilnosti, budući da se mogu koristiti samo modifikovani guest OS. Dodatno, para-virtualization može unaprediti bezbednost smanjenjem attack surface koji proizilazi iz device emulation i presretanja privilegovanih instrukcija \[9\].

Kako bi se ublažili rizici koje nose ranjivosti u device emulation, ključno je implementirati robusne mehanizme izolacije uređaja koji obezbeđuju stroge granice između guest VM i host sistema. Tehnike kao što su interrupt remapping, IOMMU i DMA isolation igraju centralnu ulogu u unapređenju bezbednosti \[9\].

Interrupt remapping predstavlja kritičan mehanizam izolacije u savremenim hipervizorima, jer obezbeđuje da se hardverski prekidi (interrupts) generisani od strane uređaja rutiraju isključivo ka predviđenoj virtualnoj mašini, a ne ka hostu ili drugom guestu \[9\]. Bez interrupt remapping, guest kome je dodeljen virtuelni ili fizički uređaj mogao bi direktno da utiče na interrupt controller, omogućavajući ubacivanje prekida u druge VM ili ometanje izvršavanja hipervizora. Interrupt remapping uvodi translacioni sloj, koji se implementira putem IOMMU interrupt remapping tables ili ekvivalentnih hardverskih mehanizama, i koji vezuje svaki izvor prekida za određeni guest domain \[9\].

Pošto se rutiranje prekida konfiguriše kroz privilegovane operacije hipervizora, svaki propust u načinu na koji hipervizor validira zahteve guesta koji utiču na stanje prekida, kao što su MSI/MSI-X konfiguracije ili dodela uređaja, može otvoriti prostor za interrupt-based napade \[7\]. Takvi propusti mogu omogućiti VM da utiče na scheduling, izazove nepredviđene VMExit-e ili ošteti stanje hipervizora. U težim slučajevima, neadekvatan interrupt remapping može se kombinovati sa slabostima u DMA ili IOMMU mehanizmima, čime se parcijalna kompromitacija eskalira u potpuni VM escape \[8\]. Primer ranjivosti povezane sa prekidima je CVE-2010-2653, koja dokumentuje race condition u Linux kernelu tokom obrade Hipervizor Virtual Console uređaja. Ovaj propust omogućava lokalnim korisnicima da zloupotrebe neadekvatnu validaciju prekida, potencijalno izazivajući denial of service ili druge negativne efekte manipulacijom hipervizor interrupt state \[20\].

IOMMU i DMA isolation mehanizmi su od fundamentalnog značaja za sprečavanje da guest VM ostvari nepredviđen pristup memoriji hosta ili drugih VM, naročito kada su guestu izloženi emulirani PCIe uređaji i MMIO opsezi \[9\]. Hipervizor emulira PCI configuration space, uključujući BAR (Base Address Registers), koji definišu gde se MMIO registri pojavljuju u fizičkom adresnom prostoru guesta. Ukoliko hipervizor ne sprovodi strogu validaciju ili ne nameće pravilnu kontrolu ovih mapiranja, maliciozni guest može iskoristiti ovaj propust, na primer preklapanjem MMIO BAR, čime se hipervizor navodi da pogrešno usmeri pristupe registrima i ošteti interno stanje \[7\].

Ova klasa napada postaje znatno opasnija kada se kombinuje sa uređajima sposobnim za DMA. Bez adekvatnog IOMMU sprovođenja, maliciozni guest može programirati virtuelni ili passed-through uređaj da izdaje DMA zahteve ka proizvoljnim fizičkim adresama hosta, omogućavajući neovlašćeno čitanje ili pisanje memorije \[9\]. Ranjivosti poput CVE-2015-4856 u Oracle VirtualBox, koja se aktivira preklapanjem MMIO BAR, ilustruju kako guest može izazvati čitanje neinicijalizovane memorije ili pad hipervizora \[21\]. Slični problemi su identifikovani i u emulaciji grafičkih uređaja, gde nepravilno formirane FIFO komande smeštene u deljene MMIO ring buffere dovode do guest-to-host memory corruption \[7\]. Pošto MMIO opsezi, ring bufferi i DMA descriptori često sadrže polja pod kontrolom napadača, svaki propust u validacionoj logici hipervizora može se direktno pretvoriti u proizvoljan pristup memoriji hosta, što dodatno naglašava važnost stroge IOMMU konfiguracije i robusne MMIO validacije.

## SIDE-CHANNEL I SPECULATIVE EXECUTION NAPADI {#side-channel-i-speculative-execution-napadi}

Speculative execution je optimizaciona tehnika u CPU pri kojoj se instrukcije duž predviđenih grananja izvršavaju unapred, pri čemu se mikroarhitektonsko stanje ažurira čak i ako se predviđanje pokaže netačnim \[22\]. Napadači zloupotrebljavaju ovakvo ponašanje korišćenjem side channel ili covert channel tehnika kako bi izvukli tajne, poput kernel memorije ili struktura hipervizora, koje se nalaze izvan njihovog bezbednosnog domena \[23\]. Domain-bypass transient execution napadi predstavljaju najveću pretnju hipervizorima, jer protivnici izvršavaju transient instrukcije koje zaobilaze hardverski nametnute kontrole pristupa i kodiraju tajne u sporedne kanale, kao CPU cache, putem transmitter instrukcija \[24\]. Non-transient receiver kod zatim može rekonstruisati procurele podatke korišćenjem tehnika analize cache, poput Flush+Reload \[25\].

Sami procureli podaci predstavljaju ozbiljnu opasnost: lozinke ili kriptografski ključevi mogu omogućiti privilege escalation; kernel pointeri mogu obesmisliti KASLR (Kernel Address Space Layout Randomization); hipervizor metadata može otkriti interne rasporede, lokacije objekata ili kontrolne strukture; dok osetljive vrednosti mogu olakšati return-oriented programming (ROP) ili jump-oriented programming (JOP) eksploatacije omogućavanjem precizne kontrole toka izvršavanja \[26\]. Ovakva otkrivanja mogu dodatno omogućiti lateral movement kroz ponovno korišćenje kredencijala, ekstrakciju tokena ili neovlašćen pristup susednim servisima \[24\].

U kontekstu hipervizora, transient-bypass kompromitacije su posebno kritične jer podrivaju osnovne mehanizme koji sprovode izolaciju virtualnih mašina \[9\]. Ako guest VM u transient režimu pročita memoriju hipervizora, može dobiti interne kontrolne strukture kao što su VMCS ili VMCB polja, podatke o scheduling-u, kao i MMU i virtuelne TLB metapodatke, čime stiče uvid u ili indirektan uticaj na stanje virtualizacije \[27\]. Ovakvi napadi mogu takođe otkriti host ili hipervizor kernel pointere, omogućavajući zaobilaženje KASLR i čineći naknadne memory corruption eksploatacije protiv virtual machine monitora znatno pouzdanijim \[26\]. Izlaganje page table ili extended page table (EPT/NPT) metapodataka može dodatno otkriti kako se fizičke stranice guesta mapiraju na fizičku memoriju hosta, omogućavajući preciznije i ciljanije pokušaje eksploatacije \[24\]. Pored toga, u multi-tenant cloud okruženjima, speculative execution napadi mogu dovesti do curenja podataka koji pripadaju kolociranim VM, direktno narušavajući garancije međusobne poverljivosti između virtualnih mašina \[9\]. Čak i bez direktne modifikacije memorije, samo saznanje o rasporedu, strukturi i zaštićenim vrednostima unutar hipervizora slabi granicu izolacije i pruža napadačima interno znanje neophodno za eskalaciju iz ograničenog guest VM u privilegovani host kontekst ili za lateralno pomeranje ka drugim VM, potencijalno omogućavajući potpuni VM escape \[27\].

## RANJIVOSTI U MANAGEMENT INTERFACE I API {#ranjivosti-u-management-interface-i-api}

Hipervizor management interface predstavlja kontrolni sloj koji administratori koriste za kreiranje, konfiguraciju, nadzor i upravljanje virtualnim mašinama i osnovnim host sistemom. Primeri uključuju VMware vCenter za ESXi i libvirt/virsh za KVM bazirana okruženja. Budući da ovaj interfejs poseduje potpunu kontrolu nad VM lifecycle operacijama, snapshotovima, pristupom memoriji i konfiguracijom hosta, on postaje primarna meta napada, jer kompromitacija management plane praktično daje napadaču potpunu kontrolu nad svim VM i samim hipervizorom.

Primarna pretnja je neovlašćena eskalacija ka upravljačkim privilegijama (management privileges), što napadaču omogućava administraciju VM, ekstrakciju njihove memorije ili sadržaja diskova, rekonfiguraciju mreže ili izvršavanje proizvoljnih hipervizor operacija. Najčešće klase ranjivosti uključuju propuste u autentifikaciji i autorizaciji, gde slabo rukovanje kredencijalima, nepotpuna RBAC primena ili izloženi podrazumevani nalozi omogućavaju napadaču pristup management plane-u. Greške u validaciji ulaza u management API-jima predstavljaju još jedan značajan vektor napada: nepravilno formirani parametri, neočekivana stanja objekata ili race condition-i mogu izazvati logičke greške ili nepredvidivo ponašanje privilegovanih servisa. Slabosti u upravljanju sesijama i tokenima, kao što su replayable session ID, nepravilno ograničeni OAuth/SSO tokeni ili nedovoljna CSRF zaštita, mogu omogućiti preuzimanje postojećih administratorskih sesija.

Dodatni vektori napada uključuju nebezbedne udaljene upravljačke kanale (remote management channels), gde pogrešno konfigurisan TLS, nepotpuna validacija sertifikata ili plaintext upravljački protokoli izlažu administrativni saobraćaj presretanju ili manipulaciji. Integration i plugin ekosistemi dodatno proširuju trusted computing base: third-party ekstenzije za orkestraciju, skladištenje ili umrežavanje često se izvršavaju sa povišenim privilegijama i istorijski su uvodile probleme poput deserialization ranjivosti, konfuzije granica privilegija ili nebezbednog izlaganja API. Konačno, propusti u separaciji multi-tenant control-plane, gde tenant-facing API nenamerno pružaju pristup host-nivou funkcionalnosti, mogu omogućiti jednom zakupcu da dobije uvid u resurse drugih zakupaca ili da na njih utiče.

CVE-2021-21972 je remote code execution ranjivost u vSphere Client koja omogućava neautentifikovanom napadaču sa mrežnim pristupom portu 443 da izvrši proizvoljne komande na osnovnom operativnom sistemu koji hostuje vCenter Server, sa punim administrativnim privilegijama \[28\]. Pošto je vCenter autoritativna management komponenta za ESXi host i VM lifecycle operacije, uspešna eksploatacija rezultuje trenutnom kontrolom nad svim povezanim hipervizorima i virtualnim mašinama. Ranjivost nastaje usled neadekvatne validacije ulaza i nedovoljne izolacije privilegija unutar vCenter Server plugin, a pogađa više verzija vCenter Server i VMware Cloud Foundation.

## POGREŠNE KONFIGURACIJE I SLABA IZOLACIJA {#pogrešne-konfiguracije-i-slaba-izolacija}

Pogrešne konfiguracije nastaju kada je virtualizacioni sistem implementiran ili konfiguran na način koji krši bezbednosne pretpostavke koje je hipervizor dizajniran da sprovede, efektivno narušavajući njegov threat model na operativnom sloju \[9\]. One su opasne jer napadač ne mora da eksploatiše softverski propust; relevantna granica izolacije već je izložena zbog pogrešne konfiguracije, a hardverske ili softverske mitigacije u tom slučaju ne pružaju zaštitu \[8\]. Kao rezultat toga, bezbednosni uticaj pogrešne konfiguracije može biti jednak ili veći od dokumentovane ranjivosti hipervizora, jer direktno kompromituje integritet mehanizama izolacije koji čine osnovu virtualizacije \[9\].

Jedna kritična pogrešna konfiguracija hipervizora uključuje izlaganje ili nedovoljnu izolaciju management plane od nepouzdane mreže. Kada su servisi kao što su vCenter, libvirt, ili Xen toolstack dostupni iz guest ili eksternih mreža zbog slabog firewall, pogrešne mrežne segmentacije ili podrazumevanih kredencijala, guest domen dobija nepredviđeni pristup komponentama koje orkestriraju VM lifecycle operacije i konfiguraciju host \[7\]. Ovo ruši razdvajanje između guest i management domena i omogućava direktnu interakciju sa privilegovanim kontrolnim putem. Realan primer desio se kada su vCenter servisi nenamerno bili dostupni iz tenant VM-ova, što je omogućilo eksploataciju CVE-2021-21972 i dovelo do remote code execution na vCenter host \[28\].

Pogrešne konfiguracije su naročito opasne u cloud okruženjima, jer hipervizor i njegov management stack sprovode izolaciju za veliki broj međusobno nepouzdanih zakupaca, i jedna greška u konfiguraciji može kompromitovati ovu izolaciju u velikom obimu \[9\]. U multi-tenant cloud, deljeni infrastrukturni elementi, poput virtuelnih mreža, skladišnih backend, orchestration API i management servisa, funkcionišu sa visokim privilegijama i širokim uvidom u resurse mnogih korisnika; kada su ovi elementi pogrešno segmentirani, izloženi ili implementirani bez potrebnih hardverskih zaštita, napadač iz jednog tenanta može direktno pristupiti resursima drugih \[8\]. Pošto pogrešne konfiguracije nastaju van code path hipervizora, tradicionalne zaštite ne važe, što omogućava napadačima da eksploatišu operativne slabosti bez potrebe da zaobilaze softverske ranjivosti. To čini pogrešne konfiguracije jednim od najsnažnijih uzroka kompromitacije u cloud okruženjima, sposobnim da prekinu izolaciju između guest-to-guest ili guest-to-host jednim operativnim propustom \[9\].

Nepravilna ili nepotpuna IOMMU konfiguracija tokom PCIe passthrough predstavlja još jednu visokorizičnu pogrešnu konfiguraciju. Ako su Intel VT-d ili AMD-Vi isključeni, pogrešno konfigurisani ili rade u identity-mapping režimu, guest koji kontroliše passed-through uređaj može vršiti DMA u fizičku memoriju hosta \[9\]. Ovo zaobilazi izolaciju memorije između guest i hipervizora i može otkriti hipervizor strukture, kernel memoriju ili podatke drugih VM. Analize stvarnih nesigurnih PCI passthrough konfiguracija pokazale su da neadekvatno DMA remapping omogućava malicioznim guest-ovima da izvrše proizvoljna DMA pisanja u memoriju hosta, direktno kompromitujući integritet hipervizora \[7\], \[9\].

Treća značajna klasa pogrešnih konfiguracija proizilazi iz nepravilne virtuelne mreže ili izolacije skladišta između zakupaca. Kada su mrežni overlay, VLAN ili virtuelni switch pogrešno konfigurisani, više VM iz različitih zakupaca može deliti isti Layer-2 broadcast domain, omogućavajući packet sniffing, ARP spoofing ili neovlašćeno otkrivanje servisa \[8\]. Slično tome, pogrešno konfigurisani multi-tenant storage backend mogu izložiti deljene datastore, snapshot ili volume metapodatke nepredviđenim VM \[9\]. U nekoliko OpenStack implementacija, nepravilna Neutron mrežna segmentacija dovela je do toga da tenant VM dele isti VXLAN ili VLAN segment, što je omogućilo jednom tenantu da posmatra broadcast saobraćaj koji potiče iz instanci drugog zakupca \[29\].

## SNAPSHOTING {#snapshoting}

Snapshot napad nastaje kada napadač dobije neovlašćen pristup hipervizor generisanom VM snapshot-u, koji sadrži kompletnu, tipično nešifrovanu kopiju fizičke memorije guesta, CPU register i internog kernel stanja u određenom trenutku \[30\], \[9\]. Pošto snapshot-ovi čuvaju sirove podatke na nivou mašine, napadač eksploatiše semantic gap, razliku između niskonivojskih bajtova memorije i visokonivojskih operativnosistemskih konstrukata, kako bi rekonstruisao tajne \[31\]. Napadi na snapshot su prvenstveno napadi koji krše poverljivost unutar modela pretnji virtualizacije, omogućavajući napadačima da zaobiđu zaštitu unutar guesta, jer analiza se vrši van mreže (offline), izvan bezbednosne granice guest-a \[33\]. Oni ciljaju management i storage plane hipervizora, a ne sam kod hipervizora, predstavljajući oblik post-kompromitacionog izvlačenja podataka ili propusta u izolaciji između zakupaca kada su snapshot-ovi pogrešno konfigurisani ili dostupni preko više tenanta \[9\]. Pošto kompromitacija snapshot-a pruža potpun uvid u memoriju guesta, to predstavlja visokorizični proboj guest-to-guest ili guest-to-host izolacionih garancija koje virtualizacija treba da obezbedi \[8\].

Neovlašćeno kreiranje snapshot-a događa se kada napadač, maliciozni zakupac ili kompromitovani nalog management plane može pokrenuti generisanje snapshot za VM kojim ne bi trebalo da upravlja. Snapshot-ovi beleže kompletnu memorijsku sliku VM, uključujući promenljive tajne kao što su kriptografski ključevi, kredencijali i kernel strukture \[30\]. Sticanje mogućnosti za iniciranje snapshot-a praktično je ekvivalentno dobijanju kompletne memorijske kopije po potrebi. Ovo obično nastaje usled pogrešno konfigurisanih politika identiteta i pristupa (IAM) ili RBAC u cloud platformama, gde je kreiranje snapshot-a namenjeno privilegovanoj operaciji upravljanja hipervizor-om, ali je nenamerno izloženo korisnicima sa nižim privilegijama ili preko više zakupaca \[9\].

Napadi vraćanjem snapshot-a nastaju kada napadač može vratiti VM na prethodni snapshot, efektivno vraćajući sistem u stanje po izboru napadača. Ovo omogućava ponovnu aktivaciju poznatih ranjivosti, vraćanje kompromitovanih kredencijala, reinstalaciju prethodno ubačenog malvera ili povratak kriptografskog materijala, što vodi do ponovne upotrebe ključeva, nonce-ova i drugih kriptografskih propusta \[32\]. Pošto vraćanje snapshot-a zaobilazi uobičajene procese zakrpa, odbranu u toku izvršavanja i monitoring integriteta, ono funkcioniše kao napad na privilegije unazad (privilege rollback attack), podrivajući sigurnosne garancije ažuriranja sistema i kontinuiteta stanja \[9\].

Krađa snapshot-a događa se kada su uskladišteni snapshot-ovi dostupni neovlašćenim licima zbog pogrešne konfiguracije backend skladišta. Fajlovi hipervizor snapshot-a obično se čuvaju u deljenim datastore-ovima kao što su Ceph RBD pool-ovi, S3-kompatibilna skladišta, NFS deljenja ili VMware VMFS datastore-ovi; neadekvatni access control liste, propusti u multi-tenant izolaciji, nedostatak šifrovanja u mirovanju ili otkrivene putanje skladišta mogu omogućiti napadačima da kopiraju ili preuzmu kompletne memorijske slike \[33\], \[9\]. Jednom kada se snapshot-ovi eksfiltriraju, mogu se analizirati van mreže (offline), bez interakcije sa aktivnim VM-om, omogućavajući izvlačenje kriptografskih ključeva, kredencijala, stanja aplikacija i kernel-level informacija bez aktiviranja mehanizama detekcije unutar guest-a \[31\].

Maliciozna upotreba snapshot-a za izbegavanje otkrivanja malvera koristi hipervizorom upravljane snapshot-ove kao osnovu za manipulaciju stanjem izvan opsega (out-of-band) i za postizanje skrivenog opstanka (stealth persistence). Napadač sa privilegovanim pristupom virtualizacionom sloju može napraviti snapshot i modifikovati njegovu memoriju ili disk stanje dok je VM u stanju mirovanja, ostavljajući unutrašnje provere integriteta i odbranu u toku izvršavanja slepu na promene \[30\]. Iako Direct Kernel Structure Manipulation (DKSM) nije tehnika malvera per se, ona demonstrira kako napadač može rebase-ovati ili korumpirati kernel objekte izvan guest-a, de-sinhronizujući Virtual Machine Introspection (VMI) monitore i poništavajući njihove semantičke pretpostavke \[31\]. Kada se primeni pri učitavanju snapshot-a, DKSM-stil manipulacije rezultuje VM-om koji nastavlja izvršavanje sa modifikovanim kernel stanjem na nivou hipervizora, a koje se interno pojavljuje konzistentno za guest OS. Kao rezultat toga, snapshot-ovi stvaraju trajan, semantički narušavajući kanal za izbegavanje otkrivanja, kroz koji hipervizor-side manipulacija može sistematski zaobići mehanizme detekcije unutar guesta i narušiti poverenje u VMI model \[33\].

# STRATEGIJE ODBRANE I TEHNIKE OJAČAVANJA HIPERVIZORA {#strategije-odbrane-i-tehnike-ojačavanja-hipervizora}

Osiguranje hipervizora zahteva višeslojni pristup odbrane koji adresira ranjivosti na čitavoj attack surface. Bezbednost hipervizora se ne postiže jednim mehanizmom, već kombinacijom strategija koje štite svaki sloj, od osnovnog hardvera i firmvera, preko samog hipervizor core, pa do guest VM. Primena sveobuhvatnog pristupa omogućava organizacijama da smanje rizik od eksploatacije, ograniče posledice potencijalnih kompromitacija i ojačaju ukupnu otpornost sistema. Implementacija više komplementarnih mehanizama i politika osigurava da, čak i ako je jedan sloj kompromitovan, ostale odbrane ostaju aktivne i umanjuju efekte napada. Sledeće sekcije detaljno opisuju specifične strategije odbrane i tehnike ojačavanja namenjene unapređenju bezbednosti hipervizor-a na različitim nivoima.

## PATCHOVANJE I AŽURIRANJE HIPERVIZORA I GUEST-ova {#patchovanje-i-ažuriranje-hipervizora-i-guest-ova}

Redovno patch-ovanje i ažuriranje kako hipervizora, tako i guest VM predstavlja kritičnu strategiju odbrane, jer ublažava poznate ranjivosti i smanjuje attack surface \[9\]. Hipervizori, kao sloj koji kontroliše više VM, često su meta napada, a nepopravljeni propusti mogu omogućiti napadačima eskalaciju privilegija, bekstvo iz granica guest-a ili kompromitaciju host sistema \[7\], \[8\]. Slično, guest operativni sistemi i aplikacije moraju biti ažurirani kako bi se sprečilo širenje malvera i eksploatacija ranjivosti koje mogu indirektno ugroziti hipervizor ili management stack \[9\].

Efikasno upravljanje patch-evima uključuje pravovremeno identifikovanje bezbednosnih obaveštenja, rigorozno testiranje kompatibilnosti sa postojećim opterećenjima i sistematsku implementaciju kako bi se minimalizovalo vreme zastoja \[9\]. Automatizacija distribucije patch-eva i praćenje statusa ažuriranja na oba sloja, hipervizor i guest, dodatno jača ukupnu bezbednosnu poziciju i obezbeđuje doslednu zaštitu protiv novih i emergentnih pretnji \[8\].

## MINIMALIZACIJA ATTACK SURFACE {#minimalizacija-attack-surface}

Smanjenje attack surface predstavlja osnovnu strategiju za unapređenje bezbednosti hipervizora smanjenjem broja potencijalnih ulaznih tačaka za napadače \[9\]. Ovo uključuje onemogućavanje ili uklanjanje nepotrebnih servisa, drajvera i interfejsa na hipervizoru i guest mašinama, kao i ograničavanje izloženih management konzola i mrežnog pristupa samo na ono što je striktno neophodno \[7\]. Smanjenjem komponenti i funkcionalnosti koje bi mogle biti eksploatisane, organizacije smanjuju verovatnoću uspešnog napada i pojednostavljuju kontinuirani nadzor i ojačavanje sistema \[8\]. Dodatno, sprovođenje principa najmanjih privilegija za administratorski pristup i izolacija kritičnih radnih opterećenja dodatno ograničavaju mogućnosti lateralnog kretanja i eskalacije privilegija \[9\]. Sistematski pristup smanjenju attack surface komplementira druge bezbednosne mehanizme, stvarajući efikasnije i otpornije virtualizacijsko okruženje \[8\].

## JAKO UPRAVLJANJE PRISTUPOM I SIGURNI MANAGEMENT PLANE {#jako-upravljanje-pristupom-i-sigurni-management-plane}

Implementacija jakih kontrola pristupa i osiguranje management plane ključno je za sprečavanje neovlašćenog pristupa hipervizorima i virtualizovanim resursima \[9\]. Ovo uključuje primenu visefaktorske autentifikacije, kontrolu pristupa zasnovanu na ulogama (RBAC) i striktnih pravila za lozinke administrativnih korisnika \[7\]. Management interfejsi, API-ji i konzole treba da budu dostupni isključivo preko sigurnih, šifrovanih kanala, dok je beleženje svih administrativnih akcija ključno za odgovornost i reviziju \[8\]. Ograničavanje administrativnih privilegija na minimum potreban i redovan pregled prava pristupa smanjuju rizik od unutrašnjih pretnji i lateralnog kretanja unutar virtuelnog okruženja \[9\].

## MREŽNA IZOLACIJA I SEGMENTACIJA {#mrežna-izolacija-i-segmentacija}

Mrežna izolacija i segmentacija pomažu u ograničavanju potencijalnih napada odvajanjem hipervizor managementa, skladišnog i guest saobraćaja u odvojene mreže ili VLAN-ove \[9\]. Ograničavanjem komunikacije između virtualnih mašina, hipervizora i eksternih mreža, organizacije mogu sprečiti neovlašćen pristup, ograničiti širenje malvera i smanjiti posledice kompromitovanih radnih opterećenja \[7\], \[8\]. Dodatno, primena strogih pravila firewall-a, politika virtuelnih mreža i tehnika micro-segmentation osigurava da samo neophodan saobraćaj bude dozvoljen, efikasno smanjujući izloženost mrežnim pretnjama \[9\].

## ŠIFROVANJE I SIGURNO SKLADIŠTENJE {#šifrovanje-i-sigurno-skladištenje}

Šifrovanje i sigurno skladištenje štite osetljive podatke kako u mirovanju (at rest), tako i u prenosu (in transit) unutar virtualizovanih okruženja \[9\]. Hipervizori i guest VM treba da koriste jake šifrovalne protokole za disk particije, VM snapshot-ove i backup-ove kako bi se sprečilo curenje podataka u slučaju kompromitacije \[7\], \[8\]. Dodatno, šifrovanje komunikacije između management interfejsa, API-ja i mrežnog skladišta osigurava poverljivost i integritet \[9\]. Pravilna praksa upravljanja ključevima, uključujući rotaciju, kontrolu pristupa i sigurno skladištenje kriptografskih ključeva, kritična je za održavanje efikasnosti šifrovanja kroz celi virtualization stack \[8\].

## NISKONIVOJSKI MEHANIZMI OJAČAVANJA {#niskonivojski-mehanizmi-ojačavanja}

Bezbednost hipervizora može se značajno ojačati kroz niskonivojske tehnike ojačavanja koje štite kernel i memoriju od eksploatacije \[9\]. Kernel Address Space Layout Randomization (KASLR) nasumično raspoređuje memorijske lokacije kritičnih kernel struktura, otežavajući napadačima predviđanje adresa i izvođenje ciljanih napada \[7\]. Data Execution Prevention (DEP) označava memorijske oblasti kao neizvršne, sprečavajući izvršavanje malicioznog koda u zonama namenjenim samo za skladištenje podataka \[8\]. Stack canaries detektuju i sprečavaju napade buffer overflow tako što umeću poznate vrednosti koje izazivaju alarm ako se prepišu \[7\]. Dodatno, mehanizmi za proveru integriteta hipervizora i sprovođenje kontrole toka izvršavanja (control-flow enforcement) prate neovlašćene izmene koda ili struktura podataka, pomažući u detekciji i blokiranju pokušaja eskalacije privilegija ili injekcije koda \[9\]. Kombinovanjem ovih niskonivojskih kontrola stvara se čvrsta osnova koja dopunjuje višeslojne bezbednosne mere i značajno smanjuje rizik od kompromitacije hipervizora \[8\].

# ZAKLJUČAK {#zaključak}

Bezbednost hipervizor-a predstavlja kritičnu komponentu modernih virtualizacionih i cloud okruženja, jer ranjivosti u ovom sloju mogu ugroziti poverljivost, integritet i dostupnost kako host sistema, tako i guest VM. Kao što je diskutovano, VM escapes, napadi zasnovani na speculative execution, pogrešne konfiguracije, napadi na snapshot-ove i nepravilne mrežne ili skladišne prakse predstavljaju ozbiljne rizike, naročito u multi-tenant cloud infrastrukturnim okruženjima. Ove pretnje eksploatišu slabosti na više nivoa, uključujući oštećenje memorije, propuste u emulaciji uređaja, rukovanje hypercall-ovima, DMA i IOMMU pogrešne konfiguracije, kao i nesigurne management ili skladišne prakse. Ako se ne saniraju, ovakve ranjivosti mogu omogućiti napadačima da zaobiđu izolacione granice, eskaliraju privilegije, izvuku osetljive podatke ili kompromituju više VM simultano.

Upravljanje ovim rizicima zahteva višeslojni pristup. Redovno patch-ovanje i pravovremena ažuriranja hipervizora i guest sistema smanjuju verovatnoću eksploatacije poznatih propusta. Smanjenje attack surface, primena jakih kontrola pristupa, izolacija mreže i skladišta, kao i implementacija šifrovanja za podatke u mirovanju i u prenosu dodatno jačaju odbranu. Niskonivojski mehanizmi ojačavanja kao što su KASLR, DEP, stack canaries i verifikacija integriteta pružaju robustnu zaštitu od napada zasnovanih na memoriji i injekciji koda. Kombinacija ovih strategija stvara preklapajuće bezbednosne granice koje sprečavaju napadače da iskoriste jedan propust za kompromitaciju okruženja.

Operativne prakse su podjednako važne. Pogrešne konfiguracije u management plane-u, IOMMU-u, virtuelnim mrežama ili politikama snapshot-ovanja mogu podrivati čak i najbezbednije hipervizor-e, naglašavajući potrebu za striktim upravljanjem konfiguracijom, kontinuiranim nadzorom i revizijom. Dodatno, edukacija administratora i primena principa najmanjih privilegija osiguravaju da pristup kritičnim resursima bude kontrolisan i praćen.

Zaključno, osiguranje hipervizor-a zahteva sveobuhvatan pristup koji kombinuje tehničke, operativne i proceduralne mere zaštite. Integracijom proaktivnih odbrambenih mera sa kontinuiranom budnošću, organizacije mogu očuvati izolacione garancije virtualizacije, zaštititi osetljive podatke zakupaca i smanjiti ukupnu attack surface. Kako cloud i virtualizovana okruženja nastavljaju da rastu, značaj bezbednosti hipervizora će samo rasti, čineći sveobuhvatne strategije mitigacije ključnim za sigurnu i otpornu infrastrukturu.

# GLOSSARY {#glossary}

**Advanced Persistent Threat (APT);** Sofisticirana, dugotrajna i ciljana kampanja napada u kojoj napadač nastoji da ostane neotkriven i zadrži trajni pristup sistemu.

**API (Application Programming Interface);** Definisani skup funkcija i protokola koji omogućava komunikaciju između softverskih komponenti, uključujući management interfejse hipervizora.

**ATAPI (Advanced Technology Attachment Packet Interface);** Protokol za komunikaciju sa optičkim i sličnim uređajima, čija emulacija u hipervizorima može predstavljati attack surface.

**Attack surface (Površina napada);** Skup svih interfejsa, komponenti i tačaka interakcije koje napadač može potencijalno iskoristiti za kompromitaciju sistema.

**Base Address Registers (BARs);** PCI registri koji definišu gde se memorijski ili I/O opsezi uređaja mapiraju u adresni prostor, kritični za bezbednu MMIO konfiguraciju.

**CPU Scheduling;** Proces kojim hipervizor odlučuje kada i koliko procesorskog vremena dobija svaka virtualna mašina.

**CPU Virtualization;** Mehanizmi koji omogućavaju deljenje fizičkog procesora između više VM uz očuvanje izolacije i pravične raspodele resursa.

**DEP (Data Execution Prevention);** Mehanizam koji sprečava izvršavanje koda iz memorijskih oblasti namenjenih samo za podatke.

**Device Emulation (Emulacija uređaja);** Softverska simulacija hardverskih uređaja koja omogućava guest VM pristup I/O resursima bez direktnog hardverskog pristupa.

**DMA (Direct Memory Access);** Mehanizam koji omogućava uređajima da direktno čitaju ili pišu memoriju bez intervencije CPU.

**Extended Page Table (EPT) / Nested Page Table (NPT);** Hardverski potpomognut mehanizam za dvoslojnu translaciju memorije u virtualizaciji, koji mapira guest fizičke adrese na host fizičke adrese.

**Full Virtualization (Puna virtualizacija);** Model u kojem hipervizor u potpunosti emulira hardver, omogućavajući pokretanje neizmenjenih guest operativnih sistema.

**Guest VM (Gostujuća virtualna mašina);** Virtualna mašina koja se izvršava unutar hipervizora i koristi virtuelizovane resurse umesto direktnog pristupa hardveru.

**Hipervizor (Hypervisor);** Softverski ili firmverski sloj koji upravlja fizičkim hardverom i obezbeđuje izolaciju, izvršavanje i upravljanje virtualnim mašinama.

**Host sistem;** Fizički računar i osnovni softverski sloj na kojem se izvršava hipervizor i sve pripadajuće virtualne mašine.

**Interrupt Remapping;** Bezbednosni mehanizam koji obezbeđuje da hardverski prekidi budu pravilno rutirani isključivo ka odgovarajućoj VM.

**IOMMU (Input-Output Memory Management Unit);** Hardverska komponenta koja kontroliše i ograničava DMA pristup memoriji radi sprečavanja neovlašćenog pristupa.

**Jump-Oriented Programming (JOP);** Varijanta ROP napada koja koristi indirektne jump instrukcije umesto return, omogućavajući preciznu kontrolu toka izvršavanja čak i kada su ret instrukcije zaštićene ili ograničene.

**KASLR (Kernel Address Space Layout Randomization);** Bezbednosna tehnika koja nasumično raspoređuje kernel strukture u memoriji radi otežavanja eksploatacije.

**Least Privilege Principle (Princip najmanjih privilegija);** Bezbednosni princip prema kojem korisnici i procesi imaju samo ona prava koja su im neophodna za rad.

**Management Plane;** Upravljački sloj hipervizora zadužen za kreiranje, konfiguraciju, migraciju i nadzor virtualnih mašina.

**Memory Virtualization;** Tehnike koje omogućavaju izolovano i kontrolisano korišćenje fizičke memorije od strane više VM.

**MMU (Memory Management Unit);** Hardverska komponenta procesora zadužena za translaciju virtuelnih u fizičke memorijske adrese i sprovođenje memorijskih dozvola.

**Multi-tenant okruženje;** Virtualizovano okruženje u kojem više nepouzdanih korisnika ili organizacija deli istu fizičku infrastrukturu.

**Page Table (Tabela stranica);** Struktura podataka koja mapira virtuelne adrese na fizičke memorijske lokacije.

**Paravirtualization (Paravirtualizacija);** Pristup virtualizaciji u kojem je guest OS svestan hipervizora i direktno komunicira s njim radi boljih performansi.

**PCI (Peripheral Component Interconnect);** Standard za povezivanje hardverskih uređaja sa sistemom, često virtualizovan ili prosleđen (passthrough) guest VM-ovima.

**Privilege Escalation (Eskalacija privilegija);** Proces u kojem napadač stiče viši nivo privilegija nego što mu je prvobitno dodeljen.

**RBAC (Role-Based Access Control);** Model kontrole pristupa u kojem se privilegije dodeljuju na osnovu uloga korisnika, a ne pojedinačnih identiteta.

**Return-Oriented Programming (ROP);** Eksploataciona tehnika u kojoj napadač ne ubrizgava novi kod, već kombinuje postojeće sekvence instrukcija („gadgets“) koje se završavaju return instrukcijama, kako bi izvršio proizvoljnu logiku i zaobišao zaštite poput DEP-a.

**Side-channel napad;** Napad koji izvlači osetljive informacije analizom sporednih efekata izvršavanja, poput vremena, potrošnje energije ili keš stanja.

**Single Point of Failure (Jedinstvena tačka otkaza);** Komponenta sistema čiji kvar ili kompromitacija može dovesti do potpunog pada ili preuzimanja kontrole nad celim sistemom.

**Snapshot Attack;** Napad zasnovan na neovlašćenom pristupu, krađi ili vraćanju snapshot-a radi ekstrakcije podataka ili ponovne aktivacije ranjivosti.

**Snapshot**; Konzistentna kopija stanja virtualne mašine u određenom trenutku, uključujući memoriju, registre i disk stanje.

**Speculative Execution;** Optimizaciona CPU tehnika u kojoj se instrukcije izvršavaju unapred na osnovu predviđanja grananja.

**TLB (Translation Lookaside Buffer);** Keš mehanizam u procesoru koji ubrzava translaciju virtuelnih u fizičke adrese.

**TLS (Transport Layer Security);** Kriptografski protokol koji obezbeđuje poverljivost i integritet komunikacije preko mreže, često korišćen za zaštitu management API-ja.

**Transient Execution Attack;** Napad koji zloupotrebljava spekulativno izvršavanje kako bi privremeno zaobišao kontrole pristupa i procureo podatke.

**Two-level Paging;** Mehanizam translacije adresa koji uključuje i guest i host page tables kako bi se obezbedila memorijska izolacija.

**Type 1 hipervizor (Bare-metal hypervisor);** Hipervizor koji se izvršava direktno na fizičkom hardveru bez posredstva host operativnog sistema, pružajući snažniju izolaciju i bolje performanse.

**Type 2 hipervizor (Hosted hypervisor);** Hipervizor koji se izvršava povrh postojećeg operativnog sistema i oslanja se na njegove servise za upravljanje resursima.

**Virtualizacija;** Tehnika koja omogućava istovremeno pokretanje više izolovanih operativnih sistema (virtualnih mašina) na jednom fizičkom računaru korišćenjem hipervizora.

**Virtuelni TLB (Virtual Translation Lookaside Buffer);** TLB kontekst koji se odnosi na virtualnu mašinu i kešira translacije adresa specifične za guest, uz mehanizme izolacije između VM.

**VM (Virtual Machine);** Izolovano virtuelno izvršno okruženje koje emulira kompletan računar, uključujući CPU, memoriju, skladište i uređaje, a kojim upravlja hipervizor.

**VM Escape;** Bezbednosna eksploatacija u kojoj napadač uspeva da izađe iz granica virtualne mašine i dobije pristup hipervizoru ili host sistemu.

**VMCB (Virtual Machine Control Block);** AMD-V ekvivalent VMCS-a, koji sadrži podatke o izvršavanju i kontroli guest VM-a.

**VMCS (Virtual Machine Control Structure);** Intel VT-x kontrolna struktura koju koristi hipervizor za upravljanje stanjem virtualne mašine, uključujući registre, privilegije i VMExit događaje.

# REFERENCE {#reference}

\[1\] Z. Aalam, V. Kumar, and S. Gour, “A review paper on hipervizor and Virtual Machine Security,” J. Phys.: Conf. Ser., vol. 1950, no. 1, p. 012027, 2021\.

\[2\] S. J. J. Bigelow and B. Kirsch, “What’s the difference between type 1 vs. type 2 hipervizor?” TechTarget, Mar. 7, 2024\. \[Online\]. Available: [https://www.techtarget.com/searchitoperations/tip/Whats-the-difference-between-Type-1-vs-Type-2-hipervizor](https://www.techtarget.com/searchitoperations/tip/Whats-the-difference-between-Type-1-vs-Type-2-hypervisor)

\[3\] K. A. Scarfone, M. P. Souppaya, and P. Hoffman, Guide to Security for Full Virtualization Technologies, NIST Special Publication 800-125, 2011\.

\[4\] K. Adams and O. Agesen, “A comparison of software and hardware techniques for x86 virtualization,” ACM SIGOPS Oper. Syst. Rev., vol. 40, no. 5, pp. 2–13, 2006\.

\[5\] Y. Zhang, A. Juels, M. K. Reiter, and T. Ristenpart, “Cross-VM side channels and their use to extract private keys,” in Proc. ACM Conf. Comput. Commun. Secur., 2012, pp. 305–316.

\[6\] C. Inc., “vSphere Virtual Machine Administration Guide,” Oct. 23, 2025\. \[Online\]. Available: [https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/7-0/vsphere-virtual-machine-administration-guide-7-0.html](https://techdocs.broadcom.com/us/en/vmware-cis/vsphere/vsphere/7-0/vsphere-virtual-machine-administration-guide-7-0.html)

\[7\] A. A. A. Ali, “Virtual Machine Escapes,” 2013\. \[Online\]. Available: [https://www.researchgate.net/publication/255791810\_Virtual\_Machine\_Escapes](https://www.researchgate.net/publication/255791810_Virtual_Machine_Escapes)

\[8\] B. O. Sane et al., “A review of virtualization, hipervizor and VM allocation security threats, vulnerabilities and countermeasures,” J. Cloud Comput., vol. 13, no. 1, pp. 1–22, 2024\.

\[9\] National Institute of Standards and Technology, \*Security Recommendations for Hipervizor Platforms (SP 800-125A Rev. 1)\*, 2024\.

\[10\] G. Pan et al., “Breaking Isolation: A New Perspective on Hipervizor Exploitation via Cross-Domain Attacks,” arXiv, 2025, arXiv:2512.04260.

\[11\] W. Fan and W. Huang, “Elevated Penetration Attack Models of Virtual Machine Escape Based on FSM,” EAI Endorsed Trans. Secur. Saf., vol. 8, no. 26, pp. 1–9, 2021\.

\[12\] F. Hetzelt et al., “VIA: Analyzing Device Interfaces of Protected Virtual Machines,” in Proc. ACM SIGSAC Conf. Comput. Commun. Secur., 2021, pp. 246–262.

\[13\] M. Morbitzer et al., “SEVerity: Code Injection Attacks against Encrypted Virtual Machines,” arXiv, 2021, arXiv:2105.13824.

\[14\] “CVE-2025-2509,” MITRE CVE, 2025\. \[Online\].  
Available: [https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-2509](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2025-2509)

\[15\] “CVE-2015-5154,” MITRE CVE, 2015\. \[Online\].   
Available: [https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2015-5154](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2015-5154)

\[16\] “CVE-2024-40923,” MITRE CVE, 2024\. \[Online\].   
Available: [https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2024-40923](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2024-40923)

\[17\] “CVE-2019-14821,” MITRE CVE, 2019\. \[Online\].   
Available: [https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2019-14821](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2019-14821)

\[18\] G. J. Popek and R. P. Goldberg, “Formal requirements for virtualizable third generation architectures,” Commun. ACM, vol. 17, no. 7, pp. 412–421, 1974\.

\[19\] J. E. Smith and R. Nair, Virtual Machines: Versatile Platforms for Systems and Processes. Morgan Kaufmann, 2005\.

\[20\] “CVE-2010-2653,” MITRE CVE, 2010\. \[Online\].   
Available: [https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2010-2653](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2010-2653)

\[21\] “CVE-2015-4856,” MITRE CVE, 2015\. \[Online\].   
Available: [https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2015-4856](https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2015-4856)

\[22\] P. Kocher et al., “Spectre Attacks: Exploiting Speculative Execution,” in IEEE Symp. Secur. Priv., 2019\.

\[23\] M. Lipp et al., “Meltdown: Reading Kernel Memory from User Space,” in USENIX Secur. Symp., 2018\.

\[24\] C. Canella et al., “A Systematic Evaluation of Transient Execution Attacks and Defenses,” in USENIX Secur. Symp., 2019, pp. 249–266.

\[25\] Y. Yarom and K. Falkner, “Flush+Reload: A High Resolution, Low Noise, L3 Cache Side-Channel Attack,” in USENIX Secur. Symp., 2014\.

\[26\] D. Gruss et al., “Another Flip in the Wall of Rowhammer Defenses,” in IEEE Symp. Secur. Priv., 2018\.

\[27\] M. Schwarz et al., “Speculative Execution Attacks on Systems with Hardware-enforced Privilege Separation,” in ACM Conf. Comput. Commun. Secur., 2018\.

\[28\] “CVE-2021-21972,” MITRE CVE, 2021\. \[Online\].   
Available: https://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2021-21972

\[29\] OpenStack Foundation, OpenStack Security Guide. \[Online\].   
Available: [https://docs.openstack.org/security-guide/](https://docs.openstack.org/security-guide/)

\[30\] F. Garcia et al., “Hey, My Malware Knows Physics\! Attacking VMs Using Snapshot and Restore,” in IEEE Symp. Secur. Priv., 2020\.

\[31\] B. D. Payne et al., “Lares: An Architecture for Secure Active Monitoring Using Virtualization,” in IEEE Symp. Secur. Priv., 2008\.

\[32\] A. Behl and K. Behl, Cyberwar: The Next Threat to National Security and What to Do About It. Oxford University Press, 2017\.

\[33\] F. Zhang et al., “CloudVisor: Retrofitting Protection of Virtual Machines in Multi-Tenant Cloud with Nested Virtualization,” in ACM Symp. Oper. Syst. Princ., 2011\.

