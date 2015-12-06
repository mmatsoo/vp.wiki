# Eelinfo saatmine Drupalist

## Üldmõisted
- Kood ootab, et on olemas `$_SERVER['HTTP_REFERER']` muutuja (sellest lähtudes teab süsteem kuvada _node/add/news_ lehekülg õiges templiidis
- Eelinfo sisu üksikud tükid peavad enne Drupalis eksisteerima (_node/add/weekly-schedule-day_)
- Eelinfo uudiskirja kategooria olemasolu (_admin/config/services/simplenews_)
- Listile registreeritud e-postide olemasolu - muidu uudiskiri saadetakse tühjusele (_admin/people/simplenews_)
- Kuvand seadistatav (_admin/structure/types/manage/weekly-schedule-day/display/scs_)

1 "Newsletter creation" _admin/content/newsletter-creation_

<img width="204" alt="newsletter-creation" src="https://cloud.githubusercontent.com/assets/6803156/11612124/e177fd44-9bf5-11e5-8094-0f5d22d5428d.png">

2 Vali _eelinfo_ sisu linnukesi, siis nupule __Create newsletter__

<img width="1175" alt="screen shot 2015-12-06 at 08 49 31" src="https://cloud.githubusercontent.com/assets/6803156/11612143/971abf24-9bf6-11e5-8707-4c5847a86a3a.png">

3 Vajuta nupule "Järgmine" (_Pole vaja järjestada. Süsteem teeb ise._)

<img width="634" alt="screen shot 2015-12-06 at 08 53 48" src="https://cloud.githubusercontent.com/assets/6803156/11612150/4f7f7960-9bf7-11e5-9534-761fc2a07fe3.png">

4 Toimub ime. Süsteem paneb kõik kokku ning "eelehitab" Sulle sisu valmis. Ära ehmata ära, aga "eelehitatud" sisu leht on teise stiiliga. Seda on vaja, et automaatika kasutaks õiget templiiti.

<img width="536" alt="screen shot 2015-12-06 at 09 06 02" src="https://cloud.githubusercontent.com/assets/6803156/11612190/2329caf8-9bf9-11e5-8c67-5afa98a91e24.png">

5 Siit edasi on tavaline toimetamine. Lisa pealkiri jms, vali _Eelinfo_ newsletter category ning salvesta.

6  Vastsündinud sisu _Muuda / Edit_ lehest vali _Uudiskiri_ tab. Saada testimiseks esialgu endale kiri. Kui kõik korras, saada laiali.

<img width="888" alt="screen shot 2015-12-06 at 09 19 34" src="https://cloud.githubusercontent.com/assets/6803156/11612234/a3f101b4-9bfa-11e5-9ab0-8c3714c3d28d.png">

<img width="408" alt="screen shot 2015-12-06 at 09 21 58" src="https://cloud.githubusercontent.com/assets/6803156/11612244/e7e698c0-9bfa-11e5-8203-7c92d7ccdb72.png">

### Kuvandi seadistamine

_admin/structure/types/manage/weekly-schedule-day/display/scs)

<img width="1042" alt="screen shot 2015-12-06 at 12 16 59" src="https://cloud.githubusercontent.com/assets/6803156/11612867/8fa79ed4-9c13-11e5-8e0b-94c6ea6d4b2a.png">

### NB! Kui protsess kohe tööle ei hakka, salvesta uuesti lehel (_admin/config/services/simplenews/settings/scs_)

<img width="337" alt="screen shot 2015-12-06 at 10 29 16" src="https://cloud.githubusercontent.com/assets/6803156/11612646/34a06dd4-9c0b-11e5-9414-d7d0b40a4289.png">