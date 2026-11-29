=== Vasaskrímsli ===
Contributors: sverrirs
Requires at least: 6.5
Tested up to: 7.1
Requires PHP: 8.1
Stable tag: 1.6.7
License: MIT

Gagnvirkir hlutar vasaskrimsli.is.

== Description ==

* Orðsifjafræði: blokk með leitanlegri töflu yfir uppruna nafna, ritill í stjórnborði (Orðsifjar) og CSV útflutningur/innflutningur.

== Changelog ==

= 1.6.7 =
* Öll nöfn eru endanleg: „í vinnslu“ og „óstaðfest“ fara af kynslóðum 3 til 9, og 7 Þýðingar og 39 Lýsingar eru leiðréttar eftir lokalistanum. Texta sem þú hefur breytt sjálf(ur) er ekki breytt.

= 1.6.6 =
* Forsíða Auðlesið 27-X er nú eftir endanlegri kápu.

= 1.6.5 =
* Niðurhal: hver ZIP-skrá í möppunni namsefnispakkar fær stuttan niðurhalshlekk, t.d. vasaskrimsli.is/s/1, sem telur niðurhalið og sendir svo skrána. Leitarvélar, þú sjálf(ur) innskráð(ur) og sami gestur aftur innan 30 mínútna eru ekki talin. Ekkert er geymt um gestina.
* Ný síða í stjórnborðinu, Niðurhal: hlekkur hverrar skrár, niðurhal í dag, síðustu 7 og 30 daga og alls, súlurit og CSV. Stutt yfirlit á forsíðu stjórnborðsins.
* Ný blokk, Námsefni: Niðurhalsteljari: sést ekki, en telur smelli fólks á hlekkina á síðunni.
* Ný blokk, Námsefni: Fjöldi niðurhala: sýnir fjölda niðurhala einnar skráar sem venjulegan texta. Inni í setningu: [nidurhal skra="1"].

= 1.6.4 =
* Bókaskoðarinn: nýjar forsíður allra Auðlesið-bóka, skornar við rétta brún. Forsíður og sýnishorn Orðsifjaskrár Vasaskrímslanna eru líka skorin rétt; áður lentu 6 mm af kilinum á forsíðunni.

= 1.6.3 =
* Gagnaútgáfa 11: stórt V í Vasaskrímsli og Vasabolti (#151, 493, 542, 590, 591, 638, 679) og Þýðing #135 Rafbúa lagfærð.
* Bókaskoðarinn: lokaforsíður allra bóka. Forsíður og sýnishorn Stóru Vasaskrímslabókanna koma úr prentskránum og forsíður Auðlesið eru nýjar.
* Orðsifjaskrá Vasaskrímslanna sýnir tíu síður úr hverju bindi.
* Stök bók eða spjald sýnir blaðsíðufjölda, brot og ISBN við hlið myndanna; pakkar sýna hverja bók í samanbrjótanlegum hluta eins og áður.
* Pöntunarformið fylgir með en er ekki virkt enn.

= 1.6.2 =
* Bókablokkirnar heita nú „Verslun: …“ svo auðvelt er að finna þær. Veggspjöld og smáspjöld eru hvort í sinni blokk; settu þær tvær í stað blokkarinnar „Veggspjöld og smáspjöld“ ef hún er komin á síðu.
* Stillingar á hverri blokk: jöfnun til vinstri, á miðju eða til hægri, láréttar raðir eða lóðréttur listi, bil á milli og stærð mynda og texta (lítil, miðlungs, stór).
* Staðan beygist eftir því sem er til sölu: bók er „Fáanleg“, bækur í pakka „Fáanlegar“ og bindi, hefti og spjöld „Fáanlegt“.
* Bókaskoðarinn: síðurnar sem sýndar eru eru ekki þær sömu í öllum bókum og síður með texta einum eru sjaldnar valdar. Nánari upplýsingar um bókina eru í samanbrjótanlegum hluta undir myndunum, og örvarnar fletta í gegnum allar bækur pakkans.

= 1.6.1 =
* Bókalistar: ein blokk fyrir hvern flokk, með bókalistanum og síu (allar, fáanlegar, væntanlegar) og engu öðru. Fyrirsagnir og texta um bækurnar skrifar þú sjálf(ur) á síðuna. Blokkin „Verslun: allar bækur“ og leitarreiturinn eru tekin út; settu blokkir flokkanna í stað Verslunarblokkarinnar ef hún er komin á síðu.
* Lestrarbækurnar eru sýndar í pökkum, tíu bækur í hverjum, og Auðlesið í þremur pökkum (A til H, I til R og S til Ö). Pakkinn sýnir hvaða bækur eru í honum og hverja bók fyrir sig.
* Hver bók sýnir forsíðu og þrjár síður. Orðsifjaskrá Vasaskrímslanna er fremst.

= 1.6.0 =
* Ný blokk, Verslun: allar bækur og spjöld á einni síðu, fyrir Verslunarsíðuna. Auk þess ein blokk fyrir hvern flokk: Vasaskrímslabækurnar, Lestrarbækurnar, Auðlesið, Orðsifjaskrá Vasaskrímslanna, Verkefnahefti, og Veggspjöld og smáspjöld.
* Hver flokkur sýnir lýsingu, síu (allar, fáanlegar, væntanlegar), leit eftir bók eða skrímsli og forsíður bókanna. Smellur á forsíðu opnar bókina: forsíðu og sýnishorn af síðum, blaðsíðufjölda, brot og ISBN, og kaupahnapp vefverslunar Háskólaprents þar sem bókin er fáanleg.
* Verð kemur úr vefversluninni og er uppfært á sex klukkustunda fresti.

= 1.5.10 =
* Gagnaútgáfa 10: fornöfn og lýsingarorð fylgja nú kyni nafnsins (t.d. „Það“ um Kameldljón). Lýsingu 188 skrímsla og Þýðingu 35 skrímsla breytt, og Upprunaorð #233 Grafíkju² lagfærð. Engin nöfn breytast. Aðeins skipt um texta sem er enn eins og hann var birtur; texti sem hefur verið breytt í stjórnborðinu er látinn vera og kemur fram í tilkynningunni. Afrit er tekið fyrst.
* Formheiti: Skjöldungur sverðsstaða, Fiskívaf lafandi form, Hringla óbundin og Eilífur Ginnormur.

= 1.5.9 =
* Safnið mitt: nýr hnappur, Bókamerki, sækir PDF skjal með bókamerkjum til að prenta og klippa. Fimm bókamerki á hverri A4 síðu, 52 × 190 mm, með mynd efst, númeri, nafninu niður eftir bókamerkinu og mynstri eftir tegund skrímslisins. Form nota eigin tegundir.
* PDF-kort: myndir skrímsla eru nú miðjaðar eftir miðju skrímslisins sjálfs, eins og í bókunum, en ekki eftir miðju myndskrárinnar. Það á líka við um þróunarmyndirnar.

= 1.5.8 =
* Form frá Hisúí-svæðinu heita nú „… Hisúí“ (eins og í Lestrarbók 8) í stað „… Hisui“, t.d. „Blysrakki Hisúí“. 16 form.

= 1.5.7 =
* Gagnaútgáfa 9: Þýðingar 228 skrímsla lagaðar, þar af 21 í 1. og 2. kynslóð. Tilvísanir í ensk heiti eru teknar út (t.d. #28 „Djúpt sár“ í stað „Djúpt sár (vísar í Slash)“). Aðeins skipt um texta sem er enn eins og hann var birtur; texti sem hefur verið breytt í stjórnborðinu er látinn vera og kemur fram í tilkynningunni. Afrit er tekið fyrst.

= 1.5.6 =
* Skrímslaskrá: hnappar efst sýna öll skrímsli, aðeins Mega-form (93) eða aðeins Gígamax-form (34, Eilífur Ginnormur meðtalinn). Í Mega- og Gígamax-sýn er hvert form sinn reitur og smellur bætir einmitt því formi í safnið.
* Gígamax-form bætast við aukaform skrímslanna, með myndum og íslenskum heitum („Gígamax Bálormur“).
* Skrímslaskrá: heiti kynslóðarinnar sem er á skjánum helst efst á meðan skrunað er.

= 1.5.5 =
* #964 Hafkappi sýnir hetjuformið sem aðalmynd, því núllformið er teiknað eins og #963 Hnísill; núllformið er nú aukaformið („Hafkappi núllform“).
* Tímaflækingar: merkið er klofið, „Tímaflækingur“ á gulu og síðan skáskorið „Fortíð“ (ryðbrúnt) eða „Framtíð“ (fjólublátt).
* Gagnaútgáfa 8: nýjar Þýðingar fyrir 319 skrímsli, þar af 167 í 1. og 2. kynslóð, skrifaðar til að kenna meira um orðin (t.d. #32 Náldur sem áður vísaði bara í #29). Aðeins skipt um texta sem er enn eins og hann var birtur; texti sem hefur verið breytt í stjórnborðinu er látinn vera og kemur fram í tilkynningunni. Afrit er tekið fyrst.

= 1.5.4 =
* Tímaflækingar: merkið segir nú hvort skrímslið er úr fortíðinni eða framtíðinni („Tímaflækingur · Fortíð“ eða „Tímaflækingur · Framtíð“), 11 í hvorum hópi. Leit að „Fortíð“ eða „Framtíð“ finnur hvorn hóp og leit að „Tímaflækingur“ finnur alla 22.

= 1.5.3 =
* Skrímslaskrá: „+N form“ stendur sem látlaus texti neðst í hægra horni spjaldsins, svo það skyggir ekki lengur á myndina.

= 1.5.2 =
* PDF-kort: Fjölskylda stendur í eigin línu fyrir neðan „Vissir þú?“ boxið en ekki inni í því.
* Safnið mitt: Hreinsa spyr „Ertu viss?“ áður en safnið er hreinsað.

= 1.5.1 =
* Fjölskylda: hvert skrímsli sem þróast sýnir nú alla fjölskylduna í Þýðingu, í töflunni, sprettiglugganum og á PDF-kortinu. Línan er búin til úr þróunargögnunum og kemur í stað skrifaðra lína sem vantaði í eða voru með rangt númer.
* Safnið mitt: minni hnappar hlið við hlið, með niðurhals- og ruslatunnutákni. Hreinsa er rauður og spyr fyrst; annar smellur á meðan stikan rennur út hreinsar safnið.

= 1.5.0 =
* Orðsifjafræði: taflan hefur nú þrjá dálka, Nafn, Þýðing og Lýsing. Upprunaorð og enska nafnið (smátt, grátt, með tengli) standa undir nafninu.
* Nýr reitur, Lýsing: hvernig skrímslið lítur út og hvað það gerir, svo nafnið skiljist. Hann er í stjórnborðinu, í CSV út- og innflutningi og í útgáfusögu.
* Gagnaútgáfa 7 setur Lýsingu á öll 1028 skrímslin, aðeins þar sem reiturinn er tómur, og breytir #496 í Vaflanga. Afrit er tekið fyrst og texti sem þú hefur skrifað sjálf(ur) helst óbreyttur.
* Sprettigluggi og PDF-kort: nafn skrímslisins sjálfs er feitletrað í Fjölskyldu-línunni.

= 1.4.6 =
* Sprettiglugginn heldur spjöldunum kyrrum þegar smellt er á form: stóra spjaldið er alltaf skrímslið sjálft og formin í sömu röð. Spjöld í safninu eru merkt „✓ Í safninu“ og það sem síðasti smellur bætti við fær þykkari ramma og „✓ Bætt í safnið“.

= 1.4.5 =
* Safnið mitt: hver smellur á skrímsli bætir næsta formi þess við safnið, svo hægt er að eiga mörg form sama skrímslis. Smellir taka ekkert úr safninu; það gerir × í safnspjaldinu.
* Sprettiglugginn sýnir formið sem var valið sem stóra spjaldið, merkt „Í safninu“, og hak á hinum formunum sem eru þegar í safninu.
* Safnið rúmar nú allt að 50 spjöld.

= 1.4.4 =
* Safnið mitt: smellir aftur á skrímsli velja önnur form þess eitt af öðru (t.d. Þrumumús, Þrumumús Alóla, Mega Þrumumús X) og síðasti smellurinn tekur það úr safninu. Spjaldið, listinn og PDF-kortið sýna valið form.

= 1.4.3 =
* Formspjöld sýna ekki lengur upprunaorð og þýðingu aftur, aðeins mynd og nafn formsins. Nöfn formanna koma nú úr vasaskrimsli-dict.

= 1.4.2 =
* Form skrímsla bera nú íslensk nöfn eins og í bókunum (t.d. Rottóttur Alóla, Funhundur Hisui, Mega Bálormur X) og hvert formspjald sýnir upprunaorð og þýðingu skrímslisins.
* Orðsifjafræði: mynd, númer og nafn eru nú saman í fyrsta dálki töflunnar, með stærri mynd.

= 1.4.1 =
* Öll form skrímslis sjást nú í einu, hvert á sínu spjaldi með stórri mynd, við hlið sprettgluggans (á síma tvö í röð undir honum).

= 1.4.0 =
* Skrímslaskrá: safnið mitt. Smelltu á allt að 20 skrímsli til að safna þeim (smelltu aftur til að taka úr safninu). Safnið er í spjaldi vinstra megin sem rennur út þegar músin fer yfir það, og er geymt í vafranum.
* Safnið má sækja sem PDF skjal: eitt A6 spjald á hverri síðu, með mynd, nafni, númeri, upprunaorðum, Þýðingu, fróðleik („Vissir þú?“) og þróun með myndum og númerum, á litaskala eftir tegund skrímslisins.
* Skrímsli með sérstök form eða svæðisbundin form (t.d. Alóla, Galar, Hisui, Paldea og Mega) eru merkt í myndayfirlitinu, og sérstakt spjald sýnir öll formin þegar músin fer yfir skrímslið.

= 1.3.0 =
* #875 heitir nú Klakagæs (áður Klakageir), með nýjum upprunaorðum og Þýðingu: geirfuglinn var ekki mörgæs. Aðeins skipt um texta sem er enn eins og fyrri útgáfa skrifaði hann; texti sem hefur verið breytt í stjórnborðinu er látinn vera og kemur fram í tilkynningunni.

= 1.2.0 =
* #752 heitir nú Kafekkja (áður Kafló), með nýjum upprunaorðum og Þýðingu; Þýðing #751 Bóluló uppfærð. Aðeins skipt um texta sem er enn eins og fyrri útgáfa skrifaði hann; texti sem hefur verið breytt í stjórnborðinu er látinn vera og kemur fram í tilkynningunni.
* Tímaflækingar: þversagnarskrímslin (#984 til 995, 1005 til 1010 og 1020 til 1023) eru merkt í Orðsifjafræði-töflunni, Skrímslaskrá og sprettglugganum, og finnast með leit að „Tímaflækingur“.

= 1.1.0 =
* Nýjar Þýðingar fyrir 661 skrímsli í kynslóðum 3 til 9: íslenskur orðsifjauppruni og skemmtilegar staðreyndir. Aðeins skipt um texta sem er enn eins og útgáfa 0.3.0 skrifaði hann; texti sem hefur verið breytt í stjórnborðinu er látinn vera og kemur fram í tilkynningunni.
* Afrit er tekið fyrir uppfærsluna og hver breytt færsla fær útgáfu í sögunni.

= 1.0.0 =
* Fyrsta fullbúna útgáfa. Sömu gögn og í 0.3.0 (nýjustu samþykktu nöfnin úr lokalistanum).

= 0.3.0 =
* Nöfn 2026: íslensk nöfn, upprunaorð og þýðingar fyrir 639 skrímsli í kynslóðum 4 til 9 sett inn þar sem enn stóð „–“. Texti sem hefur verið skrifaður í stjórnborðinu er aldrei yfirskrifaður.
* 22 breytt nöfn í 3. kynslóð og Grafíkja² (#233, 2. kynslóð, áður Grafíkja2): aðeins skipt um nafn ef það er enn óbreytt frá útgáfu; annars er færslunni sleppt og það kemur fram í tilkynningunni.
* Kynslóðir 3 til 9 merktar „í vinnslu“ (skýring þar sem engin var, og „(í vinnslu)“ í fyrirsögn 3. kynslóðar).
* Afrit er tekið fyrir uppfærsluna og hver breytt færsla fær útgáfu í sögunni.
* Ný blokk: Skrímslaskrá, myndayfirlit með númeri og nafni, og sprettglugga með færslunni.

= 0.2.1 =
* Smámyndir með gegnsæjum bakgrunni (áður hvítur).
* Stærri mynd birtist þegar músin er yfir smámynd, eða við að smella á hana.

= 0.2.0 =
* Kynslóðir 4 til 9: allar færslur úr landsskrá (númer og enskt heiti með tengli) bætast við.
* Smámynd af hverju skrímsli lengst til vinstri, hýst á eigin vef.
* Skil í Upprunaorð samræmd í langstrik (—), líka við vistun og innflutning.

= 0.1.1 =
* Taflan lítur út eins og upprunalega taflan: rammar, bil og jöfnun dálka.

= 0.1.0 =
* Fyrsta útgáfa: Orðsifjafræði.
