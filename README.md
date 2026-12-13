# XE skripte

Tampermonkey skripte za Sinergis (X Express), koje automatizuju posao na ekranima Štampa pošiljki, Pregled pošiljki, Zaduženje pošiljki i na PDF dostavnim listama.

> **Repo mora ostati privatan.** Backup sadrži spisak kurira (imena i šifre), a skripte rade samo na internom sistemu firme.

## Skripte

| Skripta | Verzija | Ekran | Šta radi |
|---|---|---|---|
| **XE alat (sve u jednom)** | 3.15 | Štampa i Pregled pošiljki | Glavna skripta. Na Štampi: spisak kurira (klik upiše "Kurir preuzeo" i klikne Filter), žuto bojenje O pošiljki. Na Pregledu: **Popuni**, boje za tuđe kurire i otkupninu, **Prebroji**, Excel tuđih pošiljki. Klik na šifru u tabeli je kopira. |
| **XE prečice** | 2.6 | Svi ekrani | Meni **Prečice** na logu SINERGIS, **Uhvati klikom**, Alt+1-9, izvoz i uvoz. Klik na polje Barkod ga kopira. |
| **XE zaduženje** | 1.5 | Zaduženje pošiljki | Kurir iz spiska (samo oni koji su i u Traži) → Radnik, Vozilo 7444, Sačuvaj, Akcije > Štampa. |
| **XE izbor štampe** | 2.3 | Štampa pošiljki | Kvačice na A01, ZM, PP, PO, PA. X01 uči po kuriru, komitentu i primaocu, a firme sa zajedničke liste štampa kod svih kurira. **Auto:** kad u XE alatu izabereš kurira, poslije Filtera sama označi. |
| **XE dostavne liste: zadnji broj** | 1.3 | PDF dostavne liste (Stampa.pdf) | Čita zadnji RB po kuriru i pravi TXT "šifra - broj". |
| **XE ne javlja se** | 1.3 | Pregled nedostavljenih pošiljki | Broji "Primalac se ne javlja" po kuriru (preskače Br.DL veći od 1) i pravi TXT. |

Sve skripte rade na `http://10.172.12.103/` i mogu biti aktivne u isto vrijeme.

## Prečice na tastaturi

| Tasteri | Skripta | Radnja |
|---|---|---|
| **Alt+K** | XE alat | Otvori ili sklopi panel kurira |
| **Alt+P** | XE alat | Popuni (U DOSTAVI) |
| **Alt+O** | XE alat | Popuni odgođene |
| **Alt+1 do Alt+9** | XE prečice | Pokreni prečicu 1 do 9 |
| **Esc** | XE prečice | Prekini hvatanje ili uređivanje prečice |

## Šta od čega zavisi

- **Spisak kurira** pravi i čuva **XE alat**. Koriste ga XE zaduženje, XE dostavne liste i XE ne javlja se, pa XE alat mora biti instaliran i spisak popunjen.
- **XE izbor štampe** čita kurira iz polja "Kurir preuzeo", koje popuni XE alat.
- **XE dostavne liste** učitava pdf.js sa cdnjs.cloudflare.com. Tampermonkey ga sam skine.

## Pazi

- **Štampa pošiljki:** ako klikneš drugog kurira dok XE izbor štampe radi, posao se prekine. Uz **Auto** krene ispočetka za novog kurira, a **Zapamti** tada ništa ne snima.
- **Novi računar:** ako XE zaduženje, XE dostavne liste ili XE ne javlja se pokažu prazan spisak, u XE alatu isključi i uključi jednog kurira. Tada se spisak ponovo prepiše za ostale skripte.

## Sadržaj backupa

Zip je Tampermonkey backup (**Utilities → Export → Zip**). Za svaku skriptu sadrži:

- `.user.js`: kod skripte
- `.storage.json`: sačuvani podaci (spisak kurira, prečice, podešavanja i učenje izbora štampe)
- `.options.json`: Tampermonkey podešavanja skripte

## Vraćanje na računar

1. Chrome → instaliraj **Tampermonkey**
2. **Dashboard → Utilities → Import from file** → izaberi zip → **Install**
3. Ako skripte ne rade: desni klik na ikonicu Tampermonkey → **Manage extension** → uključi **Allow User Scripts**
4. Otvori Sinergis i pritisni **F5**

Vrate se i skripte i svi podaci.

## Novi backup

1. Tampermonkey → **Dashboard → Utilities → Export → Zip**
2. Na GitHubu: **Add file → Upload files** → prevuci zip → **Commit changes**
3. Stari zip može ostati, a historija se čuva u commitovima.
