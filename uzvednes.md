# Uzvedņu veidnes

Aizstāj laukus `<...>` ar savu kodu vai prasību. Katrai veidnei sāc jaunu čatu.
MI atbildi vienmēr pārbaudi, izpildot kodu vai testus.

## 1. Koda skaidrošana trīs līmeņos

**Kad lietot:** jāsaprot svešs kods, pirms to maina.

```text
Paskaidro šo <programmēšanas valoda> kodu trīs līmeņos:
1) viens teikums: ko dara visa programma;
2) katrai funkcijai: ievade, izvade, viens piemērs ar konkrētām vērtībām;
3) rindas, kuras iesācējs visdrīzāk saprastu nepareizi, un kāpēc.
NEMAINI kodu.

Kods:
<ielīmēt kodu>
```

Otrā uzvedne tajā pašā čatā:

```text
Šie ir <sistēmas nosaukums> noteikumi. Kuras funkcijas tos neizpilda?
Katram gadījumam dod: noteikuma numuru, konkrētu ievadi,
ko kods atgriež un kas būtu pareizi pēc noteikuma.

Noteikumi:
<ielīmēt numurētus noteikumus>
```

**Pārbaude:** katru nosaukto gadījumu izpildi terminālī, piemēram,
`node -e "console.log(require('./<fails>.js').<funkcija>(<ievade>))"`.

## 2. Labošana pēc neveiksmīga testa

**Kad lietot:** tests neizdodas, un jāmaina tikai viena funkcija.

```text
Noteikums <numurs>: <noteikuma teksts>.
Tests neizdevās:
KĻŪDA <funkcijas izsaukums> gaidīts <gaidāmais rezultāts> ir <faktiskais rezultāts>
Funkcija:
<ielīmēt tikai šo funkciju>
Paskaidro, kāpēc rezultāts ir <faktiskais rezultāts>, un dod TIKAI izlaboto funkciju <funkcijas nosaukums>.
Nemaini nosaukumu un parametrus.
```

**Pārbaude:** ievieto funkciju tās vietā, palaid visus testus, apskati `git diff`
un katram labojumam izveido atsevišķu commit.

## 3. Jautājumi pirms algoritma

**Kad lietot:** jauna prasība ir formulēta vispārīgi, un kods vēl nav rakstīts.

```text
Esošais kods:
<ielīmēt kodu, ar kuru jaunajai funkcijai jāsader>

<Pasūtītāja> prasība: „<prasības teksts>”
NERAKSTI KODU. Vispirms uzdod līdz <skaits> jautājumiem par neskaidrajiem
nosacījumiem, kas jāprecizē pirms algoritma izstrādes.
```

Kad uz jautājumiem ir atbildēts:

```text
Atbildes: <atbildes uz jautājumiem>
Funkcija: <nosaukums un parametri>

Tagad uzraksti algoritmu vārdos (soli pa solim, bez koda) un norādi:
1) cik operāciju tas veic atkarībā no <ievades lielums>;
2) kuras esošās <faila nosaukums> funkcijas tas izmanto;
3) robežgadījumus ar gaidāmo rezultātu.
```

Kad algoritms ir pārbaudīts un apstiprināts:

```text
Uzraksti funkciju <nosaukums> pēc apstiprinātā algoritma.
Izmanto esošo <esošās funkcijas nosaukums> un saglabā parametrus (<parametri>).
Atgriez tikai <jauno funkciju un rindas, kas jāatjaunina>.
```

**Pārbaude:** salīdzini modeļa robežgadījumus ar saviem un pirms commit pārvērt tos testos.
