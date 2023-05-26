# Trijų gyvybių režimo testavimas
Šio testo metu bus tikrinama ar šis režimas tinkamai veikia, t.y. ar gyvybės atitinkamai mažėja po kiekvieno pilnos lentelės pripildymo. Prisipildžius visai lentelei, pirmiausia yra atimama ekrane matoma širdelės dalis (trečdalis). Širdelė – žaidėjo gyvybių indikatorius. Suklydus dar syk, jau matoma likusi tik trečdalis širdelės, kas reiškia, jog liko paskutinis bandymas. Suklydus paskutinįjį kartą, širdelė tampa juoda ir ekrane atsiranda ekranas su žinute: „Žaidimas baigtas“. Šis režimas veikia tinkamai, klaidų neatsirado, gyvybių sistema veikia tinkamai, pauzė veikia, grįžimas į meniu po pralaimėjimo taip pat veikia.

# Begalinio režimo testavimas
Atlikus šio rėžimo testą, įvertinta, kad per nustatytą laiko tarpą žaidimas tęsiasi, o pralaimėjimas negalimas (užpildžius figūrėlėmis žaidimo lauką iki pat viršaus ekranas išsivalo ir žaidimas tęsiasi).

# Standartinio režimo testavimas
Šio testo metu bus tikrinama ar programa veikia tinkamai, tai yra ar sukuriama žaidimo lenta tinkamoje vietoje, tinkamo dydžio, sukuriamos figūrėlės. Šį testą atlikome paleisdami standartinį rėžimą ir bandydami figūrėles judinti kaip turėtų judėti teoriškai, tai yra figūros neišeina iš lentos ribų. Šį testas buvo įvykdytas sėkmingai.

# Muzikos veikimo testavimas
Mūsų žaidimas yra papildytas ne viena muzika. Kiekvienas režimas turi savo atitinkamą muziką. Pagrindinis meniu taip pat turi savo atskirą muziką. Pradėjus kokį nors režimą, pagrindinė muzika išsijungia, ir yra įjungiama atitinkama režimo muzika. Visų režimų muzika veikia atitinkamai. Grįžus atgal į pagrindinį meniu, režimo muzika yra sustabdoma ir grojama pagrindinė muzika. Taip pat, žaidėjui pralaimėjus standartiniame ir begaliniame režimuose yra grojamas dar vienas garso efektas, kuris išsijungia pasibaigus jam ar grįžus atgal į pagrindinį meniu.

# Judėjimo testas
Šis testas patikrina „Tetrio“ figūrėlių elgseną. Ar kai atliekamas judėjimas figūra juda kaip tikimasi. Ar figūrai neleidžiama judėti už lentos ribų.

Paspaudus šiuos klavišus figūrėlės turi reaguoti taip:

q - figūrėlė sukasi į kairę 90 laipsnių

e - figūrėlė sukasi į dešinę 90 laipsnių

Figūrėliai esant prie pat lentos ribos, ją sukant ji neišlenda už lentos ribų.

a - figūrėlė juda į kairę

d - figūrėlė juda į dešinę

Figūrėliai pasiekus lentos ribas neleidžiama už jų išeiti.

Viskas veikia kaip ir tikėtasi.

# Žaidimo pabaigos testas
Testuojama ar žaidimas baigiasi, kai figūros pasiekia lentos viršų.

Pasiekus žaidimo viršų su "Tetrio" figūrėlemis: žaidimas baigiasi standartiniame režime, gyvybių režime prarandama viena gyvybė, begaliniame režime, kaip ir minėta žaidimo pabaiga negalima.

Viskas veikia kaip ir tikėtasi.

# Lygio progresijos testas
Šis testas patikrina ar teisingai veikia lygio atnaujinimas.

Lygis priklauso nuo išvalytų linijų skaičiaus. Jei iš valytų linijų skaičius viršija arba lygus dešimt bus pasiektas pirmas lygis. Formulė lygiui skaičiuoti: išvalytos linijos / 10 = lygis

Lygio atnaujinimas pagal išvalytų linijų skaičių veikia teisingai.

# Sunkumo lygių testai
Šis testas parodo ar žaidimas prasideda nustatytų sunkumo lygiu ir sunkumas didėja pagal išvalytų linijų skaičių.

Sunkumai ir jų sunkumo didėjimas:

Lengvas - pradinis greitis turi būti 1f. Greitis didinamas naudojant tokia formulę: pradinis greitis - (0.05f * išvalytos linijos) = dabartinis greitis.

Vidutinis - pradinis greitis turi būti 0.6f. Greitis didinamas naudojant tokia formulę: pradinis greitis - (0.05f * išvalytos linijos) = dabartinis greitis.

Sunkus - pradinis greitis turi būti 0.2f. Greitis didinamas naudojant tokia formulę: pradinis greitis - (0.05f * išvalytos linijos) = dabartinis greitis.

Greičiui neleidžiama būti mažesniam, nei 0,05f visuose režimuose.

Sunkumai veikia kaip ir tikėtasi.

# Rezultatų saugojimo testai

Ar geriausi rezultatai teisingai išsaugomi:

Rezultatai išsaugomi teisingai pagal aukščiausią surinktą taškų skaičių.

Ar rezultatai atnaujinami, kai pasiekiamas naujas rekordas:

Rezultatai yra atnaujinami pagerinus praeitą geriausią taškų skaičių ir išsaugomi.

Ar rezultatai yra saugomi tarp skirtingų žaidimo sesijų:

Rezultatai saugomi atskirai visuose sesijose. Standartiniame režime, trijų gyvybių režime ir begaliniame režime, taip pat visuose šių režimu sunkumuose: lengvame, vidutiniame ir sunkiame.

# Taškų sistemos testai

Ar taškai teisingai skaičiuojami, kai užpildoma eilutė:

Kai užpildoma eilutė taškai skaičiuojami teisingai. Užpildžius viena eilutę kiekviena karta yra pridedama po 40 taškų.

Ar taškai teisingai skaičiuojami, kai užpildomos kelios eilutės iš karto:

Užpildžius kelias eilutes iš karto taškai turi būti skaičiuojami taip:

2 eilutės - 100 taškų.

3 eilutės - 300 taškų.

4 eilutės - 1200 taškų.

Taškai atlikus testus skaičiuojami teisingai.

Be abejo neužpildžius nei vienos eilutės taškai negaunami.

# Išvada

Visi šie testai buvo atlikti, ir jų metu buvo tiriamas žaidimo funkcionalumas. Galime teigti, jog programa veikia be klaidų, kadangi jų neužtikome, bei viską ką testavome grąžino teigiamą rezultatą.