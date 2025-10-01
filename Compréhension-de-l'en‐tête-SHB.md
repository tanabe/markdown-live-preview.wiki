# Compréhension de l'en-tête SHB

## 1. Quels formats de fichiers sont couramment utilisés pour stocker les captures réseau (par exemple, .pcap, .pcapng) ?

Le format **PCAPNG** est la nouvelle norme visant à remplacer le format **PCAP** et est activement utilisé.

- Source : [Wireshark Wiki – PcapNg](https://wiki.wireshark.org/Development/PcapNg)  
- Source : [IETF – PcapNg Draft](https://datatracker.ietf.org/doc/html/draft-tuexen-opsawg-pcapng-05)

Dans l’intro, l’IETF explique les limitations du format PCAP et justifie la nécessité du format PCAPNG comme successeur.

---

## 2. Quels types de blocs sont présents dans un fichier PCAPNG et quel est leur rôle ?

Un fichier PCAPNG est composé de différents blocs, chacun ayant un rôle spécifique :

- **Section Header Block (SHB)** : Définit le début d'une nouvelle section, précisant l'ordre des octets et la version du format.  
- **Interface Description Block (IDB)** : Décrit une interface de capture (type de liaison, taille max. des paquets).  
- **Enhanced Packet Block (EPB)** : Contient les données des paquets capturés + métadonnées (horodatage, ID interface).  
- **Simple Packet Block (SPB)** : Version simplifiée pour stocker les paquets avec peu d’informations.  
- **Name Resolution Block (NRB)** : Stocke les correspondances IP/MAC ↔ noms d’hôtes.  
- **Interface Statistics Block (ISB)** : Fournit des stats de capture (ex : paquets perdus).  

- Source : [IETF – Block Definition](https://datatracker.ietf.org/doc/html/draft-tuexen-opsawg-pcapng-05#name-block-definition)  

---

## 3. Quel est le but du bloc d'en-tête de section (SHB) dans un fichier PCAPNG ?

Le **SHB est un bloc obligatoire** qui doit apparaître au début de chaque section du fichier.  
Il définit le contexte nécessaire à la lecture correcte de toutes les données de paquets.

- Source : [IETF – Section Header Block](https://datatracker.ietf.org/doc/html/draft-tuexen-opsawg-pcapng-05#name-section-header-block)

---

## 4. Quels champs trouve-t-on généralement dans l’en-tête d’un bloc binaire ?

Tout bloc binaire dans PCAPNG contient deux champs fondamentaux (32 bits / 4 octets) :

- **Block Type** : identifiant unique du bloc.  
- **Block Total Length** : taille complète du bloc en octets.  

Ces champs garantissent la bonne navigation dans le fichier.

- Source : [IETF – Block Structure](https://datatracker.ietf.org/doc/html/draft-tuexen-opsawg-pcapng-05#name-block-structure)

---

## 5. Pourquoi un format de fichier contient-il souvent un nombre magique ? Quelle est sa fonction ?

Le **nombre magique (magic number)** sert à identifier la nature ou structure du fichier.  
Dans PCAPNG, il est représenté par le champ **Byte Order Magic**, garantissant la portabilité des données.

- Source : [IETF – Byte Order Magic](https://datatracker.ietf.org/doc/html/draft-tuexen-opsawg-pcapng-05#name-byte-order-magic)

---

## 6. Comment les versions majeures et mineures sont-elles gérées dans les fichiers PCAPNG ?

La gestion se fait via deux champs de **16 bits** dans le **SHB** :  
- **Version majeure**  
- **Version mineure**  

Cela assure la compatibilité et l’extensibilité du format.

- Source : [IETF – Version](https://datatracker.ietf.org/doc/html/draft-tuexen-opsawg-pcapng-05#name-version)

---

## 7. Pourquoi la longueur totale du bloc est-elle importante pour l’intégrité du fichier ?

Le champ **Block Total Length** est crucial :  
- garantit l’intégrité des blocs  
- permet la navigation dans le fichier  
- aide les outils à ignorer les blocs inconnus  

- Source : [IETF – Block Structure](https://datatracker.ietf.org/doc/html/draft-tuexen-opsawg-pcapng-05#name-block-structure)

---

## 8. Que signifie endianness et comment est-il représenté dans PCAPNG ?

L’**endianness** désigne l’ordre des octets en mémoire ou en fichier binaire.  
Dans PCAPNG, il est représenté par le champ **Byte Order Magic** dans le SHB, garantissant la portabilité.

- Sources :  
  - [Wireshark Wiki – PcapNg](https://wiki.wireshark.org/Development/PcapNg)  
  - [IETF – Byte Order Magic](https://datatracker.ietf.org/doc/html/draft-tuexen-opsawg-pcapng-05#name-byte-order-magic)

---

## 9. Pourquoi certains champs, comme la longueur de section, sont-ils codés sur plusieurs octets ?

Certains champs dans le format PCAPNG, comme la **Longueur de Section**, sont encodés sur plusieurs octets principalement pour permettre la gestion de **données et de fichiers de très grande taille.**

- Sources :  
  - [IETF – Section Length](https://datatracker.ietf.org/doc/html/draft-tuexen-opsawg-pcapng-05#name-section-length)  
  - [Wireshark Wiki – PcapNg](https://wiki.wireshark.org/Development/PcapNg)

---

## 10. Quel est le rôle des champs facultatifs dans les formats de fichiers ?

Les champs facultatifs :  
- assurent l’**extensibilité**  
- ajoutent des **métadonnées contextuelles**  
- maintiennent la **compatibilité ascendante**

- Source : [IETF – Options](https://datatracker.ietf.org/doc/html/draft-tuexen-opsawg-pcapng-05#name-options)

---

## 11. Comment garantir qu'un bloc est bien formé et complet dans PCAPNG ?

Grâce au champ **Block Total Length**, présent **deux fois** :  
- au début → taille du bloc  
- à la fin → vérification intégrité  

L’outil compare ces valeurs pour confirmer la validité du bloc.

- Source : [IETF – Block Structure](https://datatracker.ietf.org/doc/html/draft-tuexen-opsawg-pcapng-05#name-block-structure)

---

## 12. Pourquoi la longueur totale du bloc est-elle répétée à la fin du SHB ?

- Vérification d’intégrité (détection troncature/corruption)  
- Navigation **en sens inverse** dans le fichier  

Cette duplication garantit robustesse et fiabilité.

- Source : [IETF – Block Structure](https://datatracker.ietf.org/doc/html/draft-tuexen-opsawg-pcapng-05#name-block-structure)

# Tableau récapitulatif – Champs du bloc d'en-tête de section

| **Field Name**       | **Size (bytes)** | **Description**                                                                                                                                   | **Source**             |
|-----------------------|------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------|
| **Block Type**        | 4                | Valeur constante : `0x0A0D0D0A`. Identifie ce bloc comme un SHB.                                                                                  | [IETF] Section 4.1      |
| **Block Total Length**| 4                | Taille totale du bloc entier en octets (inclut tous les champs + la longueur répétée à la fin). Essentiel pour la navigation.                       | [IETF] Section 3.1      |
| **Byte Order Magic**  | 4                | Valeur constante : `0x1A2B3C4D`. Indique l’endianness (little/big endian).                                                                         | [IETF] Section 4.1.1    |
| **Major Version**     | 2                | Numéro de version majeure du format PCAPNG (actuellement 1).                                                                                       | [IETF] Section 4.1.2    |
| **Minor Version**     | 2                | Numéro de version mineure (actuellement 0).                                                                                                       | [IETF] Section 4.1.2    |
| **Section Length**    | 8                | Longueur de la section. `0xFFFFFFFFFFFFFFFF` → longueur non spécifiée.                                                                             | [IETF] Section 4.1.4    |
| **Options (optional)**| Variable         | Champs supplémentaires (commentaires, logiciel). Se termine par `opt_endofopt`.                                                                    | [IETF] Section 3.5      |
| **Block Total Length**| 4                | Répétition du champ de début. Vérification d’intégrité + navigation arrière.                                                                       | [IETF] Section 3.1      |

---

# Conclusion

La **Section Header Block (SHB)** est la pierre angulaire du format PCAPNG.  
Il définit le contexte global de lecture (endianness, version), assure l’intégrité via la duplication de la longueur, et permet l’extensibilité grâce aux options.  

