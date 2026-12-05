# iOS-testnoter

Noter fra test af Løbemakker på iPhone. Nyeste noter tilføjes nederst.
Marker et punkt som løst ved at ændre `[ ]` til `[x]` og evt. skrive hvilken build det blev rettet i.

## Format for nye noter

```
### ÅÅÅÅ-MM-DD – kort titel
- [ ] Beskrivelse af fejl/opgave
  - Detaljer: enhed, iOS-version, hvordan fejlen genskabes
```

---

### 2026-12-05 – Første testrunde

- [ ] **Info.plist: tilføj `CADisableMinimumFrameDurationOnPhone = true` i næste build**, så rettelsen er med fremover.
  - Bemærk: iOS-versionen står som **27.2.1** i loggen.
- [ ] **Udgiv den seneste version.**
  - Gøres som det sidste, når alle de andre punkter er rettet.
- [ ] **Profil: numberpad kan ikke lukkes efter årstal er indtastet.**
  - Når man udfylder profilen på iPhone og har skrevet årstal, forsvinder numberpad'en ikke.
  - Måtte trykke på "Indstillinger" for at få tastaturet væk, før man kunne trykke "Gem".
  - Mulig løsning: tilføj en "Færdig"-knap over tastaturet (keyboard toolbar), luk tastaturet ved tryk udenfor feltet, eller sørg for at "Gem" er synlig/klikbar over tastaturet.

### 2026-12-05 – Hjem-skærmen

- [ ] **Kortet under "Hjem" skal kunne trykkes på og zoomes ind og ud**, så man kan planlægge sine ture bedre.
