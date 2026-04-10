# Bolivia Hidden Ritual Instruments Registry

On-chain registry of real, lesser-known high-altitude ritual instruments from Bolivia.

This contract focuses on ceremonial sound technologies that are culturally significant but not widely documented, such as:

- Aymara pututu horns  
- Quechua pinkillu rain flutes  
- Jula jula panpipe ensembles  
- Yampara tinya offering drums  
- Uru long flutes linked to water rituals  

Each entry is tied to a specific Bolivian region and community, emphasizing cultural context rather than generic musical categories.

---

## Why a country-specific contract?

Bolivia preserves one of the richest ritual sound traditions in the Andes.  
Many of its most meaningful instruments are:

- Used in agricultural, healing, and seasonal ceremonies  
- Played collectively as part of community identity  
- Transmitted orally and crafted with local materials  

A global “instrument registry” would dilute this context.  
This registry is explicitly designed for Bolivia’s high-altitude ritual instruments.

---

## Contract

Deployed on Base:  
`0x42c0e7d1eec8454ff0e291da962f718fa72130a8`  
🔗 https://basescan.org/address/0x42c0e7d1eec8454ff0e291da962f718fa72130a8#code

---

## Data model

Each recorded instrument includes:

- `region` – e.g., La Paz, Oruro, Potosi  
- `community` – specific indigenous or rural community  
- `instrumentName` – name of the ritual instrument  
- `instrumentType` – flute, horn, drum, etc.  
- `culturalNote` – brief factual context  
- `whyItMatters` – explanation of cultural significance  
- `likes` / `dislikes` – community voting  

---

## Example entries (conceptual)

These are examples of the kind of instruments this registry is meant to capture:

- A pututu horn used to call communities during ceremonies  
- A pinkillu flute played in rainy season rituals  
- A jula jula ensemble representing collective breath  
- A tinya drum used in offering rituals  
- A long flute associated with water spirits  

Frontends and communities are responsible for ensuring that entries are real and culturally meaningful.

---

## Contract interface

solidity

recordInstrument(
  string region,
  string community,
  string instrumentName,
  string instrumentType,
  string culturalNote,
  string whyItMatters
);

voteInstrument(uint256 id, bool like);

totalInstruments();

---

## Conclusion

This contract provides a country-specific, culturally grounded registry for Bolivia.
It is not a generic music list, but a curated log of ritual instruments that matter to the cultural memory and ceremonial identity of the nation.
