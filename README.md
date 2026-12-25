# Wauts

**[Pelaa selaimessa](https://ilaris7777.github.io/wauts-play/)**

Lennä luolissa, tee kallioon oikoreitti ja palaa tukikohtaan ehjänä. Käytä tietokoneella näppäimistöä ja hiirtä.

| Ohjaus | Toiminto |
|---|---|
| W | Työntö |
| A ja D | Käännä alusta |
| Vasen hiirinappi | Ammu keulatykillä |
| Hiiren rulla | Vaihda erikoisasetta |
| Oikea hiirinappi | Ammu valitulla erikoisaseella |
| Tab pohjassa | Erän tapot, kuolemat ja tehty vahinko |
| Esc | Tauko |

## Verkkopeli 2–12 pelaajalle

1. Avaa [pelisivu](https://ilaris7777.github.io/wauts-play/), valitse alus ja aseet varikolla ja avaa **Verkkopeli**. Kirjoita **Pelinimi**. Selain muistaa nimen.
2. **Luo peli** tarjoaa aluksi 12 paikkaa Kupariloukun Deathmatchiin. Valitse pelimuoto, kenttä ja paikkamäärä. Näkyvyys **Vain koodilla** pitää huoneen poissa listalta. Valitse **Julkinen**, jos haluat kaikki mukaan.
3. Kaveri voi avata **Julkiset pelit → Liity** tai syöttää kahdeksan merkin koodin kohtaan **Liity koodilla**. Kaikilla on oltava sama versio.
4. Isäntä voi lisätä botteja, vaihtaa joukkueita ja poistaa vieraan. Ottelu alkaa, kun kaikki ovat valmiina. Vapaita paikkoja voi jäädä.
5. Pidä **Tab** pohjassa nähdäksesi myös isännän ja pelaajien pingit. Isännän viive itseensä on 0 ms. Viiva tarkoittaa bottia tai puuttuvaa mittausta. **Esc** keskeyttää pelin kaikilta.

Pelaajien nimet näkyvät huoneen sisällä. Julkisessa huonelistassa näkyvät koodi, pelimuoto, kenttä, joukkueiden määrä ja pelaajamäärä.

**Yhteys** valitaan ennen huoneen luontia tai siihen liittymistä. Automaattinen tila yrittää ensiksi suoraa yhteyttä, jolloin IP-osoitteesi voi näkyä pelikaverille. **Vain välitys** ohittaa tämän yrityksen. Silloin Render välittää peliviestit. Kummassakin tilassa Render saa huonekoodin myös yksityisestä huoneesta. Isäntäkone lähettää ottelun komennot vieraille kummallakin reitillä. Välitys vaatii pelisivun tai paikallisen HTTP-palvelimen.

**Jos netti katkeaa**, jätä välilehti auki. Peli yrittää palata automaattisesti. Jos latasit sivun uudelleen, valitse saman välilehden alkuvalikosta **Verkkopeli → Palaa peliin**. Palaamiseen on kaksi minuuttia. Sama paikka ja pelitilanne palautuvat. Areenalla botti lentää sillä välin. Kaksintaistelu odottaa tauolla molempien vahvistusta.

**Isännän vaihtuessa** peli valitsee jäljellä olevista pelaajista uuden isännän. Valinnassa painavat pelitilanteen tuoreus, pieni viive ja sen tasaisuus. Vaihto voi pysäyttää lennon hetkeksi. Kenttä, pisteet ja alukset jatkavat valitun pelaajan viimeisestä vahvistetusta tilanteesta. Huonekoodi vaihtuu automaattisesti.

Jos huoneen luoja palaa katkon jälkeen, hän saa ensin aluksensa takaisin. Kun peli on ollut ajan tasalla ja yhteys vakaa vähintään viisi sekuntia, isännyys siirtyy hänelle. **Poistu huoneesta** luopuu paikasta. Kaksintaistelussa uusi isäntä voi odottaa toista pelaajaa tai valita **Jatka bottia vastaan**, jolloin paluupaikka sulkeutuu.

Automaattinen vaihto edellyttää toimivaa aulapalvelua ja vähintään yhtä toista pelaajaa, jolla on vahvistettu pelitilanne. Selain säilyttää henkilökohtaiset paluutunnisteet välilehden istuntomuistissa. Kesken ottelun pelkkä huonekoodi ei riitä paluuseen. Render käsittelee vaihtoa varten myös yhteysviivettä ja pelin etenemistä.

**Raskas asetesti** löytyy alkuvalikosta. Kupariloukun noin 34 sekunnin kokeessa 2, 4, 8 ja 12 alusta käyttävät kaikkia 25 erikoisasetta. Kokeen lopussa voit kopioida tulokset. Alkuperäinen **Suorituskykytesti** säilyy vertailua varten. Kumpikin koe toimii paikallisesti.

Tämä julkaisu sisältää selaimen käynnistyssivun ja pakatun pelin. Kolmansien osapuolten lisenssit ovat pelipaketin mukana.
