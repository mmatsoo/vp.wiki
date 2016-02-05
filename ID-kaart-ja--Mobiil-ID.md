## Seadistamine Drupalis

- Moodulid sisse lülitada (_admin/modules_)
  - DigiDoc
  - Estonian ID-card Authentication
  - Mobiil-ID Authentication
- DigiDoc seadistamine (_admin/config/services/digidoc_)
  - _URL FOR DIGIDOC SERVICE SERVER_ (nt https://digidocservice.sk.ee/?wsdl)
  - _SERVICE NAME_ = Antud teenuse nimi (nt _Riigikantselei_)
- Soovitud kasutaja isikukood peab Drupalis salvestatud olema (nt _user/5/edit/digidoc_)

## Seadistamine serveris
- SSL tugi serveris
- Ilmselt serveri admin peab kontrollima, et server saab x-tee teenusega suhelda
- ID-kaardi kood otsib, kas serveri header'ites on 1 järgmistest muutujatest
```php
if ($_SERVER['SSL_CLIENT_S_DN_CN']
        || $_SERVER['REDIRECT_SSL_CLIENT_S_DN_CN']
        || $_SERVER['HTTP_SSL_CLIENT_S_DN_CN']) {
```
- Kui veebiserveri ees on SSL offloader vms, siis peab kindlaks tegema, et vajalikud header'id on sealt edastatud (et Drupalis toimiks koodiloogika)

## Kasutaja seadistamine
Isikukoodi tuleb sisestada: `user/{kasutaja id}/edit/digidoc` (nt user/1918/edit/digidoc)