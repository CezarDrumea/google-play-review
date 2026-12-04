# Restricted content, impersonation and IP

Sources (fetched 2026-12-04):
- https://support.google.com/googleplay/android-developer/answer/9878809 (Child Endangerment)
- https://support.google.com/googleplay/android-developer/answer/9878810 (Inappropriate Content)
- https://support.google.com/googleplay/android-developer/answer/16302250 (Age-Restricted Content and Functionality)
- https://support.google.com/googleplay/android-developer/answer/9876821 (Financial Services)
- https://support.google.com/googleplay/android-developer/answer/9877032 (Real-Money Gambling, Games, and Contests)
- https://support.google.com/googleplay/android-developer/answer/9878877 (Illegal Activities)
- https://support.google.com/googleplay/android-developer/answer/9876937 (User Generated Content)
- https://support.google.com/googleplay/android-developer/answer/9878878 (Health Content and Services)
- https://support.google.com/googleplay/android-developer/answer/13607354 (Blockchain-based Content)
- https://support.google.com/googleplay/android-developer/answer/13985936 (AI-Generated Content)
- https://support.google.com/googleplay/android-developer/answer/9888374 (Impersonation)
- https://support.google.com/googleplay/android-developer/answer/9888072 (Intellectual Property)
- https://support.google.com/googleplay/android-developer/answer/9935326 (News & Magazines)
- https://support.google.com/googleplay/android-developer/answer/11190644 (Android Emoji Policy)

Full Policy text of every page matches the consolidated Developer Program Policy (answer/17190352, "effective October 29, 2026"). Summaries and Key Considerations are page-only overviews; the full policy wins on conflict. Items taken only from them are marked (KC).

---

## Child Endangerment
https://support.google.com/googleplay/android-developer/answer/9878809

**Rules**
- Zero tolerance for child sexual abuse and exploitation (CSAE). Apps that do not prohibit users from creating, uploading or distributing content that facilitates exploitation or abuse of children, including child sexual abuse material (CSAM), are subject to immediate removal.
- No use of apps to endanger children or promote predatory behavior toward children: inappropriate interaction targeted at a child, grooming, sexualization of a minor, sextortion, trafficking.
- Google may report CSAM to the National Center for Missing & Exploited Children (NCMEC).
- Apps that appeal to children but contain adult themes are not allowed (excessive violence, blood and gore; depicting or encouraging harmful and dangerous activities).
- No apps that promote negative body or self image, including apps that depict plastic surgery, weight loss or other cosmetic adjustments for entertainment purposes.
- **Child Safety Standards policy**: applies to **Anonymous Chat, Random Chat, Social, and Dating apps**. They must:
  - Published standards: explicitly prohibit CSAE in publicly accessible standards (terms of service, community guidelines or other public user policy).
  - In-app feedback mechanism: self-certify that users can submit feedback, concerns or reports inside the app.
  - Address CSAM: self-certify that the app takes appropriate action, including removing CSAM, after obtaining actual knowledge of it, per its published standards and relevant laws.
  - Comply with child safety laws: self-certify compliance, including a process to report confirmed CSAM to NCMEC or the relevant regional authority.
  - Child safety point of contact: a designated contact to receive Google Play notifications about CSAE content, able to speak to enforcement and review procedures and take action.
  - Compliance details: answer/14747720.
- (KC) Take appropriate action on all reports of CSAE and CSAM. The page summary says "social and dating apps"; the full policy list (anonymous chat, random chat, social, dating) governs.

**Examples of violations**
- The five predatory behaviors above; child-appealing apps with gore or dangerous activities; entertainment apps depicting cosmetic surgery or weight-loss makeovers.

**Audit signals (heuristic)**
- Any chat, DM, friend/follow, random match, video-call (WebRTC, Agora, Twilio, Sendbird, Stream, CometChat, Firebase chat) or dating feature puts the app in Child Safety Standards scope. Check the public ToS / community guidelines URL for an explicit CSAE ban, an in-app report flow, and that a point of contact is set in Play Console.
- Cartoonish art, mascots or kid-focused listing combined with gore, weapons or risky challenges.
- "Makeover", "surgery", "lose weight" dress-up or simulation games with a young audience.

---

## Inappropriate Content
https://support.google.com/googleplay/android-developer/answer/9878810

**Rules**
- **Sexual content and profanity**: no sexual content or profanity, including pornography and content or services intended to be sexually gratifying; no promoting or soliciting sexual acts for compensation; no content associated with sexually predatory behavior; no non-consensual sexual content.
  - Nudity may be allowed if the primary purpose is educational, documentary, scientific or artistic (EDSA) and it is not gratuitous.
  - Catalog apps (book incl. ebook/audiobook, or video titles within a broader catalog) may carry sexual titles only if all hold: such titles are a minor fraction of the catalog; the app does not actively promote them (they may still appear in history-based recommendations or general price promotions); no child endangerment, porn or illegal sexual content; access by minors to those titles is restricted.
  - Content violating this policy but deemed appropriate in a region may be available in that region only.
- **Hate speech**: no promoting violence or inciting hatred against individuals or groups based on race or ethnic origin, religion, disability, age, nationality, veteran status, sexual orientation, gender, gender identity, caste, immigration status, or any other characteristic associated with systemic discrimination or marginalization. EDSA content related to Nazis may be blocked in certain countries under local law.
- **Violence**: no depicting or facilitating gratuitous violence or other dangerous activities. Fictional violence in a game context (cartoons, hunting, fishing) is generally allowed.
- **Violent extremism**: terrorist organizations and other dangerous organizations or movements that have engaged in, prepared for, or claimed responsibility for violence against civilians may not publish apps for any purpose, including recruitment. No content planning, preparing or glorifying violence against civilians. EDSA content on extremism must provide relevant EDSA context.
- **Sensitive events**: no capitalizing on or insensitivity toward events with significant social, cultural or political impact (civil emergencies, natural disasters, public health emergencies, conflicts, deaths, tragedies). Allowed if the content has EDSA value or intends to alert users or raise awareness.
- **Bullying and harassment**: no apps that contain or facilitate threats, harassment or bullying.
- **Dangerous products**: no facilitating sale of explosives, firearms, ammunition or restricted firearm accessories. Restricted accessories: those enabling simulated or actual automatic fire (bump stocks, gatling triggers, drop-in auto sears, conversion kits) and magazines or belts carrying more than 30 rounds. No instructions for manufacturing explosives, firearms, ammunition, restricted accessories or other weapons, including conversion to automatic or simulated automatic fire.
- **Marijuana**: no facilitating sale of marijuana or marijuana products, regardless of legality.
- **Tobacco and alcohol**: no facilitating sale of tobacco or nicotine products (e-cigarettes, vape pens, nicotine pouches); no encouraging illegal or inappropriate use of alcohol, tobacco or nicotine.
  - Not allowed: depicting or encouraging use or sale to minors; implying tobacco improves social, sexual, professional, intellectual or athletic standing; favorable portrayal of excessive, binge or competition drinking; ads, promotions or prominent featuring of tobacco (ads, banners, categories, links to tobacco-selling sites).
  - May be allowed: limited tobacco sale in food/grocery delivery apps, in certain regions, with age-gating safeguards (such as ID check at delivery); sale of products marketed as nicotine cessation aids with age-gating safeguards.
  - (KC) Provide age-gating safeguards for the sale of alcohol.

**Examples of violations**
- Sexual: nude, blurred or minimally clothed suggestive poses; sex acts or sexualized body parts; sex aids, sex guides, illegal themes and fetishes; profanity, slurs, explicit text or adult keywords in listing or in-app; bestiality; escort services, compensated or "sugar" dating; apps claiming to undress people or see through clothing, even as a prank; creepshots, hidden camera, non-consensual deepfakes, assault content.
- Hate: claiming a protected group is inhuman, inferior or worthy of hate; slurs, stereotypes, claims a group is malicious, corrupt, evil or a threat; encouraging discrimination; promoting hate symbols, flags, insignia, paraphernalia.
- Violence: graphic realistic violence or threats to people or animals; promoting self-harm, suicide, eating disorders, choking games.
- Sensitive events: insensitivity about a real death (suicide, overdose, natural causes); denying a well-documented major tragedy; profiting from an event with no benefit to victims.
- Bullying: bullying victims of international or religious conflicts; extortion or blackmail; public humiliation; harassing victims of a tragedy or their families.
- Marijuana: in-app shopping cart for marijuana; arranging delivery or pickup; selling THC products, including CBD oils containing THC.

**Audit signals (heuristic)**
- Listing text, keywords, screenshots or in-app strings with sexual or profane terms; "x-ray", "undress", "see through clothes", "nudify", face-swap/deepfake features without consent safeguards.
- Dating or companion apps with gift, allowance or "sugar" mechanics.
- E-commerce catalogs containing firearms, ammo, magazines over 30 rounds, auto sears, explosives, vapes, nicotine pouches, THC or CBD-with-THC SKUs; DIY weapon or drug guides.
- Alcohol or grocery delivery without age gate / ID check at delivery.
- Monetized content about current wars, disasters or deaths; hate symbols in assets; realistic gore.

---

## Age-Restricted Content and Functionality
https://support.google.com/googleplay/android-developer/answer/16302250

**Rules**
- Must use the Play Console functionality and tools to block minors (answer/9867159) if the app:
  - Facilitates Real Money Gambling, Games, and Contests (answer/9877032).
  - Has matchmaking or dating as core functionality (answer/16838200). Apps where matchmaking or dating is incidental need not block minors, but must implement appropriate age-gating safeguards that keep minors out of those features.
  - Has as core functionality randomly connecting users to spontaneously communicate with strangers.
  - Has as core functionality anonymous communication where the identity of one or more users is deliberately hidden.

**Examples of violations**
- None listed.

**Audit signals (heuristic)**
- Dating, "meet new people", random video/text chat (Omegle-style), anonymous confession or chat apps, RMG apps: confirm minors are blocked via Play Console, not only an in-app birthdate prompt.
- Social apps with a dating tab or "match" feature: check for an age gate in front of that feature.

---

## Financial Services
https://support.google.com/googleplay/android-developer/answer/9876821

**Rules**
- No apps that expose users to deceptive or harmful financial products and services. Scope: management or investment of money and cryptocurrencies, including personalized advice.
- Comply with state and local regulations for every targeted region (for example, disclosures required by local law).
- Any app with any financial features must complete the **Financial features declaration** form in Play Console.
- **Binary options**: trading binary options is not allowed.
- **Personal loans** (lending to an individual consumer on a nonrecurring basis, not to finance a fixed asset or education): includes personal, payday, peer-to-peer and title loans; excludes mortgages, car loans, revolving credit (credit cards, personal lines of credit).
  - Applies to direct lenders, lead generators, and apps connecting consumers with third-party lenders.
  - App Category must be "Finance" in Play Console.
  - App metadata must disclose: minimum and maximum repayment period; maximum Annual Percentage Rate (APR, generally interest plus fees and other costs for a year, or a similar rate calculated per local law); a representative example of the total cost of the loan (principal plus all fees); a privacy policy comprehensively disclosing access, collection, use and sharing of personal and sensitive data.
  - "Short-term personal loans" (full repayment required in 60 days or less from issue) are not allowed.
  - (KC) Be properly licensed and registered to provide loans in every region where the app is available.
- **Earned Wage Access (EWA)**: access to wages already earned but unpaid. Characteristics: automatic repayment via payroll deduction or autopay, with no interest, penalties or fees if autopay fails; amount limited to wages earned in the current pay period; no interest, only a low flat or percentage fee ("likely in the range of $1–$5 per transaction or 1–5% of the advance"); typically not reported to credit bureaus.
  - Applies to direct providers, lead generators and connectors. Category must be "Finance".
  - Metadata must disclose: repayment terms and conditions; all fees (subscription, transaction, other); representative total-cost example; comprehensive privacy policy.
- **General requirements**: personal loan apps, loan or credit-line facilitators and lead generators, accessory loan/credit apps (loan calculators, loan guides) and EWA apps must not access sensitive data such as photos and contacts. Prohibited permissions:
  - `READ_EXTERNAL_STORAGE`, `READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO`, `READ_CONTACTS`, `ACCESS_FINE_LOCATION`, `READ_PHONE_NUMBERS`, `QUERY_ALL_PACKAGES`, `WRITE_EXTERNAL_STORAGE`.
- Google must be able to connect your developer account to the licenses or documentation proving your ability to provide financial products; more documents may be requested.
- **Country-specific requirements** (personal loans; EWA to the extent applicable). Supplementary documentation goes in the Financial features declaration:
  - **United States**: no personal loans with APR of 36% or higher. Must display maximum APR calculated consistently with the Truth in Lending Act (TILA). Applies to direct lenders, lead generators and connectors.
  - **India**: only apps that submit a license and are on the RBI list "Digital lending apps (DLAs) deployed by Regulated Entities" may submit personal loan apps (guidance: answer/16604194). Platforms facilitating lending by registered NBFCs or banks must say so in the declaration, and prominently disclose the names of all registered NBFCs and banks in the app description.
  - **Indonesia**: apps doing Information Technology-Based Money Lending Services under OJK Regulation No. 77/POJK.01/2016 must submit a copy of a valid license.
  - **Philippines**: financing and lending companies offering loans via Online Lending Platforms (OLP) need a SEC Registration Number and Certificate of Authority (CA) Number from the Philippines SEC (PSEC). Disclose Corporate Name, Business Name, PSEC Registration Number and CA in the app description. Lending-based crowdfunding (for example P2P) must process transactions through PSEC-Registered CF Intermediaries.
  - **Nigeria**: Digital Money Lenders (DML) must complete the FCCPC "Limited Interim Regulatory/Registration Framework and Guidelines for Digital Lending, 2022" and obtain a verifiable FCCPC approval letter. Loan aggregators must provide documentation/certification for digital lending and contact details for every partnered DML.
  - **Kenya**: Digital Credit Providers (DCP) need a Central Bank of Kenya (CBK) license, copy in the declaration; facilitating platforms say so and provide partners' DCP licenses. Only entities in the CBK Directory of Digital Credit Providers are accepted.
  - **Pakistan**: one Digital Lending App (DLA) per Non-Banking Finance Company (NBFC) lender; publishing more risks termination of the developer account and associated accounts. Submit proof of SECP approval. Short-term loan apps are not permitted, with rare exceptions where explicitly permitted by Pakistani law.
  - **Thailand**: rates at or above 15% need a Bank of Thailand (BoT) personal loan / nano finance license or a Ministry of Finance (MoF) Pico-finance license (Pico or Pico-plus). All Thai personal loan listings must show: BoT- or Fiscal Policy Office (FPO)-licensed provider name(s), developer legal entity name, maximum interest rates and all fees. Rates below 15% must also show "This is a non-regulated loan provider under the BoT/FPO".

**Examples of violations**
- The page has an "Examples of common violations" heading with no examples (same in the consolidated policy). Prohibited items above are the effective examples.

**Audit signals (heuristic)**
- Strings or listing: "loan", "cash advance", "payday", "salary advance", "APR", "binary options", "invest".
- Merged manifest (including SDK-contributed entries) in a loan/EWA/loan-calculator app containing any of the eight prohibited permissions. Check `tools:node="remove"` is used where SDKs add them.
- Listing lacks APR, repayment range, total-cost example; repayment terms of 60 days or less; US APR at or above 36%.
- Play Console category not "Finance"; no Financial features declaration; country targeting includes IN, ID, PH, NG, KE, PK, TH without the matching license or listing disclosures.

---

## Real-Money Gambling, Games, and Contests
https://support.google.com/googleplay/android-developer/answer/9877032

**Rules**
- **Gambling apps** allowed in select countries only if the developer completes the Google Play gambling application process, is an approved governmental operator and/or registered licensed operator, and provides a valid operating license in that country for the product type.
  - Allowed product types: online casino games, sports betting, horse racing (where regulated and licensed separately from sports betting), lotteries, daily fantasy sports.
  - Requirements: application process completed; laws and industry standards met in every country; valid license per country or state/territory; no product beyond license scope; under-age use prevented; access blocked outside licensed areas; NOT a paid app and no Google Play In-app Billing; free to download; rated AO (Adult Only) or IARC equivalent; responsible gambling info clearly shown in app and listing.
- **Other real-money games, contests, tournaments**: outside approved gambling apps and pilots, no content or services that let users wager, stake or participate using real money (including in-app items bought with money) to obtain a prize of real-world monetary value. Includes online casinos, sports betting, lotteries, games that accept money and give cash or other real-world-value prizes (except permitted Gamified Loyalty Programs).
- **Other Real-Money Game Pilots**: limited-time pilots in select regions (answer/12918670). The Online Crane Games pilot in Japan ended July 11, 2023; from July 12, 2023 Online Crane Game apps may be listed globally subject to law and requirements (answer/12002615).
- **Gamified Loyalty Programs** (where legal and no extra gambling licensing applies), real-world prizes allowed if:
  - All apps: rewards clearly supplementary and subordinate to a qualifying monetary transaction that is a genuine, separate purchase of goods or services; rewards not purchasable nor tied to prohibited exchange; no part of the transaction is a fee or wager to join; no goods or services priced above usual price.
  - Game apps: rewards awarded and redeemed only on a fixed ratio, documented conspicuously in-app and in public official rules; earning or redemption value may not be wagered, awarded or multiplied by game performance or chance. Chance-based loyalty elements: not allowed.
  - Non-game apps: chance or contest-based rewards allowed if the app publishes official rules in-app; for variable/chance/randomized rewards, discloses odds (fixed-odds programs) or the selection method (others) in the official terms; for drawings or sweepstakes, specifies a fixed number of winners, fixed entry deadline and prize award date per promotion; documents any fixed accrual/redemption ratio conspicuously in-app and in the terms.
  - T&Cs required for both game and non-game loyalty programs.
- **Ads for gambling / RMG** in Play apps allowed only if all hold: (1) app and ad comply with law and industry standards where shown; (2) ad meets local ad licensing; (3) no gambling ad to users known to be under 18; (4) app not in Designed for Families; (5) app does not target under-18s; (6) ads for a Gambling App show responsible gambling info on landing page, listing or in-app; (7) no simulated gambling (social casino, virtual slots); (8) no gambling/RMG support or companion functionality (wagering help, payouts, score/odds/performance tracking, managing participation funds); (9) content does not promote or direct users to gambling/RMG. Accepted Gambling or DFS apps meeting 1-6 may also show such ads.
- **Daily Fantasy Sports (DFS)** allowed only if: US-only distribution, or eligible under the gambling app process for non-US countries; DFS application accepted; laws and standards met; under-age wagering and transactions blocked; free, not paid, no Play In-app Billing; AO or IARC equivalent; responsible gambling info in app and listing; valid license in each US state/territory that requires one; use blocked where unlicensed or where DFS is illegal.
- Must also block minors via Play Console tools (see Age-Restricted Content).

**Examples of violations**
- Games that accept money for a chance to win a physical or monetary prize.
- Menus, tabs, buttons or webviews with a call to action to wager or compete for real money ("BET!", "REGISTER!", "COMPETE!" for a cash prize).
- Apps that accept or manage wagers, in-app currencies, winnings or deposits to gamble for a physical or monetary prize.
- Ads: kids' app showing gambling ads; simulated casino directing users to real-money casinos; sports odds tracker with integrated gambling ads linking to a betting site; gambling ads that look like buttons, icons or interactive elements (Deceptive Ads policy).

**Audit signals (heuristic)**
- Wallet, deposit, withdrawal, cash-out, "prize pool", "entry fee", "tournament", sweepstakes, lottery, odds feeds, payment SDKs (Stripe, PayPal, Razorpay) in game code.
- Google Play Billing library (`com.android.billingclient`) used for deposits or entries in an RMG app (prohibited).
- No geolocation/geofencing checks against licensed jurisdictions; no age verification; content rating not AO.
- Social casino or slot assets plus links, deep links or ad creatives pointing to real-money sites.
- Ad mediation config allowing gambling ad categories in a kids/Families app; odds-tracker apps with betting affiliate links.
- Game loyalty points scaling with score or random draws.

---

## Illegal Activities
https://support.google.com/googleplay/android-developer/answer/9878877

**Rules**
- No apps that facilitate or promote illegal activities.

**Examples of violations**
- Facilitating sale or purchase of illegal drugs.
- Depicting or encouraging use or sale of drugs, alcohol or tobacco by minors.
- Instructions for growing or manufacturing illegal drugs.

**Audit signals (heuristic)**
- Marketplaces or classifieds without drug filters; grow or synthesis guides; delivery of regulated goods without age checks.

---

## User Generated Content
https://support.google.com/googleplay/android-developer/answer/9876937

**Rules**
- UGC: content users contribute that is visible to or accessible by at least a subset of users. Includes specialized browsers or clients that direct users to a UGC platform.
- Must implement robust, effective and ongoing moderation that:
  - Requires users to accept terms of use and/or user policy before creating or uploading UGC.
  - Defines objectionable content and behaviors (consistent with Play policy) and prohibits them in the terms or user policies.
  - Moderates UGC reasonably for its type, including an in-app system for reporting and blocking objectionable UGC and users, and acting on UGC or users where appropriate:
    - Closed user sets (user verification or offline registration, for example a single school or company): in-app reporting of content and users.
    - 1:1 interaction (DMs, tagging, mentions): in-app blocking of users.
    - Publicly accessible UGC (social networks, blogs): in-app reporting of users and content and blocking of users.
    - AR apps: moderation and reporting must cover objectionable AR UGC and sensitive AR anchoring locations (for example military bases, private property).
  - Provides safeguards so in-app monetization does not encourage objectionable behavior.
- **Incidental sexual content** (UGC app primarily non-sexual and not promoting/recommending sexual content) allowed only if all hold:
  - Hidden by default behind filters requiring at least two user actions to fully disable (for example an obfuscating interstitial, or hidden unless "safe search" is disabled).
  - Children (per Families policy) are explicitly prohibited from the app via age screening such as a neutral age screen or a system defined by applicable law.
  - Accurate UGC answers in the content rating questionnaire.
  - Illegal sexual content and child endangerment content are never "incidental".
- Apps whose primary purpose is objectionable UGC, or that end up primarily hosting it or gain a reputation for it, will be removed.

**Examples of violations**
- Promoting sexually explicit UGC, including paid features that mainly encourage sharing objectionable content.
- Insufficient safeguards against threats, harassment or bullying, especially toward minors.
- Posts, comments or photos meant to harass or single out a person for abuse, attack or ridicule.
- Continually failing to address user complaints about objectionable content.

**Audit signals (heuristic)**
- Any posting, comments, profile photos, chat, reviews, live streaming, file sharing, AR placement, or a WebView/client for Reddit-, forum- or social-type sites.
- Check: terms acceptance gate before first post; "Report" on posts, comments and profiles; "Block user" wherever DMs or mentions exist; backend moderation queue or classifier; NSFW blur defaulting on with two-step disable; age screen if NSFW possible.

---

## Health Content and Services
https://support.google.com/googleplay/android-developer/answer/9878878

**Rules**
- No harmful health content and services; comply with applicable laws and regulations.
- **Health and medical apps** (health features or information, or apps accessing health data to support non-health features) must also follow Privacy, Deception and Device Abuse policies, plus:
  - **Health apps declaration** on App content page (Monitor & Improve > Policy > App content) in Play Console (all developers in scope).
  - Privacy policy link in the Play Console field and a link or text in-app; active, public, non-geofenced URL, no PDFs, non-editable. With in-app disclosures it must fully cover access, collection, use and sharing of personal and sensitive data (beyond the Data safety section). Runtime-permission features need prominent disclosure and consent.
  - Do not request permissions not needed for core functionality; remove unused permissions. In-scope health permissions are listed in answer/13996367.
  - Non-health apps that access health data (insurance, games using activity data) are in scope; the link between core function and health data must be clear and the privacy policy must reflect the limited use.
  - No misleading or potentially harmful health or medical functionality.
  - Apps needing external hardware (for example blood glucose monitors) must disclose it in the description and not imply they work without it.
  - Apps using device sensors (for example camera) for health functions must state device compatibility in the description (for example which models support oximetry).
  - Regulated medical devices must be declared as such (answer/14738291) and are labeled "Medical Device" on Google Play; proof of approval, clearance or certification on request. All other health/medical apps must state in the description that the app is "not a medical device and does not diagnose, treat, cure, or prevent any medical condition."
  - Apps must remind users to consult a healthcare professional for medical advice, diagnosis or treatment.
  - Government-affiliated health apps: submit proof of eligibility via the Advance Notice Form (answer/6320428).
  - Contact tracing / health status apps: select "Disease Prevention and Public Health" in Play Console and submit the advance notice form.
  - Human subjects research apps: informed consent (parent/guardian for minors); IRB or equivalent ethics approval unless exempt; proof on request.
- **Health Connect data** is personal and sensitive user data under the User Data policy, with additional requirements in the Permissions policy (answer/9888170).
- **Prescription drugs**: no facilitating sale or purchase without a prescription.
- **Unapproved substances**: no promoting or selling unapproved substances, regardless of claimed legality.
- **Health misinformation**: no misleading health claims that contradict medical consensus or can cause harm.
- **Payments, clinical services**: transactions for regulated clinical services should not use Google Play's billing system (answer/10281818).

**Examples of violations**
- Unapproved substances: items on Google's prohibited pharmaceuticals and supplements list (answer/9217430); ephedra; hCG for weight loss/control or promoted with anabolic steroids; supplements with active pharmaceutical or dangerous ingredients; claims a product is as effective as prescription drugs or controlled substances; non-approved products implied to prevent, cure or treat a disease; products under government or regulatory action or warning; names confusingly similar to unapproved or controlled substances. Reference: legitscript.com.
- Misinformation: vaccines alter DNA; advocacy of harmful unapproved treatments; conversion therapy; claims an app or product "cures cancer".

**Audit signals (heuristic)**
- Health Connect (`androidx.health.connect`, `android.permission.health.*`), `BODY_SENSORS`, `ACTIVITY_RECOGNITION`, BLE medical device profiles, camera-based heart rate / SpO2: declaration, privacy policy and permission minimization needed.
- Description missing the "not a medical device..." disclaimer, consult-a-professional reminder, hardware requirement or supported device list.
- Privacy policy hosted as a PDF, geofenced, or editable doc.
- Pharmacy or supplement storefronts without prescription checks; telehealth or clinic payments routed through Play Billing.
- Listing claims like "cure", "clinically proven", "replaces medication".

---

## Blockchain-based Content
https://support.google.com/googleplay/android-developer/answer/13607354

**Rules**
- Blockchain-based content = tokenized digital assets secured on a blockchain.
- **Crypto exchanges and software wallets**: purchase, holding or exchange of cryptocurrencies should go through certified services in regulated jurisdictions. Comply with regulations in every targeted region; do not publish where prohibited. Google may request compliance or licensing documents. Country requirements: answer/16329703.
- **Cryptomining**: no on-device mining. Apps that remotely manage mining are allowed.
- **Tokenized Digital Assets (TDA)**: apps that sell or let users earn TDAs must declare this in the Financial features declaration (App Content page). In-app products representing a TDA must be marked as such in the product details. Do not promote or glamorize potential earnings from playing or trading.
- **NFT gamification**: gambling apps integrating TDAs such as NFTs must complete the gambling application process. Other apps (not eligible gambling apps or pilots): nothing of monetary value may be accepted for a chance at an NFT of unknown value; purchased NFTs should be consumed or used in-game to enhance experience or progress; NFTs must not be used to wager or stake for prizes of real-world monetary value (including other NFTs).

**Examples of violations**
- Selling NFT bundles without disclosing specific contents and values.
- Pay-to-play social casino games (for example slots) that reward NFTs.

**Audit signals (heuristic)**
- SDKs: web3j, WalletConnect/Reown, ethers/viem in a WebView, Solana/TON SDKs, custodial exchange APIs; mining libraries or native binaries (xmrig-style), sustained background CPU work.
- "Play-to-earn", "earn crypto", APY or profit claims in listing or onboarding.
- Mystery boxes or gacha yielding NFTs bought with money; NFTs as wager stakes.
- In-app products for tokens without the TDA flag; no Financial features declaration.

---

## AI-Generated Content
https://support.google.com/googleplay/android-developer/answer/13985936

**Rules**
- AI-generated content = content created by generative AI models from user prompts. Examples: text-to-text chatbots where chatting is a central feature; images or video generated from text, image or voice prompts.
- Apps generating content with AI must comply with all Play policies, including prohibiting and preventing generation of Restricted Content (for example content facilitating child exploitation or abuse) and content enabling Deceptive Behavior.
- Must contain in-app user reporting or flagging so users can report or flag offensive content to developers without exiting the app. Developers should use reports to inform content filtering and moderation.
- Best-practice resources: answer/16353813.

**Examples of violations**
- None listed.

**Audit signals (heuristic)**
- SDKs or endpoints: Firebase AI Logic / Vertex AI, Gemini (`com.google.ai.client.generativeai`), OpenAI, Anthropic, Stability, Replicate, fal, on-device LLMs (MediaPipe LLM, llama.cpp).
- Check every AI output surface (chat bubble, generated image, avatar) for an in-app Report/Flag action; check prompt and output safety filters; check for undress, deepfake or sexual-image generation paths (also Inappropriate Content).

---

## Impersonation
https://support.google.com/googleplay/android-developer/answer/9888374

**Rules**
- No apps that mislead users by impersonating someone else (another developer, company, entity) or another app. Do not imply a relationship with or authorization by someone that does not exist. Avoid icons, descriptions, titles or in-app elements that mislead about such relationships.
- (KC) Accurately represent your developer identity, ownership and the app's primary purpose; do not coordinate with others to mislead users, especially for political or social content.
- FAQ: answer/16341334.

**Examples of violations**
- Developer name implying an official relationship with Google when none exists.
- Icons and titles falsely implying a relationship: national emblem suggesting government affiliation; a business's copied logo suggesting it is the official app.
- Titles and icons so similar to existing products that users may be misled: a popular crypto website's logo as the icon; a famous TV show's character and title.
- Falsely claiming to be the official app of an established entity (for example "Justin Bieber Official" without rights).
- Apps violating the Android Brand Guidelines.

**Audit signals (heuristic)**
- Title, developer name or package name containing third-party brands, "Official", government agency names, bank or exchange names, "Google", "Android" used as a brand.
- Icons using national emblems, flags with seals, other companies' logos, the Android robot used outside brand guidelines.

---

## Intellectual Property
https://support.google.com/googleplay/android-developer/answer/9888072

**Rules**
- No apps or developer accounts infringing IP (trademark, copyright, patent, trade secret, other proprietary rights). No apps that encourage or induce infringement.
- If you have written permission to use third-party IP (brand names, logos, graphic assets) in the app or listing, contact the Google Play team (answer/6320428) before submission to avoid rejection.
- **Copyright**: no infringing content; modified copyrighted content may still violate; you may be asked for evidence of rights. Safest approach is original content, including in demos of functionality.
- **Encouraging infringement**: no apps inducing copyright infringement; review your app for this before publishing.
- **Trademark**: no unauthorized use of identical or similar marks likely to cause confusion about source; may lead to suspension.
- **Counterfeit**: no selling or promoting counterfeit goods (marks identical or substantially indistinguishable from another's, passed off as genuine).
- Complaints: DMCA copyright procedure, counterfeit notice, trademark complaint form (after contacting the developer).

**Examples of violations**
- Copyright: album, game or book cover art; marketing images or artwork from movies, TV, games, comics, cartoons, music videos; college and pro sports team logos; public figures' social media photos or professional images; fan art indistinguishable from the original; soundboards of copyrighted clips; full reproductions or translations of non-public-domain books.
- Encouraging infringement: streaming apps letting users download local copies of copyrighted content without authorization; apps encouraging streaming and downloading of copyrighted music and video, including via listing description or screenshots.

**Audit signals (heuristic)**
- `res/drawable`, `assets/`, and listing screenshots containing movie posters, game art, sports logos, celebrity photos, album covers.
- Soundboards, ringtone or wallpaper apps with franchise content; ebook apps bundling copyrighted books.
- Video/music downloaders (YouTube, social video), torrent clients, IPTV players with bundled channel lists, "free movies" claims.
- Marketplaces selling "replica" or "1:1" goods.

---

## News & Magazines
https://support.google.com/googleplay/android-developer/answer/9935326

**Rules**
- All News & Magazine apps must declare themselves in Play Console and complete a self-declaration.
- An app is a News & Magazine app if it declares itself "News" or "Magazine" in Play Console, or lists in the "News and Magazine" category and describes itself as "news" or "magazine" in title, icon, developer name or description. More: answer/10523915.
- Must: give the source (original publisher or author) of each article; update content regularly (no static content); give clear, easy access to up-to-date contact information; give clear information about publishing sources of third-party content (for example aggregators); provide an in-app content preview before purchase if membership or subscription is required; not have affiliate marketing or ad revenue as primary purpose.

**Examples of violations**
- None listed beyond the requirements.

**Audit signals (heuristic)**
- RSS/aggregator apps without per-article source/author; scraped articles; bundled static article JSON.
- No contact screen or outdated contact details; paywall without free preview.
- Ad density or affiliate links dominating article views.
- Category News & Magazines or "news" in title without the Play Console declaration.

---

## Android Emoji Policy
https://support.google.com/googleplay/android-developer/answer/11190644

**Rules**
- All apps must support the latest version of Unicode Emoji when running on Android 12+.
- Apps using default Android Emoji with no custom implementation already comply.
- Apps with custom emoji implementations, including third-party libraries, must fully support the latest Unicode version on Android 12+ within 4 months after new Unicode Emoji are released.

**Examples of violations**
- None listed.

**Audit signals (heuristic)**
- Custom emoji rendering: bundled emoji fonts (`androidx.emoji2:emoji2-bundled`, legacy `emoji-bundled`), image-based emoji sets (Twemoji, vanniktech emoji, custom sprite sheets), custom keyboards or chat SDK emoji pickers. Check library version supports the current Unicode Emoji release.
