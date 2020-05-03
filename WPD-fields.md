A table of the fields of the World Phonotactics Database, accessed on Zenodo at some point after the project became defunct.

| Title | Description | Datatype | Datatype minimum | Datatype maximum |
| --- | --- | --- | --- | --- |
| Language |   | string |
| Latitude |   | number(-90,90) |
| Longitude |   | number(-180,180) |
| ID |   | string |
| ISO code |   | string |
| Maximal onset | How many C are allowed in the onset of a syllable | number(0,6) |
| Maximal coda | How many C are allowed in the coda of a syllable | number(0,5) |
| CV language | Whether the language maximally allows CV syllables | boolean |
| CVC language | Whether the language maximally allows CVC syllables | boolean |
| CCV language | Whether the language maximally allows CCV syllables | boolean |
| CCVC language | Whether the language maximally allows CCVC syllables | boolean |
| Maximal CV contrasts |   | number(0,26288) |
| Are zero onsets allowed? | Whether the language allows null onsets | string |
| Codas require onsets | Whether the presence of an onset can be predicted from the presence of a coda | boolean |
| Onset second C is preferentially glide | Whether the second consonant is preferentially a glide | boolean |
| Any Glides? | Does the language have glides? | boolean |
| Onset second C = y | C2 glide is preferentially palatal? | boolean |
| Onset second C = w | C2 glide is preferentially labiovelar? | boolean |
| Onset second C is preferentially liquid | Whether the second C is preferentially a liquid | boolean |
| Any rhotics? | Does the language have rhotics? | boolean |
| Any laterals? | Does the language have laterals? | boolean |
| Liquid = r(-like) | C2 liquid is preferentially rhotic? | boolean |
| Liquid = ell(-like) | C2 liquid is preferentially lateral? | boolean |
| Coda = p t k glottal | Whether the code is preferentially a voiceless stop, such as [p], [t], [k] or [_] | boolean |
| Coda = glottal stop | Whether the coda is preferentially a glottal stop | boolean |
| Palatals/Affricates (ts, c etc.) allowed as coda | Whether the code can be [ts]~[t]~[c]: some sort of post-coronal, pre-velar plosive | boolean |
| Coda = nasal | Whether the coda is preferentially a nasal | boolean |
| Coda = ng | Whether the coda is preferentially a velar stop | boolean |
| Coda = r l | Whether the coda is preferentially a liquid | boolean |
| Coda = s | Whether the code is preferentially [s] | boolean |
| Coda = glide | Whether the code is preferentially a glide | boolean |
| C1 in a CC coda = nasal | Whether C1 in a coda of the form C1C2 C1 is preferentially nasal | boolean |
| C1 in a CC coda = liquid | Whether C1 in a coda of the form C1C2 C1 is preferentially liquid | boolean |
| C1 in a CC coda = glide | Whether C1 in coda of the form C1C2 C1 is preferentially glide | boolean |
| C1 in a CC coda = glottal stop | Whether C1 in a coda of the form C1C2 C1 is preferentially a glottal stop | boolean |
| C2 in a CC coda = s | Whether C2 in a coda of the form C1C2 C1 is preferentially /s/ | boolean |
| Sesquisyllabic epenthesis | Whether the language displays epenthesis between two initial consonants | boolean |
| General epenthesis | Whether the language generally epenthesises vowels between two adjacent consonants | boolean |
| Syllabic consonants | Whether the language allows syllabic consonants | boolean |
| Syllabic nasals | Whether the language allows syllabic nasals | boolean |
| Syllabic non-nasals | Whether the language allows syllabic consonants other than nasals | boolean |
| Glottal stops in onsets? | Whether a glottal stop can occur in an onset | boolean |
| Glottal stops in codas? | Whether a glottal stop can occur in a coda | boolean |
| Velar nasals in onsets? | Whether a velar nasal can occur in an onset | boolean |
| Velar nasals in codas? | Whether a velar nasal can occur in a coda | boolean |
| Total consonants |   | number(0,106) |
| Total vowels |   | number(0,17) |
| Tonal contrasts |   | number(0,12) |
| Creaky tones |   | number(0,2) |
| Breathy tones |   | number(0,3) |
| Any breathiness |   | number(0,6) |
| Total obstruents |   | number(0,55) |
| Total sonorants |   | number(0,20) |
| Total egressive consonants |   | number(0,71) |
| Total plosives |   | number(0,42) |
| Supralaryngeal Plosive places |   | number(0,9) |
| Supralaryngeal Plosive series | Includes contrasting affricate series | number(0,10) |
| Plosive manners |   | number(0,7) |
| Voiceless plosives? |   | boolean |
| Voiced plosives? |   | boolean |
| Aspirated plosives? |   | boolean |
| Ejective plosives? |   | boolean |
| Imploded/glottalised plosives? |   | boolean |
| Prenasalised plosives? |   | boolean |
| Prenasalised voiceless plosives? |   | boolean |
| Prenasalised aspirated plosives? |   | boolean |
| Prenasalised breathy plosives? |   | boolean |
| Fully voiceless prenasalised plosives? |   | boolean |
| Postnasalised plosives? |   | boolean |
| Breathy plosives? |   | boolean |
| Pharyngealised plosives |   | boolean |
| Rounded plosives? |   | boolean |
| Labialvelar stops? |   | boolean |
| Uvular stops? |   | boolean |
| glottal stop(s) |   | boolean |
| Coronal contrasts in stops? |   | boolean |
| How many coronal stop places (oral) are there? |   | number(0,3) |
| Coronal affricates? |   | boolean |
| How many coronal affricate series are there? |   | number(0,4) |
| Bilabial plosives |   | boolean |
| Linguolabial plosives |   | boolean |
| Dental plosives |   | boolean |
| Alveolar plosives |   | boolean |
| Retroflex plosives |   | boolean |
| Palatal plosives |   | boolean |
| Prevelar plosives |   | boolean |
| Velar plosives |   | boolean |
| Uvular plosives |   | boolean |
| Epiglottal plosives |   | boolean |
| Gap for /p/? |   | boolean |
| Gap for /c/? |   | boolean |
| Gap for /j/? |   | boolean |
| Gap for /g/? |   | boolean |
| Gaps for both /p/ and /c/? |   | boolean |
| Gaps for both /j/ and /g/? |   | boolean |
| Gaps for both /p/ and /g/? |   | boolean |
| Unexpected /b/ contrast? |   | boolean |
| Unexpected /d/ contrast? |   | boolean |
| Unexpected /j/ contrast? |   | boolean |
| Unexpected /g/ contrast? |   | boolean |
| t more front than d? | Voiceless coronal stop more front than voiced counterpart? | boolean |
| d more front than t? | Voiced coronal stop more front than voiceless counterpart? | boolean |
| Plosive space |   | number(0,63) |
| Plosive transparency |   | number(0,1) |
| Plosive dimensions |   | number(0,14) |
| Plosive series rarity |   | number(-0.8935808274,6.3224235163) |
| Plosive manner rarity |   | number(-0.786402843,8.5667267258) |
| Nasal stops? |   | boolean |
| Total nasals |   | number(0,12) |
| Nasal places |   | number(0,7) |
| Nasal manners |   | number(0,3) |
| Glottalised nasals? |   | boolean |
| Voiceless nasals? |   | boolean |
| Breathy nasals? |   | boolean |
| Rounded nasals? |   | boolean |
| labiodental nasals |   | boolean |
| How many coronal nasal places are there? |   | number(0,3) |
| retroflex nasals |   | boolean |
| palatal nasals |   | boolean |
| Velar nasals? |   | boolean |
| uvular nasals |   | boolean |
| labialvelar nasals |   | boolean |
| Fricatives? |   | boolean |
| Total fricatives |   | number(0,24) |
| Fricative manners |   | number(0,4) |
| Voiceless fricatives? |   | boolean |
| Voiced fricatives? |   | boolean |
| Glottalised fricatives? |   | boolean |
| Aspirated fricatives? |   | boolean |
| Rounded fricatives? |   | boolean |
| Prenasalised fricatives? |   | boolean |
| Ejective fricatives? |   | boolean |
| Dental fricatives? |   | boolean |
| Lateral fricatives? |   | boolean |
| Retroflex fricatives |   | boolean |
| Dorsal fricatives? |   | boolean |
| Pharyngeal fricatives |   | boolean |
| Any liquids? |   | boolean |
| Total liquids |   | number(0,9) |
| Any rhotics? | Does the language have rhotics? | boolean |
| Any laterals? | Does the language have laterals? | boolean |
| Bilabial trills? |   | boolean |
| Total rhotics |   | number(0,4) |
| Total lateral |   | number(0,6) |
| Lateral places |   | number(0,4) |
| Liquid manners |   | number(0,3) |
| Voiceless liquids? |   | boolean |
| Glottalised liquids? |   | boolean |
| Breathy liquids? |   | boolean |
| Retroflex laterals? |   | boolean |
| Palatal laterals? |   | boolean |
| Velar laterals? |   | boolean |
| Clicks? |   | boolean |
| Total clicks |   | number(0,79) |
| Bilabial clicks? |   | boolean |
| Dental clicks? |   | boolean |
| Alveolar clicks? |   | boolean |
| Lateral clicks? |   | boolean |
| Postalveolar clicks? |   | boolean |
| Palatal clicks? |   | boolean |
| Glides? |   | boolean |
| Glide series |   | number(0,4) |
| Glide manners |   | number(0,3) |
| Glottalised glides? |   | boolean |
| Voiceless glides? |   | boolean |
| Breathy glides? |   | boolean |
| Linguolabials? |   | boolean |
| Uvular consonants? |   | boolean |
| Glottalised sonorants? |   | boolean |
| Voiceless sonorants? |   | boolean |
| Breathy sonorants? |   | boolean |
| Long vowels? |   | boolean |
| Nasalised vowels? |   | boolean |
| Front rounded vowels? |   | boolean |
| Contrastive vowel heights? |   | number(0,7) |
| Topless vowel system (no /i/ or /u/) |   | boolean |
| Bottomless vowel system (no /a/) |   | boolean |
| Interior vowel system (contains schwa, barred-i etc.) |   | boolean |
| Contrastive vowel phonations |   | number(0,3) |
| Creaky vowels |   | boolean |
| Breathy vowels |   | boolean |
| Pharyngealised vowels |   | boolean |
| Tense vowels |   | boolean |
| Voiceless vowels |   | boolean |
| Language family |   | string |
| Language family:1 |   | string |
| Language family:2 |   | string |
| Language family:3 |   | string |
| Language family:4 |   | string |
| Language family:5 |   | string |
| Is this language an isolate? |   | boolean |
| World macro-region |   | string |
| WALS area |   | string |
| Autotyp |   | string |
| Country |   | string |
| Ancient language |   | boolean |
| Papuan |   | boolean |
| Altitude |   | number(0,5000) |
| Eastness |   | number(-51.357,553) |
| Ethnologue Ethnic Population |   | integer |
| Adjusted population |   | integer |
| Social Region |   | string |
| SOV |   | boolean |
| SVO |   | boolean |
| VSO |   | boolean |
| VOS |   | boolean |
| OVS |   | boolean |
| OSV |   | boolean |