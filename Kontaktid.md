## SAP liides
- käib läbi teie asutuse x-tee turvaserveri
- Drupali Feeds moodul saadab päring ning SAP vastab (kord tunnis? kord päevas? teie saate seadistada _admin/structure/feeds/contacts/settings_)
- Tegemist on mitme eri Feed'iga (_admin/structure/feeds_)
  - Contacts X-tee (kontaktide andmed: nimi, telefon jne)
  - Contacts X-tee - Departments (osakondade info, pluss seos kontakti ning osakonna vahel)
  - Contacts - Absentees (kes puhkab, kes lähetuses)
  - Contacts - Leavers (kes on ära läinud)
- Drupal võtab SAPist vastuse ning vastavalt uuendab kontaktid
- Peamine Feed on Contacts X-tee (_admin/structure/feeds/contacts/settings/FeedsSOAPFetcher_),milles `SOAP` päringus on vaja kolme asja seadistada:
  - `SOAP SERVER ENDPOINT URL` väli
  - `<ns4:asutus xsi:type="xsd:string">[NNNNNNNN]</ns4:asutus>`
  - `<COMPANYCODE>[SNNN]</COMPANYCODE>`

## Kontakti sisutüüp
- Enamik sisutüübi väljadest uuendatakse SAPi andmetega
- Kui SAPi andmed ei sobi, saab üksikuid välju "lukku" panna ning järjekordne SAPi import neid välju enam uuendada ei saa

## Kontakti kuvamine, grupeerimine, järjestamine kontakt lehel
- Kontakt peab olema avalikustatud ehk kontakti node peab olema _published_
- Kontakt peab olema osakonnaga seotud (kontrolli üksiku kontakti node edit lehest)
- Kontakt peab olema _Contacts_ nodequeues _admin/structure/nodequeue/1/view/1_