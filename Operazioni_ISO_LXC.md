# Da buildcode a ISO e template LXC — appliance TurnKey Linux

Versione 2.2 — 2026-12-29 14:00 (Europe/Rome). Ambiente: TKLDev 19.1.1 (Debian 13 Trixie).

🇬🇧 English version: [Operations_ISO_LXC.md](https://github.com/turnkeylinux-apps-test/turnkeylinux-apps-test.github.io/blob/main/Operations_ISO_LXC.md)

## Appliance

La guida vale per qualsiasi appliance TurnKey il cui buildcode stia in un repository Git, con un branch
per ogni variante. Negli esempi si usa sempre `moodle53-beta`: per un'altra appliance sostituisci
repository, branch e versione.

| Cosa | Forma generale | Esempio |
|---|---|---|
| Repository | `https://github.com/turnkeylinux-apps-test/<repository>.git` | `https://github.com/turnkeylinux-apps-test/turnkey-moodle.git` |
| Branch | qualsiasi nome valido per Git | `moodle53-beta` |
| Prima riga del `changelog` | `turnkey-<nome>-<versione> (1) turnkey; urgency=low` | `turnkey-moodle53-beta-19.1.1 (1) turnkey; urgency=low` |
| ISO | `turnkey-<nome>-<versione>-trixie-amd64` | `turnkey-moodle53-beta-19.1.1-trixie-amd64` |
| Template LXC | `debian-13-turnkey-<nome>_<versione>-1_amd64.tar.gz` | `debian-13-turnkey-moodle53-beta_19.1.1-1_amd64.tar.gz` |

Il nome dell'appliance è quello nel `changelog`: il branch può chiamarsi in un altro modo, per esempio `main`
(dalla Release 1.2 degli script). Nel nome dell'appliance buildtasks accetta solo minuscole, numeri e
trattini: niente maiuscole, underscore o punti.

Le appliance già provate, con i relativi comandi, sono elencate nel
[README](https://github.com/turnkeylinux-apps-test/turnkeylinux-apps-test.github.io/blob/main/README.md).

Tutti i comandi della guida sono su una sola riga e vanno eseguiti come root su TKLDev.

## 1. Scaricamento e installazione degli script

Gli script si scaricano in versione raw da un indirizzo base impostato nella variabile `RAW`
(per ora il branch `main` del repository
`https://github.com/turnkeylinux-apps-test/turnkeylinux-apps-test.github.io.git`, nella radice,
con i nomi `tkl-build-lxc`, `tkl-build-lxc-setup` e `tkl-build-clean`). Per usare un altro repository, branch o
cartella basta cambiare `RAW` all'inizio della riga.

Con `wget`:

```bash
RAW=https://raw.githubusercontent.com/turnkeylinux-apps-test/turnkeylinux-apps-test.github.io/main; for s in tkl-build-lxc tkl-build-lxc-setup tkl-build-clean; do wget -q -O "/tmp/$s" "$RAW/$s" && head -1 "/tmp/$s" | grep -q '^#!/bin/bash' && install -m 755 "/tmp/$s" "/usr/local/bin/$s" && sed -n 2p "/usr/local/bin/$s" || echo "ERRORE: $s non scaricato da $RAW/$s"; rm -f "/tmp/$s"; done
```

Con `curl`:

```bash
RAW=https://raw.githubusercontent.com/turnkeylinux-apps-test/turnkeylinux-apps-test.github.io/main; for s in tkl-build-lxc tkl-build-lxc-setup tkl-build-clean; do curl -fsSL -o "/tmp/$s" "$RAW/$s" && head -1 "/tmp/$s" | grep -q '^#!/bin/bash' && install -m 755 "/tmp/$s" "/usr/local/bin/$s" && sed -n 2p "/usr/local/bin/$s" || echo "ERRORE: $s non scaricato da $RAW/$s"; rm -f "/tmp/$s"; done
```

Ogni script viene installato solo se il download è riuscito e il file è davvero uno script bash
(niente pagine di errore al posto dello script). Per ciascuno viene mostrata la riga con nome e
release, ad esempio `# tkl-build-lxc by Daniele Lolli (UncleDan) feat. Claude AI - Release 1.2 - …`.
Per aggiornare gli script basta rilanciare lo stesso comando.

In alternativa, se i file sono già sulla macchina, dalla cartella in cui si trovano:

```bash
install -m 755 tkl-build-lxc tkl-build-lxc-setup tkl-build-clean /usr/local/bin/
```

| Script                | Cosa fa                                                                                   |
|-----------------------|-------------------------------------------------------------------------------------------|
| `tkl-build-lxc-setup` | passaggi una tantum di buildtasks; fa solo quelli che mancano                             |
| `tkl-build-lxc`       | da un branch del repository alla ISO e al template LXC archiviati; si ferma al primo errore |
| `tkl-build-clean`     | elenca e cancella tutte le build presenti (ISO, template, resti, cartelle `build/`) per liberare spazio (vedi 6.6) |

I due script non si richiamano a vicenda: `tkl-build-lxc` controlla che il setup sia stato fatto e,
se manca, si ferma e chiede di lanciare `tkl-build-lxc-setup`. `tkl-build-clean` è indipendente dagli altri due.

## 2. Setup una tantum

Controlla, e completa solo dove manca qualcosa:

- `config` di buildtasks (da `config.example`);
- le cartelle `/mnt/isos` e `/mnt/builds`;
- `generate-signature`: nei buildtasks meno recenti (TKLDev 18.x e 19.0) accetta solo nomi `turnkey*.iso` e
  `bootstrap-*.tar.gz`, quindi `bt-container` finirebbe con
  `FATAL [generate-signature]: Unexpected filename` sul `.tar.gz` del container;
- la chiave GPG delle immagini TurnKey, presa da `/turnkey/fab/common/keys` (vedi 6.5).
- i profili TKLBAM: per le appliance ufficiali (`moodle`, `wordpress`…) `iso-release` ne crea anche uno, con un
  programma che richiede `/usr/lib/tklbam-pypy2`, assente su TKLDev 19.1.1. Il setup rende `BT_PROFILES`
  modificabile nella `config`, così `tkl-build-lxc` può saltare il profilo invece di fermarsi.

Su una TKLDev 19.1.1 appena installata manca solo quest'ultimo punto. Il resto è già a posto, compreso `generate-signature`, che ora accetta i
template. Servono gli script dalla Release 1.1 in poi: la 1.0
non riconosce i nuovi buildtasks e li modifica senza motivo.

```bash
tkl-build-lxc-setup
```

Solo controllo, senza modificare nulla (exit 1 se manca qualcosa):

```bash
tkl-build-lxc-setup -c
```

Dove serve, la correzione è una modifica locale al repository di buildtasks. Per aggiornare buildtasks (il
comando vale anche se la correzione non c'è) annullala, aggiorna e rilancia il setup:

```bash
git -C /turnkey/buildtasks checkout bin/generate-signature && git -C /turnkey/buildtasks pull && tkl-build-lxc-setup
```

## 3. Build di un'appliance

```bash
tkl-build-lxc turnkey-moodle moodle53-beta
```

Primo parametro: il repository (qui `turnkey-moodle`). Secondo: il branch (qui `moodle53-beta`).

Lo script esegue 8 passi e si ferma al primo errore, indicando passo, riga e comando:

1. controlli: root, strumenti, buildtasks, setup una tantum, nome del branch valido;
2. clone del repository in `/turnkey/fab/products/turnkey-moodle` la prima volta, poi `fetch` e
   checkout del branch portato allo stato remoto (si ferma con modifiche non committate, branch
   divergente o inesistente, `origin` diverso);
3. nome e versione dell'appliance dal changelog; il profilo TKLBAM viene saltato, con un avviso, se non si può creare;
4. `make clean && make`;
5. `iso-release` → `/mnt/isos/<nome>.iso` e `.hash`;
6. `bt-container` → `/mnt/builds/container/*.tar.gz` e `.hash`;
7. archiviazione in `/turnkey/fab/products/mybuilds` di ISO, template e hash con il timestamp UTC
   di creazione della ISO;
8. verifica degli hash archiviati.

Ricostruire dallo stato attuale, senza `make clean`:

```bash
tkl-build-lxc -n turnkey-moodle moodle53-beta
```

Più branch dello stesso repository in sequenza: elencali in `BRANCHES`, separati da spazi (se una build
fallisce passa alla successiva e alla fine elenca le fallite):

```bash
REPO=turnkey-moodle; BRANCHES="moodle53-beta"; F=""; for B in $BRANCHES; do tkl-build-lxc "$REPO" "$B" || F="$F $B"; done; echo "Fallite:${F:- nessuna}"; ls -lh /turnkey/fab/products/mybuilds/
```

Per una build che prosegua anche se cade il collegamento SSH, lanciala come servizio (qui `moodle53-beta`):

```bash
systemd-run --unit=tkl-build --setenv=FAB_PATH=/turnkey/fab --setenv=FAB_HTTP_PROXY=http://127.0.0.1:3128 --setenv=FAB_HTTPS_PROXY=http://127.0.0.1:3128 /usr/local/bin/tkl-build-lxc turnkey-moodle moodle53-beta; journalctl -f -u tkl-build
```

`Ctrl+C` chiude solo il log, non la build. Una build alla volta: usano la stessa cartella `build/`.

Percorsi e repository si possono cambiare con variabili d'ambiente (`GIT_BASE_URL`, `PRODUCTS_DIR`,
`ARCHIVE_DIR`, `BT`), ad esempio:

```bash
GIT_BASE_URL=https://github.com/UncleDan ARCHIVE_DIR=/root/archivio tkl-build-lxc turnkey-moodle moodle53-beta
```

Risultato in `/turnkey/fab/products/mybuilds`, ad esempio:

```text
turnkey-moodle53-beta-19.1.1-trixie-amd64_2026-12-24_11-08UTC.iso
turnkey-moodle53-beta-19.1.1-trixie-amd64_2026-12-24_11-08UTC.iso.hash
debian-13-turnkey-moodle53-beta_19.1.1-1_amd64_2026-12-24_11-08UTC.tar.gz
debian-13-turnkey-moodle53-beta_19.1.1-1_amd64_2026-12-24_11-08UTC.tar.gz.hash
```

Lo stesso timestamp su ISO e template indica che vengono dalla stessa build.

## 4. Verifica degli hash archiviati

```bash
(cd /turnkey/fab/products/mybuilds && for h in *.hash; do sha256sum -c "$h" 2>/dev/null; done)
```

## 5. Caricamento su Proxmox

Copia il `.tar.gz` in `/var/lib/vz/template/cache/` sul nodo Proxmox (sostituisci `<proxmox>`):

```bash
scp /turnkey/fab/products/mybuilds/debian-13-turnkey-moodle53-beta_19.1.1-1_amd64_*.tar.gz root@<proxmox>:/var/lib/vz/template/cache/
```

In alternativa dall'interfaccia web: storage `local` → **CT Templates** → **Upload**.

## 6. Problemi e soluzioni

### 6.1 Spazio su disco esaurito

Sintomo, di solito durante `bt-container` (passo 6):

```text
gzip: stdout: No space left on device
FATAL [tkl-build-lxc]: step "6/8 build LXC template (bt-container)" failed ...
```

Durante la conversione devono stare sul disco contemporaneamente la ISO, la ISO estratta
(`.rootfs` e `.cdroot`, qualche GB) e il `.tar.gz`: per stare tranquilli servono 5–6 GB liberi
in quel momento. Quando `bt-container` fallisce non arriva alla sua pulizia finale e lascia
sul disco la ISO estratta e il `.tar.gz` incompleto.

Dove è finito lo spazio:

```bash
df -h / /mnt /turnkey; du -sh /mnt/isos /mnt/builds/container/* /turnkey/fab/products/* /turnkey/fab/products/turnkey-moodle/build 2>/dev/null | sort -h | tail -15
```

Prima di cancellare i resti, controlla che non ci siano mount rimasti (non deve stampare nulla):

```bash
mount | grep /mnt/builds
```

Cancella i resti dei tentativi falliti (con lo script i template riusciti sono già stati spostati
nell'archivio, quindi in `/mnt/builds/container` restano solo quelli incompleti):

```bash
rm -rf /mnt/builds/container/*.rootfs /mnt/builds/container/*.cdroot /mnt/builds/container/debian-*.tar.gz*; df -h /mnt
```

Riprendi senza rifare la build: con `-n` lo script salta `make clean`, quindi `make` finisce subito
e si ripetono solo `iso-release`, `bt-container` e l'archiviazione (sostituisci il branch):

```bash
tkl-build-lxc -n turnkey-moodle moodle53-beta
```

Per liberare tutto in un colpo, dopo aver elencato cosa verrà cancellato, vedi 6.6 (`tkl-build-clean`).

Per non riempire di nuovo il disco:

- sposta altrove (Proxmox, NAS) il contenuto di `/turnkey/fab/products/mybuilds`, che a ogni
  build cresce di una ISO e di un template, e poi cancellalo da TKLDev;
- `/mnt/isos` contiene la ISO dell'ultima build non archiviata e si può svuotare;
- la cartella `build/` del repository resta fino al `make clean` successivo;
- se TKLDev è una VM, la soluzione più semplice è ingrandirle il disco.

### 6.2 Bootstrap mancante

Sintomo, all'inizio di `make` (passo 4):

```text
/usr/share/fab/product.mk:48: *** bootstrap /turnkey/fab/bootstraps/trixie-amd64 not found - download or build it first.  Stop.
```

Il bootstrap è la base Debian minima da cui `make` costruisce ogni appliance. Si riscarica dal
mirror TurnKey con la stessa procedura di `bt-iso` di buildtasks (download, verifica della firma
GPG con la chiave TurnKey di trixie, scompattamento) più il controllo dello sha256:

```bash
mkdir -p /turnkey/fab/bootstraps && cd /turnkey/fab/bootstraps && B=bootstrap-trixie-amd64 && U=http://mirror.turnkeylinux.org/turnkeylinux/images/bootstrap && wget -nc "$U/$B.tar.gz" "$U/$B.tar.gz.hash" && K=$(mktemp -d)/k.gpg && gpg --no-default-keyring --keyring "$K" --import /turnkey/fab/common/keys/tkl-trixie-images.asc && gpg --no-default-keyring --keyring "$K" --verify "$B.tar.gz.hash" && grep -q "$(sha256sum "$B.tar.gz" | cut -d' ' -f1)" "$B.tar.gz.hash" && mkdir trixie-amd64 && tar -zxf "$B.tar.gz" -C trixie-amd64 && ls trixie-amd64 && cd -
```

Dopo l'estrazione il `.tar.gz` si può cancellare per recuperare spazio; il `.hash` invece deve
restare, perché lo legge `generate-buildenv` (chiamato da `iso-release`, passo 5):

```bash
rm -f /turnkey/fab/bootstraps/bootstrap-trixie-amd64.tar.gz
```

Poi rilancia la build (con `-n` se la cartella `build/` del repository c'è ancora):

```bash
tkl-build-lxc turnkey-moodle moodle53-beta
```

### 6.3 Clone del codice rifiutato (git://)

Alcuni server non accettano più l'accesso anonimo `git://`. Sintomo, durante `make` (passo 4), nell'esempio di
Moodle:

```text
fatal: remote error: git.moodle.org is retiring anonymous git:// access to moodle.git. Please clone https://github.com/moodle/moodle.git instead.: /moodle.git
```

Nel `conf.d/main` del branch il clone va fatto da `https://github.com/moodle/moodle.git` invece che
da `git://git.moodle.org/moodle.git` (già corretto in `moodle53-beta`).
Per vedere quali branch del repository usano ancora `git://`:

```bash
cd /turnkey/fab/products/turnkey-moodle && git fetch -q origin && for b in $(git for-each-ref --format='%(refname:short)' refs/remotes/origin | grep -v '/HEAD$'); do git grep -n 'git://' "$b" -- conf.d/main; done; cd -
```

### 6.4 Cosa non cancellare per liberare spazio

Sotto `/turnkey/fab` non vanno toccate `bootstraps` (vedi 6.2), `common` e, se c'è, `cdroots`:
servono a ogni build. Lo stesso vale per `/turnkey/buildtasks` e per il `.hash` del bootstrap.
Le cartelle che crescono e si possono svuotare sono `/turnkey/fab/products/mybuilds` (dopo averne
spostato il contenuto), `/mnt/isos` e i resti in `/mnt/builds/container` (vedi 6.1).

### 6.5 Chiave GPG non scaricabile (signature-verify)

Sintomo, durante `bt-container` (passo 6):

```text
FATAL [signature-verify]: failed to download GPG key DEE90D9970AE35D55B7C6C2DC6D254B76A9D9430.
FATAL [iso-verify]: turnkey-moodle53-beta-19.1.1-trixie-amd64.iso.hash verification failed
FATAL [tkl-build-lxc]: step "6/8 build LXC template (bt-container)" failed ...
```

`bt-container` chiama `iso-verify`, che chiama `signature-verify`: questo richiede nel portachiavi di root la
chiave `BT_GPGKEY` (impostata nella `config` di buildtasks). Se manca, la scarica da `keyserver.ubuntu.com` e, in
alternativa, da `www.turnkeylinux.org`; se falliscono entrambi si ferma. La firma mancante sull'hash di una build
locale non è un problema (solo un warning): il blocco è il download della chiave.

Attenzione: quando fallisce, `iso-verify` rinomina la ISO in `.iso.corrupt` e cancella il suo `.hash`. La ISO non è
davvero corrotta, ma il file `.corrupt` occupa spazio e va tolto prima di riprendere.

Controlla quale chiave è configurata e se coincide con quella dei file di TKLDev (fingerprint):

```bash
grep -rn BT_GPGKEY /turnkey/buildtasks/config/; gpg --show-keys --with-fingerprint /turnkey/fab/common/keys/tkl-trixie-images.asc
```

Se il fingerprint coincide, importa la chiave senza rete e verifica:

```bash
gpg --import /turnkey/fab/common/keys/tkl-trixie-images.asc && gpg --list-keys DEE90D9970AE35D55B7C6C2DC6D254B76A9D9430
```

Se non coincide, prova il keyserver a mano per vedere l'errore reale (sostituisci la chiave con quella letta nella `config`):

```bash
gpg --keyserver hkps://keyserver.ubuntu.com --recv-keys DEE90D9970AE35D55B7C6C2DC6D254B76A9D9430
```

Se fallisce, controlla la rete di TKLDev e riavvia dirmngr:

```bash
curl -sI https://keyserver.ubuntu.com | head -1; gpgconf --kill dirmngr
```

Poi togli il file `.corrupt` e riprendi senza rifare `make` (sostituisci il branch):

```bash
rm -f /mnt/isos/*.corrupt; tkl-build-lxc -n turnkey-moodle moodle53-beta
```

Dalla Release 1.1 `tkl-build-lxc-setup` importa da solo questa chiave, se manca. Su TKLDev 19.1.1 è già presente.

### 6.6 Pulire tutte le build con tkl-build-clean

Per liberare spazio senza ripristinare la macchina virtuale, `tkl-build-clean` elenca con le dimensioni tutte le
build presenti e poi le cancella, dopo conferma:

| Cosa                                              | Percorso predefinito                  |
|---------------------------------------------------|---------------------------------------|
| ISO, `.hash`, `.corrupt`                          | `/mnt/isos/*`                         |
| template, `.rootfs`, `.cdroot`, resti di bt-container | `/mnt/builds/container/*`         |
| risultato di `make`                               | `/turnkey/fab/products/*/build`       |
| archivio ISO e template con timestamp             | `/turnkey/fab/products/mybuilds/*`    |

Solo elenco, senza cancellare nulla:

```bash
tkl-build-clean -l
```

Elenco e cancellazione con conferma (bisogna scrivere `si`):

```bash
tkl-build-clean
```

Opzioni: `-y` non chiede conferma, `-k` conserva l'archivio `mybuilds`, `-h` aiuto. I percorsi si cambiano con le
variabili `PRODUCTS_DIR`, `ARCHIVE_DIR`, `ISOS_DIR`, `CONTAINER_DIR`.

Per impostazione predefinita cancella anche l'archivio `mybuilds`: se contiene ISO o template che ti servono,
spostali prima altrove (vedi 5) oppure usa `-k`. Dopo ogni build `make` lascia montato
`build/root.sandbox`: lo script lo chiude da solo (`deck -D`). Si rifiuta invece di cancellare se trova altri mount
attivi sotto i percorsi da pulire (prima `umount`) o se c'è una build in corso. Non tocca mai `bootstraps`, `common`, `cdroots`, `/turnkey/buildtasks`, i
repository clonati e il loro codice (vedi 6.4). Dopo la pulizia la build successiva riparte da zero (`make` rifà tutto).

### 6.7 KeyError: 'TERM' all'inizio di make

Sintomo, al passo 4, quando la build parte da un servizio, da cron o da `ssh host comando`:

```text
KeyError: 'TERM'
make: *** [/usr/share/fab/product.mk:574: build/stamps/bootstrap] Error 1
```

`fab-chroot` richiede la variabile `TERM`, che senza un terminale non esiste. Dalla Release 1.1 `tkl-build-lxc` la
imposta da solo; con la procedura manuale basta `export TERM=linux` prima di `make`.

## Appendice: procedura manuale (senza script)

Gli stessi passi a mano, un comando per riga.

### A.1 Una tantum

```bash
[ -d /turnkey/buildtasks/config ] || cp -R /turnkey/buildtasks/config.example /turnkey/buildtasks/config; mkdir -p /mnt/isos /mnt/builds
```

```bash
F=/turnkey/buildtasks/bin/generate-signature; grep -Eq '^elif .*\$filename.*debian-.*-turnkey-.*tar' $F || sed -i '/^elif \[\[ "\$filename" == "turnkey"\*"\.iso" \]\]; then$/i elif [[ "$filename" == debian-*-turnkey-*.tar.gz ]]; then\n    BRANCH="$(get_tkl_ver_no "$CODENAME")"' $F; git -C /turnkey/buildtasks diff --stat
```

(su TKLDev 19.1.1 il secondo comando non modifica nulla)

### A.2 Repository e branch

```bash
[ -d /turnkey/fab/products/turnkey-moodle ] || git clone https://github.com/turnkeylinux-apps-test/turnkey-moodle.git /turnkey/fab/products/turnkey-moodle; cd /turnkey/fab/products/turnkey-moodle && git fetch --prune origin && git checkout moodle53-beta && git merge --ff-only origin/moodle53-beta && head -1 changelog
```

### A.3 ISO

```bash
make clean && make && ls -lh build/product.iso
```

### A.4 Pubblicazione della ISO in /mnt/isos

```bash
/turnkey/buildtasks/bin/iso-release --force --no-screens /mnt/isos && ls -lh /mnt/isos/$(turnkey-version build/root.sandbox).iso*
```

### A.5 Template LXC

```bash
/turnkey/buildtasks/bt-container "$(turnkey-version build/root.sandbox | sed 's/^turnkey-//')" && ls -lh /mnt/builds/container/
```

### A.6 Archiviazione con il timestamp UTC della ISO

```bash
mkdir -p ../mybuilds && N=$(turnkey-version build/root.sandbox) && A=${N#turnkey-} && A=${A%-*-*-*} && T=$(date -u -r build/product.iso +%Y-%m-%d_%H-%MUTC) && for f in /mnt/isos/$N.iso /mnt/builds/container/debian-*-turnkey-${A}_*.tar.gz; do [ -f "$f" ] || continue; b=$(basename "$f"); case $b in *.iso) n=${b%.iso}_$T.iso;; *) n=${b%.tar.gz}_$T.tar.gz;; esac; mv "$f" "../mybuilds/$n" && if [ -f "$f.hash" ]; then sed "s|$b|$n|g" "$f.hash" > "../mybuilds/$n.hash" && rm "$f.hash"; else (cd ../mybuilds && sha256sum "$n" > "$n.hash"); fi; done
```

## Note

- Il warning sulla firma GPG mancante è normale per una build locale: l'hash viene verificato comunque.
- Se rifai la ISO di un'appliance già pubblicata, `--force` sovrascrive i file in `/mnt/isos`;
  lo script si ferma invece se nell'archivio esiste già un file con lo stesso nome.
- `bt-container` riconosce alcune appliance dal nome esatto (ad esempio `moodle`, `gitlab`, `canvas`) e imposta per
  loro un valore `ON_MEMORY` più alto; con nomi diversi, come `moodle53-beta`, usa il predefinito `0.25`.
