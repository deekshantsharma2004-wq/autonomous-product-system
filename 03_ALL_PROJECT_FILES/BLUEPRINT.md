# AUTONOMOUS PRODUCT SYSTEM — MASTER BLUEPRINT v1.0

**State: DESIGNED** (blueprint tayyar hai — system abhi IMPLEMENT nahi hua, VERIFIED nahi hai)
**Date:** 2026-11-28 · **Founder decision:** sab jod ke blueprint banao (Tier 1 + 2 + 3 sab included)
**Home:** `~/workspace/autonomous-product-system/` · **Chat:** 36ddfde3 (Ebook systemmmm)
**Saathi files:** `DECISIONS_LOG.md` (faisle) · `STATUS.md` (haal + QA record)

---

## 0. Ek line me ye system kya hai

Founder sirf **topic** dega (ya system khud trending topic laayega) — uske baad research, competitor teardown, product banana, design, QA, brand profile, content, campaigns, listing, landing page, sales, analytics aur agla product sujhana — sab ek badi brand agency ki team ki tarah, gates ke saath, khud chalega.

**Ye system kya NAHI hai:**
- Ek mega-prompt nahi hai. Ek prompt me sab daalne se system beech me bhoolta hai — isliye ye **modules (OS)** me bana hai.
- Zero-mistake ya viral/sales ki guarantee machine nahi hai. Professional tareeka guarantee nahi hai — mistake launch se *pehle* pakadna hai (QA + audit + pilot + score gate).
- Sirf PDF/ebook ke liye nahi hai. Wahi pipeline website, agency, automation, Meta Ads aur poora business management par bhi lagti hai — sirf Phase 6 (product build) ka medium badalta hai.

**Founder ke sirf 3 kaam rahenge, baaki sab system ka:**
1. Topic / bade faisle par haan-naa (phone par ek tap)
2. Accounts connect karna (Instagram, payment, WhatsApp — jab system maange)
3. Paisa kharch karne se pehle haan (ads budget — bina haan ke ek rupya nahi)

---

## 1. Universal rules — har product, har phase par lagenge

1. **Master Workflow:** pehle research (asli sources par), phir expert-team charcha, phir tai procedure, phir possible-mistakes ki jaanch — tab kaam shuru.
2. **GitHub-first verify rule:** koi bhi nayi technology/skill pehle GitHub par asli page par verify hogi — stars, aakhiri update, **commercial licence** — phir ADOPT / TEST / REJECT register me jayegi. Sabak: PyMuPDF sabse powerful hote hue bhi REJECT hua (AGPL licence commercial kaam me phansa deta).
3. **No fake numbers:** jo number verify nahi, wo UNVERIFIED likha jayega. Fake testimonial, fake stats, fake income claim kabhi nahi.
4. **Curated Skill Library:** har product par nayi library nahi khoji jayegi. Ek baar bani hui verified library se kaam hoga; naye product par sirf *gap* ke liye GitHub hunt hoga.
5. **WhatsApp = sirf official route.** Unofficial automation tools REJECT (ban risk).
6. **Phone-first reporting:** founder ko har report phone par padhne layak milegi — ek chhoti report, lambi file nahi.
7. **Learning loop band kabhi nahi hoga:** har galti, har correction, har result Mistake Register + Lesson Library me jayega, aur agla product shuru hone se pehle wo list auto-check hogi.
8. **Confirmation rule:** "ho gaya / complete" tabhi bola jayega jab verification + QA checklist tick ho. Jo check nahi hua, wo saaf UNVERIFIED.

---

## 2. Poori pipeline — 12 phases, har phase par gate

Har phase ka ek **gate** hai. Gate fail = aage nahi badhna. Gate ka verdict hamesha teen me se ek: **GO / GO-SMALLER / NO-GO**, saboot ke saath.

### Phase 0 — Topic Intake + Opportunity Radar
- **Input:** founder ka topic, YA Radar OS ki ranked list (dekho §3.3).
- **Kaam:** topic ko ek saaf line me band karna — kiske liye, kya problem, kis medium me (PDF / website / service / automation).
- **Output:** Topic Card (buyer, problem, medium, founder ki baat apne shabdon me).
- **Gate:** topic itna saaf hai ki uspar research ho sake? Nahi to pehle saaf karo.

### Phase 1 — Intent Expansion + Domain Decomposition + Knowledge Graph
- **Intent Expansion:** topic ke peeche buyer ki asli chaah kya hai (paisa kamana, time bachana, dard hatana, status) — product wahi chaah bechega, topic nahi.
- **Domain Decomposition:** topic ko tukdo me todna — sub-topics, buyer types, problems, outcomes, objections (kyun nahi kharidega), myths (galat dharanayein).
- **Knowledge Graph Mapping:** in tukdo ka map — kaunsi problem kis outcome se judi hai, kahan gap hai jahan koi product nahi hai. Yahi map aage product ki structure banega.
- **Output:** Intent Map + Knowledge Graph + Buyer Problem List (sabse bade dard upar).
- **Gate:** kam se kam ek aisi problem mili jo (a) asli hai, (b) buyer uske liye paisa deta hai, (c) hum solve kar sakte hain?

### Phase 2 — Demand + Economics Gate (sabse important gate)
- **Demand check:** log is problem ko search kar rahe hain? Competitor ke paas bik raha hai? Reviews me log kya maang rahe hain?
- **Economics check:** price kya chalega × kitne buyer realistically milenge − banane/bechne ka kharcha (gateway ~2% + GST, refund buffer, ad cost agar lage) = bachega kya? ₹99–100 wale product par paid ads ka hisaab alag se lagega — organic pehle, ads baad me.
- **Output:** GO / GO-SMALLER / NO-GO verdict, numbers ke saath (har number ka source).
- **Gate:** GO mila tabhi product banega. NO-GO = topic band, Radar se agla topic. *Ye gate hi sabse zyada paisa aur time bachata hai.*

### Phase 3 — Competitor Teardown (nichod ke)
Har bade competitor par ye sab, saboot ke saath:
- Product kaisa hai, kya-kya hai usme, kya kami hai
- Price, offer, bundle, refund policy
- Bik raha hai ya nahi (reviews ki ginati, rating, listing ki umar)
- Customer kahan se laata hai — Instagram content, ads (Meta Ad Library se public ads), SEO, affiliates
- Content kaisa banata hai — hooks, format, kitni baar post karta hai
- **Reviews aur complaints — sona yahi hai:** log kis baat par khush hain, kis par gussa. Wahi gussa hamari USP hai.
- Competitor ki galtiyan aur kya improve ho sakta hai
- **Output:** Competitor Register + Gap List (jo koi nahi kar raha, wahi hum karenge).
- **Gate:** hamara product competitor se *alag aur behtar* kyun hai — ek line me keh sakte hain?

### Phase 4 — USP + Product Blueprint
- **USP lock:** ek line — "ye product X ke liye Y problem ko Z tareeke se solve karta hai, jo baaki nahi karte."
- **Worth rule:** price ₹100 hai to customer ka kaam ₹1,000 ka hona chahiye. Har chapter/section ko is kasauti par tolna — "ye padhkar buyer ka kya fayda hua?"
- **Structure:** placements, lining, flow — Knowledge Graph (Phase 1) se seedha structure banta hai, andaz se nahi.
- **Look lock:** design system (rang, font, spacing, animation/sticker style) — product, landing page aur content teeno par ek hi pehchan.
- **Output:** Product Blueprint + Design Lock.
- **Gate:** blueprint padhkar lagta hai ye bikne layak aur ₹1,000-worth hai?

### Phase 5 — Sample / Pilot Gate
- Poora product banane se pehle **chhota sample** (ek chapter / ek module / demo) asli buyers ko dikhana.
- Sawaal sirf do: (1) "Ye mile to price doge?" (2) "Kya samajh nahi aaya / kya kami lagi?"
- **Pass line pehle se tay** (jaise Shopkeeper pilot: 10 me se kam se kam 6 bole "haan, paisa dunga").
- **Gate:** pilot PASS tabhi full build. FAIL = blueprint sudhaaro ya topic band. *Ye gate "perfect product banaya, koi kharidne wala nahi" wali galti rokta hai.*

### Phase 6 — Full Product Build
- Phase-wise **Skill & Library Register** se verified experts/skills/libraries lagenge (register §5 me hai) — kaunsi cheez kab, kahan, kaise use hogi, pehle se likha hua.
- Build ke saath-saath **Source Register** chalega: har fact, har number, har image ka source — taaki kuch bhi bhoolna ya copy hona possible na ho.
- Product interactive aur jeevant hoga: sahi placements, saaf lining, look/aesthetic, jahan kaam aaye wahan animation/stickers/examples — ghonch-ponch nahi, har cheez ka kaam hona chahiye.
- **Output:** Full product v1 + Source Register complete.
- **Gate:** product apne Blueprint (Phase 4) se milta hai? Worth rule pass?

### Phase 7 — QA + Vulnerability Audit + Score Gate
- **QA checklist:** spelling, numbers ka words+digits+math triple-match, har link/button, har page/section, mobile par dikhna, file khulna.
- **Vulnerability audit:** jaan-bujh kar product todne ki koshish — galat dawe, copyright risk, plagiarism check, fact-check (har claim ka grade), health/finance type ke dawo par extra sakhti.
- **Score Gate:** product ko 100 me score. Gate se neeche = launch nahi (gate number Phase 2 me tay hoga).
- **Output:** QA Report + Vuln Report + Score. Har finding FIXED / PARTIAL / NOT FIXED status ke saath.
- **Gate:** score gate ke upar + koi bada vuln khula nahi.

### Phase 8 — Brand + Listing + Landing Page
- **Brand ecosystem:** ek master brand website jahan saare products rehte hain (Shopkeeper wala faisla) — har naya product wahi judta hai, pehchan ek rehti hai.
- **Landing page:** SEO + GEO (AI search me bhi dikhe) ke saath, curiosity banane wala copy, saaf price, saaf refund policy.
- **Listing rule:** *jahaan buyer hai, wahi list karo* — har jagah list karna galti hai (har jagah support/refund/tax ka bojh).
- **Delivery test:** khud ek test order karke dekhna — payment se product milne tak poora raasta chalta hai ya nahi. Bina test order ke launch nahi.
- **Output:** Live listing + landing page + test-order proof.
- **Gate:** test order PASS + page mobile par sahi + price/refund saaf dikh raha hai?

### Phase 9 — Content Engine + Profile Setup
- **Profile setup:** Instagram/Facebook brand profile — bio, highlights, pinned posts, link — sab brand lock ke hisaab se.
- **Content Multiplication:** ek research/product se kai format — Reels, Shorts, carousel, Pinterest pin, SEO blog page. Ek mehnat, paanch raaste.
- **Har content ka kaam tay:** hook (pehle 3 second), curiosity, virality ka chance, aur aakhir me product ki taraf ishara. Content "viral hoga" ki guarantee nahi — system chance badhata hai, result market deta hai.
- **Interaction guardrails:** comments/DM ke aam sawaal auto-jawab theek; complaint, refund, payment dispute **auto nahi** — founder ke paas escalate hoga.
- **Output:** Content calendar + pehla batch tayyar + profile live.
- **Gate:** content Score Gate pass + profile dekhkar bade brand jaisa lage?

### Phase 10 — Launch + Campaigns
- **Pehle organic:** content se pehli sales, pehle reviews. Ads tabhi jab conversion prove ho.
- **Metrics Gate:** kitna conversion aaya, kitne refund hue, ek customer laane ka kharcha kitna — numbers Phase 2 wali line se milaye jayenge.
- **Ads (founder ki haan ke baad):** campaign banna, chalna, roz analysis — kaunsa ad chal raha, kaunsa band karna hai. Budget bina founder ki haan ke nahi badhega.
- **Output:** Launch report (phone par ek page) + campaign numbers.
- **Gate:** metrics line ke upar = scale. Neeche = sudhaar (Phase 11 loop) ya band.

### Phase 11 — After-Sales + Finance + Learning Loop
- **Support:** delivery problem, sawaal, refund — sab ka register, har case ka status.
- **Reviews/testimonials:** khush buyer se review maangna system ka kaam — yahi agle buyer ko lata hai.
- **Finance OS:** har product ka alag P&L — bikri, ad kharcha, gateway fees, refund, GST record. Phone par ek line: kaunsa product sach me kama raha hai.
- **Cross-product comparison:** saare products ki growth ek saath — kaun jeet raha, kaun mar raha, paisa kahan lagana hai.
- **Learning loop band karna:** is product ki har galti/seekh Mistake Register me, har number Experiment Log me — agla product yahin se shuru hoga.
- **Agla product:** Radar OS ki nayi list + is product ke buyers ki maang (Voice-of-Customer) se agla topic sujhana.
- **Gate:** round closure — har item VERIFIED ya BLOCKED (real wajah ke saath). Koi item bina status ke round band nahi hota.

---

## 3. OS modules — system ke 11 dimaag

Pipeline (§2) kaam ka raasta hai; ye modules wo taakat hain jo har phase me kaam karti hain. Founder ke faisle (2026-11-28) se **sab 11 blueprint me included hain** — activation ka order §6 me hai (Tier 3 wale jeetne wale product ke baad chalu honge, kyunki technology jitni zyada, tootne ke point utne zyada).

### 3.1 Learning OS — system ka asal dimaag
- **Kaam:** Mistake Register + Lesson Library + Decision Log. Har galti, correction aur result likha jata hai; naya product shuru hone se pehle ye list auto-check hoti hai.
- **Saboot ki ye kaam karta hai:** Trader Reset ki 92 findings, Shopkeeper ki seekh — ye pehle se registers me padi hain, bas ab har naye product par apne-aap lagengi.
- **Output:** "Pichli galtiyan jo is baar nahi hongi" checklist, har product ki shuruaat me.

### 3.2 Audience Asset OS — apni list, apni taakat
- **Kaam:** followers Meta ki property hain; email/WhatsApp list apni property hai. Har buyer aur har interested insaan list me judta hai, taaki agla product usi list par free me launch ho.
- **Tools (Shopkeeper research me verified ADOPT):** listmonk (email list + campaign), Umami (website analytics).
- **Output:** badhti hui apni list + har launch par "kitne logo tak free me pahunche" ka number.

### 3.3 Trend & Opportunity Radar OS — topic laane wala
- **Kaam:** Instagram, YouTube, Google Trends, Gumroad/Amazon bestsellers, Reddit/Quora ke sawaal — lagatar scan karke **Opportunity Score** wali ranked list: demand kitni, competition ka gap kahan, price kya chal raha, banana kitna aasan.
- **Output:** hafte ki Top-5 opportunity list, score ke saath. Founder topic de ya na de, system ke paas hamesha agla topic tayyar rahega.

### 3.4 Experiment OS — andaz nahi, data
- **Kaam:** price (₹99 vs ₹149), cover, hook, landing page — har cheez ka chhota test. Har test ka hypothesis aur result Experiment Log me likha jata hai, taaki wahi test dobara na ho aur agli baar pichla data bole.
- **Output:** "kya chala, kya nahi chala" ki pakki list.

### 3.5 Content Multiplication OS — ek mehnat, paanch raaste
- **Kaam:** ek research/product se Reels + Shorts + carousel + Pinterest pin + SEO blog page. Har format usi platform ke hisaab se, brand lock ke andar.
- **Output:** ek product = poora content bank, hafto ka calendar ek baar me.

### 3.6 Finance OS — paisa kahan gaya, kahan aaya
- **Kaam:** har product ka alag P&L — bikri, ad kharcha, gateway fees (~2% + GST), refund, GST record. CA ke liye saaf register.
- **Output:** phone par ek line per product — "ye product is mahine itna kama raha hai."

### 3.7 Security + Backup OS — account gaya to sab gaya, isliye
- **Kaam:** saare accounts ka 2FA register, har file ka backup + version history, Instagram/payment account par dikkat aaye to recovery plan pehle se likha hua.
- **Output:** "kya kahan hai, kaise wapas milega" ki ek saaf list.

### 3.8 Compliance Watch OS — niyam badle to pata chale
- **Kaam:** har product ke naam ka trademark check (brand clearance), Meta ads policy aur platform rules par nazar, competitor ki price/page badle to alert.
- **Tool (Shopkeeper research me verified):** changedetection.io.
- **Output:** rule badalte hi chhota alert — "ye badla hai, is product par asar padega."

### 3.9 Score Gate OS — feeling se nahi, number se faisla
- **Kaam:** product, content, landing page — har cheez ko 100 me score. Gate se neeche = launch nahi, chahe kitni jaldi ho. (ClothLab wala 90-gate niyam, poore system par.)
- **Output:** har deliverable ke saath score + kya kam raha, uski list.

### 3.10 Localization OS — jeeta hua product duniya bhar
- **Kaam:** jo product India me chala, uska English/global version, wahan ki currency me price, wahan ke buyer ke hisaab se examples.
- **Activate kab:** Tier 3 — koi product pehle yahan jeete, tab. Founder ka worldwide goal yahin se poora hota hai.

### 3.11 Community + Voice-of-Customer OS — buyer hi agla product batata hai
- **Kaam:** buyers ka group, unke reviews/comments/shikayatein mine karke agla product aur sudhaar. Repeat buyer sabse sasta customer hota hai.
- **Activate kab:** Tier 3 — pehle buyers aayein, tab.

---

## 4. Founder ki report — phone par ek page

Har hafte (ya launch ke time roz) founder ko sirf ye milega:
- **Bikri:** is hafte kitne order, kitne paise
- **Kharcha:** ads + fees + refund
- **Conversion:** kitne dekhe, kitno ne kharida
- **Top content:** kaunsa content sabse zyada chala
- **Ek next action:** system agla kya karega
- **Founder ke faisle:** jo sirf founder de sakta hai — ek tap haan/naa

Lambi file nahi. Number bina source ke nahi.

---

## 5. Technology & Skills Register

### 5.1 Pehle se verified tools (Shopkeeper OSS research, 2026-11-20 — 130 tools asli pages par check hue)
| Kaam | Tool | Status |
|---|---|---|
| Email list + campaign | listmonk | ADOPT (Phase 9 ke liye) |
| Website analytics | Umami | ADOPT (Phase 9 ke liye) |
| Competitor/policy page change alert | changedetection.io | ADOPT |
| Survey / pilot feedback | Formbricks | ADOPT |
| Automation backbone | n8n / Activepieces | Pipeline map me ADOPT |
| PDF banana | WeasyPrint, Pandoc | ADOPT (use me hai) |
| PDF QA (blank page, cross-ref) | pdfplumber, pikepdf | ADOPT |
| Research papers par sawaal-jawab (page number ke saath) | PaperQA2 | ADOPT |
| Spelling/style check | Vale, Harper | ADOPT |

### 5.2 REJECTED — naam yaad rakho, dobara mat uthana
- **PyMuPDF** — sabse powerful, par AGPL licence commercial kaam me phansata hai. REJECT.
- **Unofficial WhatsApp tools** — ban risk. REJECT (sirf official route).
- **YouPI PG** ("free Razorpay alternative" wali viral reels) — third-party, UPI-only, khud ke README me "experimental, not NPCI/bank-approved". REJECT. Payment route: Razorpay/PayU (~2% + GST) — founder accepted.

### 5.3 Naye tools — abhi UNVERIFIED
Is blueprint me koi naya tool verified nahi maana jayega. Jab koi naya tool chahiye hoga: GitHub par asli page check (stars, aakhiri update, licence) → chhota test → ADOPT / TEST / REJECT register me entry → tab use. Bina iske koi tool system me nahi ghusega.

### 5.4 Skills map — pehle se bane hue skills jo is system me lagenge
- **Research:** competitor_research, trend_intelligence, last30days_research, wide_research
- **Product/Design:** website_design_craft, typography_craft, ecommerce_uiux, humanizer_writing, logo_brand_design, brand_name_clearance
- **Content:** content_strategy, shortform_scripting, growth_playbook, social_creative_skills, animation_craft, motion_graphics
- **Sales/Growth:** monetization_readiness, analytics_experimentation, aeo_geo_audit, discoverability_packaging
- **Quality:** deliverable_quality_gate, round_closure, validate_first_pasted_directive, web_quality_audit, impeccable_audit
- **Gap (baad me banenge, abhi TO BUILD):** Voice-of-Customer mining skill, per-product P&L register template, Opportunity Score sheet. Ye blueprint ke baad ke kaam hain, abhi bane nahi hain — UNVERIFIED.

---

## 6. Implementation roadmap — blueprint se asal system tak

Blueprint DESIGNED hai. System IMPLEMENT karne ka raasta, stage by stage — har stage ka apna gate:

- **Stage A — Pehla pilot product isi system se.** Blueprint ko pehli baar ek asli chhote product par chalana (Phase 0–11). Yahi system ka asal test hai — kagaz par perfect system bhi pehle product par hi seekhta hai. *Founder ka kaam: pehla topic chunna (ya Radar ki list se pick karna).*
- **Stage B — Automation backbone jodna.** Stage A me jo kaam haath se hue, unhe n8n/Activepieces + listmonk + Umami se jodna, taaki doosra product pehle se tez bane.
- **Stage C — Tier 3 activation.** Localization + Community tab, jab koi product sach me bikne lage. Jeete bina scale wale OS chalana kharcha hai, taakat nahi.

Har stage ke baad Learning OS update hoga — system har product ke saath smarter, yahi is blueprint ka asal vaada hai.

---

## 7. Honest limits — jo ye system bhi nahi kar sakta

1. **Zero mistake ki guarantee nahi.** Gates mistake pakadte hain, par market me utra product hamesha kuch naya sikhata hai. Isliye pilot + score gate + learning loop hai.
2. **Viral ya sales ki guarantee nahi.** System chance kai guna badhata hai; result buyer aur market tay karta hai.
3. **Low price par ads mushkil hai.** ₹99–100 ke product par ad cost nikaalna kathin hai — isliye organic pehle, ads metrics gate ke baad.
4. **Accounts founder ko hi connect karne honge** (Instagram, payment, WhatsApp) aur ads ka paisa founder ki haan se lagega. System bina haan ke paisa nahi kharchega.
5. **Health/finance jaise dawo par extra sakhti lagegi** — fact-check aur legal nazar ke bina aisa product launch nahi hoga.
6. **Ye blueprint hai, chalta hua system nahi.** State: DESIGNED. IMPLEMENTED tab kahenge jab Stage A ka pehla product is pipeline se guzar jayega.

---

## 8. Is blueprint ki apni round-closure checklist

| # | Item | Status | Saboot / wajah |
|---|---|---|---|
| 1 | Founder ki har maangi hui cheez blueprint me hai | VERIFIED | §9 coverage map — har point ke saamne section number |
| 2 | Dono validation rounds ke corrections shamil hain | VERIFIED | §9 coverage map |
| 3 | Koi fake verified claim nahi | VERIFIED | §5.3 — naye tools UNVERIFIED likhe hain; verified sirf wahi jo 2026-11-20 research me hue |
| 4 | Honest limits saaf likhe hain | VERIFIED | §7 |
| 5 | Founder ke kaam sirf 3, saaf likhe hain | VERIFIED | §0 |
| 6 | System IMPLEMENTED hai | BLOCKED | Wajah: founder ka Stage A GO + pehla topic pick baaki hai. Blueprint banana hi is round ka kaam tha. |
| 7 | Naye gap-skills bane hain | BLOCKED | Wajah: §5.4 me TO BUILD likhe hain — Stage A ke saath banenge. |

---

## 9. Coverage map — founder ne jo bola, wo kahan hai

| Founder ki baat (2026-11-20) | Blueprint me kahan |
|---|---|
| Topic do, system khud research kare worldwide, agents ke saath | Phase 0–1, Radar OS §3.3 |
| Har kaam ke liye best skills/experts/resources/libraries, GitHub se | §5 register + Rule 2, 4 |
| Kaunsi cheez kab/kahan/kaise use hogi — phases ka roadmap | §2 pipeline + §5.1 |
| Intent expansion, domain decomposition, knowledge graph mapping | Phase 1 |
| Exhaustive research, autonomous scope discovery | Phase 1–3, Radar OS |
| Competitor teardown — product, price, bik raha ya nahi, ads, content, customer kaise laata hai, galtiyan, improvements | Phase 3 |
| Product sundar, launchable, useful — ₹100 ka product ₹1,000 ka kaam kare | Phase 4 worth rule |
| File/reference management — kabhi bhoolna nahi | Phase 6 Source Register + Learning OS |
| Instagram launch bade brand ki tarah — profile, content, hooks, virality, interaction, campaigns | Phase 9–10 |
| Listing har jagah, connectivity/logic/automation | Phase 8 (sahi rule ke saath: jahaan buyer hai wahi) |
| Website/landing page, SEO, GEO | Phase 8 |
| Curiosity banane wala content, product ki look/animation/stickers | Phase 4, 6, 9 |
| Minimal report | §4 |
| Competitor analysis lagatar, products ki aapas me tulna, growth comparison | Phase 11 + Compliance Watch OS |
| Trending product research karke naya product banana | Radar OS + Phase 11 |
| Universal system + SEO/growth testing + QA/backend engineering | §1 rules + Phase 7 + Experiment OS |
| Validation round 1: demand/economics gate, pilot, legal/copyright, unit economics, kill/scale numbers, after-sales | Phase 2, 5, 7, 10, 11 |
| Validation round 2: Learning, Audience, Radar, Experiment, Multiplication, Finance, Security, Compliance, Score Gate, Localization, Community OS | §3.1–3.11 (sab included — founder faisla 2026-11-28) |
