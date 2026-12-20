# Official domains accepted by the assistant

Two separate allowlists decide what counts as "official". They are not the same list, so read both.
The code is authoritative; this page was generated from it on 2026-12-20. Update it when either list changes.

## Database coverage vs. web coverage

- **Case database** (`enriched_cases.csv`): jurisdictions present are **EU, German, French, Italian, Spanish**.
  The `Jurisdiction` enum in `schemas/Jurisdiction.py` also allows US, Greek, Portuguese, English and Austrian, but the CSV has no rows for them.
- **Case web search** (`search_web`): **EU only** (list A).
- **Theoretical answers** (`answer_theoretical`): hyperlinks may point at any domain in list B, which spans about 100 jurisdictions plus international bodies.

## A. Case web search: `search_web` (EU only)

Source: `PREFIXES` and `search_domains` in `tools/search_web/web_search.py`.

| Domain | Role |
|---|---|
| `ec.europa.eu/competition` | DG COMP: antitrust and merger decision PDFs. Also the only domain sent to Perplexity as `search_domain_filter` |
| `competition-cases.ec.europa.eu` | EU case portal, addressable by case id (a JavaScript page, so it is not readable without a PDF) |
| `eur-lex.europa.eu` | Official Journal and legislation |
| `curia.europa.eu` | Court of Justice and General Court judgments |

A search hit is kept only if its URL contains one of these strings (`get_link_type`). Anything else is typed `OTHER` and discarded.

**Not accepted by case web search:** the Bundeskartellamt and every other national authority, and every non-EU authority or court.
A German, French, Italian or Spanish case missing from the database therefore cannot be found by web search either, and the agent ends in `search_no_results`.
Commented-out US prefixes (justice.gov/atr, ftc.gov, govinfo.gov, courtlistener.com, supremecourt.gov) remain in `web_search.py` as a template and are not active.

## B. Source links in theoretical answers (global)

Source: `key_urls` in `tools/answer_theoretical/answer_theoretical_links.py`.

### B1. Competition authorities, by jurisdiction

| Jurisdiction | Domain |
|---|---|
| EU | `https://ec.europa.eu/` |
| Albania | `https://www.caa.gov.al` |
| Algeria | `https://www.conseil-concurrence.dz` |
| Armenia | `http://www.competition.am` |
| Australia | `http://www.accc.gov.au` |
| Austria | `http://www.bwb.gv.at` |
| Azerbaijan | `http://www.consumer.gov.az` |
| Bangladesh | `http://www.ccb.gov.bd` |
| Barbados | `http://www.ftc.gov.bb` |
| Belarus | `http://www.economy.gov.by` |
| Belgium | `https://www.belgiancompetition.be` |
| Bosnia & Herzegovina | `http://bihkonk.gov.ba` |
| Botswana | `http://www.competitionauthority.co.bw` |
| Brazil | `https://www.gov.br/cade` |
| Bulgaria | `http://www.cpc.bg` |
| Canada - Bureau | `http://www.competitionbureau.gc.ca` |
|  | `https://competition-bureau.canada.ca` |
| Canada - Tribunal | `http://www.ct-tc.gc.ca` |
| CARICOM | `http://www.caricomcompetitioncommission.com` |
| Chile | `https://www.tdlc.cl` |
| COMESA | `http://www.comesacompetition.org` |
| Costa Rica | `http://www.coprocom.go.cr` |
| Croatia | `http://www.aztn.hr` |
| Curaçao | `http://www.ftac.cw` |
| Czech Republic | `http://www.compet.cz` |
| Denmark | `http://kfst.dk` |
| Dominican Republic | `http://procompetencia.gob.do` |
| ECOWAS | `https://erca-arcc.org` |
| Egypt | `https://eca.org.eg` |
| Estonia | `http://www.konkurentsiamet.ee` |
| Eswatini | `https://compco.co.sz` |
| Eurasian Economic Commission | `http://www.eurasiancommission.org` |
| EU DG COMP | `http://ec.europa.eu/competition` |
| EFTA | `http://www.eftasurv.int` |
| Faroe Islands | `http://www.kapping.fo` |
| Finland | `http://www.kkv.fi` |
| France | `http://www.conseil-concurrence.fr` |
| French Polynesia | `https://www.autorite-concurrence.pf` |
| Gambia | `http://www.gcc.gm` |
| Georgia | `https://www.gcca.gov.ge` |
| Germany | `http://www.bundeskartellamt.de` |
| Greece | `https://www.epant.gr` |
| Greenland | `http://www.unammineq.gl` |
| Guernsey/Jersey | `http://www.cicra.gg` |
| Guyana | `https://ccac.gov.gy` |
| Honduras | `http://www.cdpc.hn` |
| Hong Kong | `https://www.compcomm.hk` |
| Hungary | `http://www.gvh.hu` |
| Iceland | `http://samkeppni.is` |
| India | `http://www.cci.gov.in` |
| Indonesia | `http://eng.kppu.go.id` |
| Ireland | `http://www.ccpc.ie` |
| Israel | `https://www.gov.il/en/departments/competition` |
| Italy | `https://agcm.it` |
| Japan | `http://www.jftc.go.jp` |
| Kazakhstan | `http://www.azkrk.kz` |
| Kenya | `http://www.cak.go.ke` |
| Kosovo | `https://ak.rks-gov.net` |
| Kuwait | `https://www.cpa.gov.kw` |
| Kyrgyz Republic | `http://antimonopolia.gov.kg` |
| Latvia | `http://www.kp.gov.lv` |
| Liechtenstein | `http://www.avw.llv.li` |
| Lithuania | `https://kt.gov.lt` |
| Luxembourg | `http://www.concurrence.public.lu` |
| Macedonia | `http://kzk.gov.mk` |
| Malawi | `http://www.cftc.mw` |
| Malaysia | `http://www.mycc.gov.my` |
| Mali | `http://dgcc.ml` |
| Malta | `http://mccaa.org.mt` |
| Mauritius | `https://competitioncommission.mu` |
| Mexico | `https://www.cofece.mx` |
| Moldova | `https://competition.md` |
| Montenegro | `http://www.azzk.me` |
| Morocco | `https://conseil-concurrence.ma` |
| Namibia | `http://www.nacc.com.na` |
| Netherlands | `https://www.acm.nl` |
| New Zealand | `https://comcom.govt.nz` |
| Nicaragua | `http://www.procompetencianic.org` |
| Nigeria | `https://fccpc.gov.ng` |
| Norway | `http://www.konkurransetilsynet.no` |
| Pakistan | `http://www.cc.gov.pk` |
| Panama | `http://www.autoridaddelconsumidor.gob.pa` |
| Papua New Guinea | `http://www.iccc.gov.pg` |
| Peru | `http://www.indecopi.gob.pe` |
| Philippines | `http://phcc.gov.ph` |
| Poland | `http://www.uokik.gov.pl` |
| Portugal | `http://www.concorrencia.pt` |
| Romania | `http://www.competition.ro` |
| Serbia | `http://www.kzk.org.rs` |
| Seychelles | `https://ftc.sc` |
| South Africa - Commission | `http://www.compcom.co.za` |
| South Africa - Tribunal | `http://www.comptrib.co.za` |
| South Korea | `http://eng.ftc.go.kr` |
| Spain | `https://www.cnmc.es` |
| Sweden | `http://www.konkurrensverket.se` |
| Switzerland | `https://www.weko.admin.ch` |
| Tanzania | `https://www.fcc.go.tz` |
| Thailand | `http://otcc.dit.go.th` |
| Trinidad and Tobago | `http://tandtftc.org` |
| Tunisia | `http://www.cct.gov.tn` |
| Turkey | `http://www.rekabet.gov.tr` |
| UAE | `https://www.moec.gov.ae` |
| UK | `https://www.gov.uk/government/organisations/competition-and-markets-authority` |
| USA - FTC | `https://www.ftc.gov` |
| USA - DOJ Antitrust | `http://www.usdoj.gov/atr` |
| Uruguay | `http://www.mef.gub.uy/competencia` |
| Uzbekistan | `https://antimon.gov.uz` |
| Zambia | `http://www.ccpc.org.zm` |
| Zimbabwe | `http://www.competition.co.zw` |

### B2. Courts, official journals and legislation

| Domain | What it is |
|---|---|
| `https://curia.europa.eu` | CJEU and General Court |
| `https://eur-lex.europa.eu` | EU Official Journal and legislation |
| `https://competition-policy.ec.europa.eu` | DG COMP policy site |
| `https://www.justice.gov`, `https://www.ftc.gov` | US DOJ and FTC |
| `https://www.fca.org.uk/` | UK Financial Conduct Authority |

No other national court, supreme court or official-journal domain is listed. Court and legislation links outside the EU and the US can only pass if they sit on an authority domain from B1.

### B3. International and regional bodies

`https://www.oecd.org`, `https://one.oecd.org`, `https://www.internationalcompetitionnetwork.org`, `https://unctad.org`, `https://www.worldbank.org`, `https://www.apec.org`, `https://www.comesacompetition.org`, `https://www.africancompetitionforum.org`, `https://erca-arcc.org`.

### B4. Non-official sources that are also accepted

These are secondary or commercial, not official: `https://www.concurrences.com`, `https://globalcompetitionreview.com`, `https://competition.law.gwu.edu`.
Two OECD index pages are explicitly excluded (`EXCLUDE_URLS`).

## What happens for a jurisdiction with no entry

**Case web search.** Nothing is accepted. `search_web` returns no results and routes to `search_no_results`, which says so.

**Theoretical answers** (`replace_links`):
1. A link already on a B domain is kept unchanged.
2. Otherwise the link label is searched with Serper (`<label> Competition`), and the first result on a B domain replaces the link.
3. If no result matches, the hyperlink is removed and only the label text stays.

So for a jurisdiction with no entry, its authority's page loses its link. The text is kept and nothing is substituted, but an OECD, ICN or UNCTAD page on the same topic may take its place.

## Known limitations

- **Matching is a plain substring test** (`check_official`). Many entries use `http://`, so `https://www.bwb.gv.at/...` does not match `http://www.bwb.gv.at`. Several correct official links may be stripped for this reason. Normalising scheme and `www.` would fix it.
- Entries are homepage prefixes. Some authorities have since moved domains, so verify before relying on a given row.
- Several rows are not competition authorities in the strict sense (for example Azerbaijan, Belarus, Panama and UAE point at consumer or economy ministries).
- Gaps worth considering: national courts (Bundesgerichtshof, Cour de cassation, Corte di Cassazione, Tribunal Supremo, UK CAT, US supreme and appellate courts) and national legal gazettes (Bundesgesetzblatt, Journal officiel, Gazzetta Ufficiale, BOE).
