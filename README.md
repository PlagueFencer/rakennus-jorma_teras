# Rakennus Jorma Teräs

Yrityksen staattinen Jekyll-sivusto. Sivun sisältö tallennetaan GitHubiin YAML-tiedostoina, ja GitHub Actions rakentaa sivuston GitHub Pagesiin. Sisältöä voi muokata Pages CMS -hallintapaneelista.

## Sivuston käynnistäminen paikallisesti

Tarvitset Ruby 3.4:n ja Bundlerin 4:n. Versiot voi tarkistaa näin:

```sh
ruby --version
bundle --version
```

Asenna riippuvuudet projektin juuressa:

```sh
bundle install
```

Käynnistä paikallinen esikatselu:

```sh
bundle exec jekyll serve --livereload --baseurl ""
```

Avaa selaimessa [http://localhost:4000](http://localhost:4000). Jekyll rakentaa sivun uudelleen, kun tallennat muutoksia tiedostoihin. Pysäytä palvelin painamalla `Ctrl+C`.

Voit tehdä tuotantorakennelman erikseen `_site`-hakemistoon:

```sh
JEKYLL_ENV=production bundle exec jekyll build --baseurl ""
```

Paikallisen esikatselun tyhjä `baseurl` eroaa GitHub Pagesin projektisivun polusta. Julkaisuputki asettaa oikean polun automaattisesti.

## Julkaisu GitHub Pagesiin

Työnkulku on tiedostossa `.github/workflows/jekyll.yml`. Se käynnistyy, kun `main`-haaraan tulee muutos. Tarkista GitHubin projektin asetuksista **Settings → Pages → Build and deployment → Source: GitHub Actions**. Julkaisun tila näkyy **Actions**-välilehdellä.

Paikallisten koodimuutosten julkaisu:

```sh
git add .
git commit -m "Kuvaava muutosviesti"
git push origin main
```

## Sisällön muokkaaminen Pages CMS:llä

Pages CMS muokkaa GitHubissa olevia tiedostoja. Tavalliseen sisällönmuokkaukseen ei tarvitse asentaa tai käynnistää `my-cms`-hakemiston sovellusta.

1. Avaa [Rakennus Jorma Teräksen Pages CMS -projekti](https://app.pagescms.org/github/PlagueFencer/rakennus-jorma_teras) ja kirjaudu GitHubilla.
2. Valitse projekti ja `main`-haara. Jos projekti ei näy, anna Pages CMS:lle GitHubissa kirjoitusoikeus tähän tietovarastoon.
3. Valitse vasemmalta muokattava osio, tee muutokset ja paina **Save**.
4. Tallennus luo GitHubiin commitin. `main`-haaraan tallennettu muutos käynnistää GitHub Pages -julkaisun; sivu päivittyy, kun Actions-työnkulku valmistuu.

Alla olevat ovat Pages CMSin julkisia käyttöliittymäesimerkkejä. Ne havainnollistavat näkymiä, mutta eivät ole kirjautuneesta Rakennus Jorma Teräs -projektista otettuja kuvia. Muokkausesimerkin osa kenttäarvoista on sumennettu.

![Esimerkki Pages CMSin sisältölistasta](docs/images/pagescms-sisalto.png)

![Esimerkki Pages CMSin sisältölomakkeesta](docs/images/pagescms-muokkaus.jpg)

Kuvien lähteet: [Pages CMSin sisältölista](https://github.com/hunvreus/pagescms/blob/main/.github/images/collection-light.png) ja [Pages CMSin muokkausnäkymä](https://pagescms.org/media/screenshot.png).

### Muokattavat osiot

Sisältövalikoima tulee juuren `.pages.yml`-tiedostosta:

- **Palvelut** muokkaa palveluosan otsikkoa, esittelytekstiä ja palvelulistaa tiedostossa `_data/palvelut.yml`.
- **Kohteita** muokkaa kohde-esittelyjen otsikkoja, luokkia, kuvia ja vaihtoehtoisia kuvatekstejä tiedostossa `_data/kohteita.yml`.
- **Uutiset** muokkaa uutisosion tekstejä ja uutisia tiedostossa `_data/uutiset.yml`. Uutisosio näkyy sivulla, kun listassa on vähintään yksi uutinen.
- **site-images**-mediakirjasto tallentaa kuvat `assets/`-hakemistoon. Kohdekuvien valinta tehdään **Kohteita**-osiossa.
- **brand-assets**-mediakirjasto tallentaa tiedostot `jorma-teras/`-hakemistoon.

Täytä pakollisiksi merkityt kentät. Kohteelle tarvitaan kuva ja kuvaa kuvaava vaihtoehtoinen teksti. Uutisen päivämäärä syötetään päivämääräkenttään. Tallentamattomat luonnokset eivät päivity GitHubiin; **Save** tallentaa muutoksen.

Jos muokkaat samaa tiedostoa Pages CMS:n ulkopuolella, päivitä näkymä ennen seuraavaa muokkausta. Mahdollisessa muokkausristiriidassa tarkista molemmat versiot ennen tallennusta.

### Pages CMS:n kehittäminen paikallisesti

`my-cms/` sisältää Pages CMS:n itse ylläpidettävän Node-sovelluksen. Se ei ole tarpeen sisällön muokkaamiseen Pages CMS:n ylläpidetyssä palvelussa. Paikallinen itse ylläpito edellyttää Node.js 22.19+:aa, riippuvuuksien asentamista sekä oman GitHub Appin ja `.env.local`-asetusten määrittämistä. Tarkemmat ohjeet ovat [my-cms/README.md](my-cms/README.md) ja [Pages CMSin itse ylläpidon oppaassa](https://pagescms.org/docs/self-hosting/).
