# Založení Personalspace

Personalspace zakládá Lazurio. Ruční postup níže je náhradní cesta pro případ,
kdy se automatické založení nepovedlo dokončit.

## Založení přes Lazurio

V Prostředí i na počítači s Lazuriem spusť:

```text
lazurio personalspace install
```

Totéž dělá Nastavení → Obsah Prostředí. GitHub CLI musí být přihlášené pod
účtem budoucího vlastníka. Když `<login>/<login>_GEN3` na GitHubu ještě
neexistuje, Lazurio:

1. vygeneruje private `<login>/<login>_GEN3` z tohoto template;
2. naklonuje ho do `<Lazurio Folder>/personalspace/<login>_GEN3`;
3. ověří, že je checkout čistý a nese marker `personalspace.template.json`,
   a spustí v něm bootstrap
   `bun run bootstrap -- --login <login> --display-name "<jméno>" --apply`
   (jméno z GitHub profilu, jinak login);
4. commitne a pushne `personal.gen3.json` a `modules.manifest.json` do `main`
   nového repa a `.gitignore` do `main` gbrain repa. Repo vzniklo v tomtéž
   běhu, takže jde o dokončení založení, ne o přepis cizí práce.

Když bootstrap selže, Lazurio nic necommitne, nepushne ani nesmaže a nahlásí
důvod a další krok: opravit příčinu, v checkoutu spustit bootstrap znovu
(založené gbrain repo i jeho klon přijme) a pak publikovat podle kroku 3
ručního postupu.

## Existující Personalspace s placeholdery

Personalspace založený bez bootstrapu nese placeholdery
`owner-github-username` a `Owner Display Name`. Jeho `main` je Publikace
vlastníka, proto ho Lazurio nepřepisuje: `lazurio personalspace install` jen
nahlásí stav a další krok. Bootstrap umí běžet z task worktree a změnu pak
vlastník přijme pull requestem:

```text
git -C personalspace/<login>_GEN3 worktree add -b agent/name-owner ../.worktrees/name-owner
cd personalspace/.worktrees/name-owner
bun run bootstrap -- --login <login> --display-name "<jméno>" --apply
git add personal.gen3.json modules.manifest.json
git commit -m "Nastav Personalspace GEN3"
git push -u origin HEAD
gh pr create --fill
```

Z task worktree bootstrap zapisuje jen do worktree. Mount, `gbrain/`
i osobní moduly čte a zakládá v primárním checkoutu, kde Personalspace
opravdu leží; primární checkout a jeho `main` zůstanou netknuté. Nově
založený `gbrain/.gitignore` publikuj zvlášť podle kroku 3 ručního postupu.

## Ruční postup

Postup platí pro macOS, Linux i Windows PowerShell. Příkazy spouštěj z kořene
Lazuria (`~/Lazurio`).

### 1. Založ private repo a naklonuj ho

`gh api user --jq .login` musí vrátit přesně `<login>` vlastníka.

```text
gh repo create <login>/<login>_GEN3 --private --template Lazurio/PersonalspaceTemplate_GEN3
gh repo clone <login>/<login>_GEN3 personalspace/<login>_GEN3
cd personalspace/<login>_GEN3
```

Instance musí být vždy private, i když je template public. Nepřidávej
`.gitmodules` ani gitlink: owner repo, gbrain a osobní moduly jsou gitignored
nested repozitáře.

### 2. Spusť bootstrap, nejdřív bez zápisu

```text
bun run bootstrap -- --display-name "<jméno>" --login <login>
bun run bootstrap -- --display-name "<jméno>" --login <login> --apply
```

První příkaz nic nezapisuje. Musí potvrdit owner repo `<login>/<login>_GEN3`
a jeho private viditelnost, mount `personalspace/<login>_GEN3` a private gbrain
repo. Když ukáže jiný login, remote nebo mount, `--apply` nepouštěj. Pro AI
Kolegu přidej k oběma příkazům `--owner-type ai-colleague`; výchozí je `human`.

S `--apply` bootstrap:

1. dosadí identitu do `personal.gen3.json` a `modules.manifest.json`;
2. vytvoří nebo ověří private gbrain repo (výchozí `<login>/<login>-gbrain`,
   jiné určí `--gbrain-repo`) a naklonuje ho do gitignored `gbrain/`;
3. s `--install-gbrain` nainstaluje gbrain CLI z deklarovaného
   `gbrain.software.install_source` (oddíl Brain);
4. spustí `bun run doctor`.

Osobní data neimportuje a sám nic necommitne ani nepushne. Manifest s blokem
`buddy` nepřepíše.

### 3. Publikuj oba private repozitáře

```text
git status --short
git add personal.gen3.json modules.manifest.json
git commit -m "Nastav Personalspace GEN3"
git push
git -C gbrain status --short
git -C gbrain add .gitignore
git -C gbrain commit -m "Ignoruj lokální gbrain runtime"
git -C gbrain push
```

Každý push je publikace do privátního repa vlastníka. Před commitem ověř diff
a nepřidávej `.env`, secrets, tokeny, OAuth/session data, runtime DB ani index.

### 4. Ověř soukromí a doctora

```text
gh repo view <login>/<login>_GEN3 --json visibility --jq .visibility
gh repo view <gbrain-repo> --json visibility --jq .visibility
bun run check:static-instance
bun run doctor
```

`<gbrain-repo>` je hodnota `gbrain.repository.github_repo`
z `personal.gen3.json`. Obě kontroly viditelnosti musí vrátit `PRIVATE`
a `check:static-instance` musí projít. Doctor pak skončí jedním ze dvou
správných výsledků:

- `Personalspace Doctor: OK` (exit 0), když je `gbrain` CLI na PATH;
- `Personalspace Doctor: INCOMPLETE` (exit 2), když na PATH není. Jediný řádek
  `BLOCKED` je `gbrain.cli`. Tak to vyjde v Osobním Prostředí, kde Brain drží
  Lazurio mimo PATH, i všude, kde CLI nikdo neinstaloval. Kvůli tomuto výsledku
  nic nedoinstalovávej.

`Personalspace Doctor: FAIL` nebo jiný řádek `BLOCKED` než `gbrain.cli` znamená,
že založení hotové není: oprav, co řádek hlásí, a doctora spusť znovu.

`bun run check:instance` spustí obojí najednou a zelený je jen s výsledkem `OK`.

## Co bootstrap kontroluje nad `personalspace/`

Bootstrap i doctor poznají rodiče mountu podle souboru, nikdy podle jména
adresáře:

| Nad `personalspace/` | Poznávací soubor | Kořenové Git kontroly (mount ignorovaný, žádné gitlinky) |
| --- | --- | --- |
| Lazurio Folder | `.lazurio/preferences.json` | jen když Folder leží v nějakém Git repozitáři; jinak nemá mount kam uniknout |
| Lazurio root checkout | `launchpad.gen3.json` | vždy; bez Gitu bootstrap skončí chybou |
| nic z toho | — | bootstrap odmítne pokračovat |

Folder má přednost před `launchpad.gen3.json`: Folder smí tento soubor nést
také, ale Git checkout rootu to není. Doctor v takovém Folderu hlásí kořenové
kontroly jako `not_applicable` / `no_such_mount`. Všechny kontroly samotného
Personalspace (origin, private repo, gitignore, gitlinky, trackovaný obsah,
gbrain) běží všude stejně.

## Exit kódy doctora

Doctor vrací exit kód podle společného surfacu doctorů (Lazurio decision
0118): `0` = ok|warn, `1` = fail, `2` = incomplete. Kde `gbrain` CLI není na
PATH, je běh `incomplete`: doctor o Brainu nic nepozoroval, napíše
`BLOCKED gbrain.cli` s návodem na instalaci a netvrdí, že je hotovo.

Bootstrap se rozhoduje z reportu, ne z exit kódu: přijme jedině `incomplete`,
ve kterém není `blocked` nic jiného než `gbrain.cli`. Když vlastníkovi
uprostřed `--apply` vyprší GitHub token, doctor vydá
`BLOCKED personalspace.repo_private` se stejným exit kódem 2; bootstrap pak
skončí chybou a řekne, které kontroly se nepozorovaly. Jinak by vlastník odešel
s tím, že jeho repo je private, a nikdo to neviděl.

Blok `doctor` v `personal.gen3.json` je discovery vlastního doctora tohoto
prostoru (decision 0118): root doctor podle něj podřízené doctory najde. Bez
něj by Personalspace přeskočil a vyšel zeleně, aniž by kdokoli ověřil, že
owner repo je pořád private. Proto deklaraci vynucuje `validatePersonalState`.

## Brain

V Osobním Prostředí Brain nad vaultem v `gbrain/` instaluje, aktualizuje
a hlídá Lazurio a agentům ho připojuje přes Executor. Nic nespouštěj ani
neregistruj v nastavení Codexu nebo Claude Code.

Jinde je Brain volba vlastníka: `--install-gbrain` nainstaluje CLI z hodnoty
`gbrain.software.install_source`. Fork-of-record je `Lazurio/gbrain`, fork
veřejného upstreamu `garrytan/gbrain`; na něj odkazuje doctor v nápravě
`BLOCKED gbrain.cli`. Výchozí deklarace v template drží upstream, validátor
přijímá obě vazby. Provider, embedding a search režim mají dopad na soukromí
i cenu, proto je volí vlastník podle
[`INSTALL_FOR_AGENTS.md`](https://github.com/garrytan/gbrain/blob/master/INSTALL_FOR_AGENTS.md):

```text
gbrain init --pglite
gbrain search modes
gbrain config set search.mode <vlastníkem zvolený režim>
gbrain import ./gbrain
gbrain doctor --json
```

U prázdného vaultu lze import přeskočit. Runtime cache zůstává mimo Git.

## Blok `buddy`

Buddy patří k Osobnímu Prostředí (Lazurio decision 0210) a dodává ho Lazurio
Platform; tento Personalspace ho neinstaluje ani nespouští. Blok `buddy`
v `personal.gen3.json` je volitelný, bootstrap ho nezakládá a Buddy bez něj
funguje. Kdo v Personalspace mountuje private repo `<login>/<login>-buddy` do
gitignored `buddy/`, deklaruje ho takto:

```json
{
  "buddy": {
    "slug": "<buddy-slug>",
    "gbrain_path": "gbrain",
    "path": "buddy",
    "repository": {
      "github_repo": "<login>/<login>-buddy",
      "visibility": "private",
      "mount_strategy": "doctor-managed-nested-repo"
    },
    "runtime": {
      "deployment_target": "owner-personal-environment"
    }
  }
}
```

Doctor (`personalspace.profile_materialization`) i statická kontrola instance
ověří, že repo patří vlastníkovi a je private a že Buddy běží v Osobním
Prostředí vlastníka. Jiný `runtime.deployment_target`,
`runtime.local_execution` a `runtime.github_repo` odmítnou s odkazem na 0210.
Další pole bloku přijmou v jakémkoli tvaru a nic z nich nečtou. Secrets do
repa nepatří.

## Hotovo je, když

- Owner repo i gbrain repo jsou na GitHubu private.
- Checkout, login, remote a mount path se přesně shodují.
- Personalspace i gbrain jsou nested repa bez `.gitmodules` a gitlinků.
- `bun run check:static-instance` prošel a doctor skončil jedním ze dvou
  správných výsledků z kroku 4.
- Žádný secret ani runtime DB/index není trackovaný.
