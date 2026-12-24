# Osobní napojení na externí aplikace

Osobní Gmail, kalendář, úložiště a další služby vlastníka jsou Integrace jeho
Osobního Prostředí. Jak se Integrace připojuje a používá, drží oddíl Integrace
v `AGENTS.md` Lazurio Folderu a `manual/working-here.md`; tento manuál drží
jen to, co je v osobním prostoru navíc.

## Jak se připojuje

- Každá Integrace má právě jednu cestu: nástroj z Nastavení → Nástroje, Executor
  Prostředí, nebo Composio s vlastním účtem vlastníka. Co je připojené a kudy,
  vypíše `lazurio integrations list --json`.
- Připojuje vlastník sám na kartě Integrace v Lazuriu, osobním účtem. Agent mu
  pošle odkaz na kartu; přihlášení je souhlas vlastníka.
- Vlastní MCP server patří do Executoru Prostředí a jen na výslovný pokyn
  vlastníka. Agent ho do nastavení Codexu ani Claude Code nezapisuje.
- Konektory účtu ChatGPT nebo Claude nejsou cesta k Integraci.

## Pravidla osobního prostoru

1. **Izolace platí oběma směry.** Osobní data nepatří do práce Organizace
   a data Organizace se nečtou osobním přihlášením. Když úkol potřebuje službu
   Organizace, řeší se v jejím Prostředí.
2. **Tajné údaje** patří do trezoru Prostředí. Nikdy je necommituj, neposílej
   chatem ani nekopíruj na jiný počítač nebo do jiného Prostředí.
3. **Buddy** používá osobní Integrace pod účty a mandáty svého člověka
   (Lazurio decision 0210).
4. **Zápis je vždy koncept.** Co agent vytvoří, musí jít vrátit a upravit.
   Nevratný krok (odeslání, zveřejnění, smazání, přepis ostrého obsahu) udělá
   až s výslovným souhlasem vlastníka.

## Co udělené přihlášení znamená

Kam je Prostředí přihlášené, tam dosáhne každý jeho agent. Potvrzování uvnitř
jednoho nástroje není hranice vůči ostatním.

- Nevratná a drahá oprávnění (mazání, správa přístupů, administrace osobního
  účtu) neuděluj vůbec. Neudělené oprávnění je jediná spolehlivá ochrana.
- Novou Integraci ověř čtením a zápisem na jednorázovém cíli, třeba konceptem
  adresovaným sobě, a artefakt po ověření ukliď.
- Při vyřazení nebo podezření Integraci odpoj v Lazuriu a zruš přístup
  i u poskytovatele.

## Když něco nesedí

Obecnou chybu nebo zastaralý návod zapiš jako issue do
[`Lazurio/LazurioPlatform`](https://github.com/Lazurio/LazurioPlatform).
Repozitář je veřejný: patří tam jen zobecněné poučení, nikdy osobní kontext,
jména účtů, obsah schránky ani cokoli z tohoto Personalspace.
