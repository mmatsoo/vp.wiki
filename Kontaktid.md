## SAP liides
- käib läbi teie asutuse x-tee turvaserveri
- Drupali feeds moodul saadab päring ning SAP vastab (kord tunnis? kord päevas? teie saate seadistada _admin/structure/feeds/contacts/settings_)
- Drupal võtab SAPist vastuse ning vastavalt uuendab kontaktid

## Kontakti sisutüüp
- Enamik sisutüübi väljadest uuendatakse SAPi andmetega
- Kui SAPi andmed ei sobi, saab üksikuid välju "lukku" panna ning järjekordne SAPi import neid välju enam uuendada ei saa

## Kontakti kuvamine, grupeerimine, järjestamine kontakt lehel
- Kontakt peab olema avalikustatud ehk kontakti node peab olema _published_
- Kontakt peab olema osakonnaga seotud (kontrolli üksiku kontakti node edit lehest)
- Kontakt peab olema _Contacts_ nodequeues _admin/structure/nodequeue/1/view/1_