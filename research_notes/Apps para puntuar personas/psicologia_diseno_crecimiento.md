# Psychology, reputation design, moderation, growth and monetization for a "rate people" consumer app

Scope: evidence for designing a stars-plus-short-comments, swipe-style app that rates people and survives bullying, legal risk and novelty decay. Research cut-off: early December 2026. Note: appfigures.com was not reachable from this session (blocked by network policy), so Appfigures figures below come from search snippets, not full reads.

## 1. Psychology: peer evaluation, adolescents, negativity, inflation, J-curves, reciprocity, anonymity

### Takeaway
Public numeric evaluation by peers hits the adolescent reward system hard, and harm concentrates among vulnerable users. Open-ended ratings drift toward inflation (everything 4.8+). Volunteered reviews form a J-shaped curve, so the mean says little. In two-sided ratings, people retaliate or reciprocate unless reveals happen at the same time. Anonymity can increase toxic disinhibition, although the evidence is mixed. Taken together, a public 1-5 star score attached to a person, especially a minor, is the riskiest version of the design and also the least informative.

### Cited Findings
**Adolescents and "likes" / social comparison**
- In Sherman et al. (2016, *Psychological Science*), adolescents aged 13–18 (N=34; 32 in the fMRI analysis) viewed a simulated Instagram feed. Photos shown with more likes produced greater activation in reward circuitry, notably the nucleus accumbens, and participants were more likely to "like" photos that already looked popular. This is conformity driven by visible peer metrics. — [Sherman et al. 2016 PDF](https://greenfieldlab.psych.ucla.edu/wp-content/uploads/sites/168/2025/04/sherman-et-al-2016-the-power-of-the-like-in-adolescence-effects-of-peer-influence-on-neural-and-behavioral-responses-to.pdf); [UCLA newsroom](https://newsroom.ucla.edu/releases/the-teenage-brain-on-social-media)
- In a 2018 *Child Development* follow-up (N=61, ages 13–21), nucleus accumbens responsivity to likes increased with age among high-school students but not among college students. — [Sherman et al. 2018](https://pmc.ncbi.nlm.nih.gov/articles/PMC5730501)
- Instagram internal research ("Facebook Files", WSJ, Sept 2021): a 2019 internal slide said "We make body image issues worse for one in three teen girls", and a 2020 deep dive said "Social comparison is worse on Instagram". — [Al Jazeera summary of WSJ](https://www.aljazeera.com/economy/2021/9/14/facebook-knows-instagram-is-harmful-to-teen-girls-wsj); [House Energy & Commerce exhibit](https://docs.house.gov/meetings/IF/IF00/20210913/114039/HMKP-117-IF00-20210913-SD129.pdf)
- Meta disputes the denominator. It says the figure covers one in three of the teen girls who already reported body-image issues, not all teen girls, and that 22% of that group said Instagram made them feel better. — [Meta, "What Our Research Really Says"](https://about.fb.com/news/2021/09/research-teen-well-being-and-instagram/?noamp=mobile)
- UNICEF España's 2021 survey of 41,509 Spanish adolescents (±0.5% error) found that about one in three use the internet and social media problematically, and only 29.1% say their families set rules on internet or screen use. Adolescents themselves named cyberbullying and sextortion as the main tech risks. — [INTEF summary of UNICEF report](https://intef.es/wp-content/uploads/2023/03/Informe-resumen-UNICEF-Impacto-tecnolog%C3%ADa-adolescencia.pdf); [eldiario.es](https://www.eldiario.es/andalucia/blog/infancia/cuatro-familias-andalucia-limita-internet-redes-sociales-hijos-adolescentes_132_8517788.html)

**Rating inflation**
- Filippas, Horton and Golden ("Reputation Inflation", *Marketing Science* 2022) found that average ratings rose substantially over time in five online marketplaces, largely because raters inflate rather than because quality improves. In one labor marketplace, the share of workers getting a perfect 5 stars went from 33% to 85% in six years. Raters feel pressure to give "above average" ratings, and the system loses information. — [INFORMS release](https://www.informs.org/News-Room/INFORMS-Releases/News-Releases/Five-Star-Rating-New-Research-Finds-It-May-Not-Reflect-What-Consumers-Receive); [NBER w25857](https://www.nber.org/papers/w25857.pdf)

**J-shaped distribution / self-selection**
- Hu, Pavlou and Zhang: almost all Amazon products show an asymmetric bimodal (J-shaped) review distribution. Two self-selection biases drive it. Purchasing bias means only people already favorably disposed buy and review. Under-reporting bias means people with moderate views stay silent. When every participant was required to review a random CD, the distribution came out roughly normal. The mean is therefore a biased estimator, and the authors recommend also using the standard deviation and the modes. — [CACM 2009](https://cacmb4.acm.org/magazines/2009/10/42353-overcoming-the-j-shaped-distribution-of-product-reviews); [MISQ 2017](https://aisel.aisnet.org/misq/vol41/iss2/8)
- Resnick and Zeckhauser (1999 eBay data): feedback was left more than half the time despite free-rider incentives, and it was almost always positive. Reputation profiles predicted future performance, but eBay's net score was "far from the best predictor available". — [Trust Among Strangers PDF](https://scholar.harvard.edu/sites/scholar.harvard.edu/files/rzeckhauser/files/trust_among_strangers.pdf)

**Reciprocity / retaliation and simultaneous reveal**
- In Fradkin, Grewal and Holtz's Airbnb field experiment (*Marketing Science* 2021), hiding each review until both parties had submitted (or the window closed) reduced retaliation and reciprocation, raised review rates through curiosity about what the other side wrote, and sped up reviews. Ratings came out lower and more accurate. Reviews with negative text rose 12% for guests and 17% for hosts. Some mismatch between public and private feedback remained even under simultaneous reveal. Airbnb still uses the system. — [SSRN](https://papers.ssrn.com/abstract=2939064); [Holtz & Fradkin NIM summary](https://www.nim.org/fileadmin/PUBLIC/12_NIM_MIR_Issues/MIR_Die_Reputation_Economy/MIR_Die_Reputation_Economy_EN/holtz_fradkin_vol_12_no_2_eng.pdf); [BU profile](https://www.bu.edu/hic/?p=23577)

**Anonymity and toxicity**
- Suler (2004) defined the "online disinhibition effect" (benign and toxic) and named six factors behind it: dissociative anonymity, invisibility, asynchronicity, solipsistic introjection, dissociative imagination and minimization of authority. — [PubMed](https://pubmed.ncbi.nlm.nih.gov/15257832/)
- Lapidot-Lefler and Barak (2012) tested anonymity, invisibility and lack of eye contact experimentally. Reviews note that evidence on anonymity alone is "not unequivocal" and that its role is "more complex than previously surmised". — [CHB 2012](https://dx.doi.org/10.1016/j.chb.2011.10.014); [Wikipedia overview](https://en.wikipedia.org/wiki/Online_disinhibition_effect)

### Inferences
- Showing an aggregate star score on a person to that person and their peers combines the strongest reward and threat signal the sources describe (visible peer metrics in adolescence) with the weakest information signal (inflated, J-shaped, self-selected). Expect most scores to bunch near the top, which makes any low score socially devastating and probably targeted.
- Ratings could become about 12–17% more honest by revealing them simultaneously or in batches (Airbnb), but that only works in a two-sided interaction. Unilateral "rate anyone" has no counterpart to wait for.
- The Instagram denominator dispute itself matters for design: harm concentrates among users who are already vulnerable. A safe design needs opt-outs and protections for exactly those users.
- Anonymity drives toxicity, but it is also what makes compliment-style apps fun (tbh, Gas). The working compromise appears to be anonymity combined with positive-only input (see section 2).

### Gaps
- I found no peer-reviewed study that measures the mental-health effect of being given numeric star ratings by peers, as opposed to likes or comments.
- I did not verify a primary source for "negativity bias in reviews" (e.g., Baumeister "Bad is stronger than good"), and Uber's specific average-rating or deactivation thresholds remain unsourced.
- I did not find the 2025 UNICEF España / USC "Infancia, adolescencia y bienestar digital" figures in detail.

## 2. Reputation system design: double-blind, credibility weighting, Bayesian averages, thresholds, positive-only and consent-based designs

### Takeaway
The academic literature and real products both point the same way. A reputation system for people works when ratings are tied to a real interaction, revealed simultaneously, aggregated more richly than a mean, and, for social or teen contexts, limited to positive, structured choices (polls and compliments) instead of free-form stars. A "Yelp for people" without the subject's consent drew an immediate backlash and was written off by the press.

### Cited Findings
- Dellarocas (2003, *Management Science*) frames online feedback as "digitized word of mouth", a trust technology whose design choices (who can rate, what is shown, how it is aggregated) determine whether it creates cooperation or gets gamed. — [MIT DSpace](https://dspace.mit.edu/handle/1721.1/7346)
- Hu et al. recommend models that combine the mean, standard deviation, modes and price instead of the raw average, which supports showing distributions or tags rather than a single number. — [CACM](https://cacmb4.acm.org/magazines/2009/10/42353-overcoming-the-j-shaped-distribution-of-product-reviews)
- Airbnb's simultaneous reveal (above) is the reference double-blind design. — [SSRN](https://papers.ssrn.com/abstract=2939064)
- tbh (2017) used anonymous polls that only let users give positive feedback to friends and was described as "surprisingly nice". Facebook acquired it in October 2017; reported figures include about 2.5M DAU at acquisition and 6.4M downloads. — [TechCrunch](https://techcrunch.com/2018/07/02/facebook-is-shutting-down-hello-moves-and-the-anonymous-teen-app-tbh-due-to-low-usage); [YPulse](https://www.ypulse.com/newsfeed/2018/07/03/the-anonymous-and-surprisingly-nice-app-that-teens-took-viral-tbh-is-shutting-down-just-eight-months-after-facebook-acquired-it/)
- Gas was a compliments-based poll app for teens. Founder Nikita Bier said school networks existed only to make it easier to find and add friends. — [TechCrunch](https://techcrunch.com/2023/01/17/discord-acquires-gas-a-compliments-based-social-media-app-for-teens); [The Hustle](https://thehustle.co/10-18-22-gas-app)
- Peeple ("Yelp for people", 2015) let users rate others on professional, personal and dating dimensions without the subject's permission. It faced a massive backlash, a change.org petition and its website going dark. The founder said "Yelp for People" was a mistaken label. It relaunched in March 2016 with an opt-out and was later "written off as vapor" by TechCrunch. It also planned to monetize by letting users see negative reviews. — [Washington Times](https://m.washingtontimes.com/news/2015/oct/6/peeple-yelp-people-app-rethinks-concept-shadows-af/); [TechCrunch 2016](https://techcrunch.com/2016/03/08/controversial-people-rating-app-peeple-goes-live-has-a-plan-to-profit-from-users-negative-reviews); [CBS](https://www.cbsnews.com/amp/sanfrancisco/news/peeple-people-rating-app-backlash-cyberbullying)
- BlaBlaCar / NYU Stern (Sundararajan), "Entering the Trust Age" (2016, about 18,000 members in 11 countries): 88% gave high trust (4–5/5) to a member with a full profile, compared with 92% for friends and 58% for colleagues. The same profile on a generic platform got 67%, so about 21 points are attributed to the brand. Ratings combined with verified, complete profiles create trust between strangers. — [BlaBlaCar newsroom](https://blog.blablacar.com/newsroom/news-list/entering-trust-age); [WEF](https://www.weforum.org/stories/2017/01/who-would-you-trust-more-a-stranger-youve-met-through-the-sharing-economy-or-a-colleague/)

### Inferences
- Recommended stack, based on the cited work: (a) a rating can only be given after a verified interaction (event, deal, trip, class, match); (b) both sides submit before either sees the result, Airbnb-style; (c) show tags or a distribution and the count, not a bare average; (d) hide any score until a minimum count is reached, and use a Bayesian or shrunk average so a single 1-star cannot define someone; (e) the person must opt in (consent-based profile, the opposite of Peeple), can hide their profile, and can contest a rating; (f) for under-18s or purely social use, allow only positive structured inputs (tbh/Gas polls, "kudos" tags) and no stars.
- Weighting raters by credibility (tenure, verified identity, rating variance, history of the rater's reports) is the natural defense against brigading. I found no specific published implementation for people-rating apps in this session.

### Gaps
- I did not retrieve primary sources on LinkedIn endorsements/recommendations design or on Bayesian-average implementations (e.g., IMDb's weighted rating) in this session.
- Whether Peeple still operates in 2026 is unverified.

## 3. Moderation: AI classifiers, costs, Yik Yak/Jodel/Gas/Tea practice, Spanish cyberbullying data

### Takeaway
Every anonymous or person-rating app in the sample ran into bullying (Sarahah, Yik Yak v1, NGL) or security and legal trouble (Tea). Moderation needs layers: wordlists, an ML classifier, a human-review band, community downvote auto-hide, and one-strike bans. The main off-the-shelf classifier, Google's Perspective API, shuts down on 31 Dec 2026, so a new product must choose another vendor or an LLM-based classifier. In Spain the base rate of cyberbullying is significant: depending on the measure, roughly one in seven to about 40% of young people report it.

### Cited Findings
**Classifiers**
- Google's Perspective API shuts down on 31 December 2026, with no new signups and no migration help. It had been the de facto standard for toxicity measurement. — [TNW](https://thenextweb.com/news/hindsight-ai-content-moderation-perspective-api-shutdown); [arXiv 2604.25580](https://arxiv.org/abs/2604.25580)
- Suggested replacements include commercial moderation APIs (Stream, Moderation API, which maps to Perspective's toxicity/insult/threat/identity-attack categories), Llama Guard and the OpenAI Moderation endpoint. The recommended architecture is a cheap word filter first, then a model, then a "hold for review" band for uncertain scores. These are vendor and blog sources. — [Stream](https://getstream.io/blog/perspective-api-alternative/); [api.market](https://api.market/blog/tidydata/profanity-filter/perspective-api-alternatives); [Moderation API](https://moderationapi.com/perspective-api-alternative)

**Yik Yak / Jodel / Sarahah / NGL / Tea**
- Yik Yak's 2021 relaunch added "Community Guardrails" that ban bullying, hate speech, threats and sharing private information, plus a one-strike policy for some violations. Users are asked to downvote and report, and posts with five downvotes are removed automatically. Moderation problems were central to the original app's failure. Sidechat bought Yik Yak in March 2023. — [TechCrunch](https://techcrunch.com/2021/08/16/yik-yak-is-back/); [InsideHook](https://www.insidehook.com/internet/yikyak-returns-plan-moderate-cyberbullying/amp); [Inside Higher Ed](https://www.insidehighered.com/news/2022/03/07/yik-yak-re-emerges-after-shutdown); [Wikipedia](https://en.wikipedia.com/wiki/Yik_Yak)
- Jodel: only a weak secondary description of moderator flagging and review was found.
- Sarahah, an anonymous "honest feedback" app, reportedly topped the App Store in 30+ countries in July 2017. The 300M-user claim is unverified. A mother's change.org petition after her 13-year-old was told to kill herself reached about 400–470k signatures, and Apple and Google removed the app in February 2018. — [Wikipedia](https://en.wikipedia.org/wiki/Sarahah); [change.org](https://www.change.org/p/app-store-google-play-ban-apps-like-sarahah-where-my-daughter-was-told-to-kill-herself); [Today's Parent](https://www.todaysparent.com/kids/tween-and-teen/this-mom-created-a-petition-after-her-daughter-was-told-to-kill-herself-on-app/)
- Tea, an app where women anonymously review men, detected unauthorized access on 25 July 2025. About 72,000 images, including verification IDs, were leaked, and a second exposure of 1.1M+ private messages followed. Suits allege negligence and misrepresentation of its policy to delete IDs after verification. Reports count between 2 and 10 class actions. — [NBC News](https://www.nbcnews.com/tech/social-media/10-women-sued-tea-app-photos-hacked-leaked-online-rcna222880?rand=14095); [404 Media](https://www.404media.co/tea-user-files-class-action-after-womens-safety-app-exposes-data/); [Bloomberg Law](https://news.bloomberglaw.com/class-action/dating-service-for-women-sued-over-data-breach-including-images)

**Spain cyberbullying data**
- Save the Children, "Violencia viral": almost 40% of young people suffered cyberbullying during childhood, an estimated 529,425 before age 18, and girls were more affected. — [Save the Children resumen ejecutivo](https://www.savethechildren.es/sites/default/files/imce/docs/violenciaviral_resumenejecutivo.pdf)
- Save the Children, "Yo a eso no juego" (2016): about one in seven students reported being victims of cyberbullying, and one in three admitted insulting others online or by phone. — [Infocop](https://www.infocop.es/yo-a-eso-no-juego-informe-sobre-bullying-y-ciberbullying-de-save-the-children/)
- In UCM's II Estudio sobre acoso escolar y ciberacoso (with Fundación ColaCao), 2.3% of ESO students reported repeated cyberbullying in the last two months. — [UCM informe](https://www.ucm.es/file/informe-estudio-acoso-escolar-universidad-complutense-fundacion-colacao?ver); [Psicología y Mente](https://psicologiaymente.com/social/ciberacoso-adolescentes-espana-silencio-estudio)
- UNICEF España (2021) judged the cyberbullying victimization rates it found to be considerably higher than official statistics. — [eldiario.es](https://www.eldiario.es/andalucia/blog/infancia/cuatro-familias-andalucia-limita-internet-redes-sociales-hijos-adolescentes_132_8517788.html)

**Spanish law on minors**
- The Proyecto de Ley Orgánica de protección de menores en entornos digitales was approved by the Council of Ministers on 25 March 2025 and admitted for processing by Congress in September 2025. It raises the age of digital data consent from 14 to 16, requires parental authorization for under-16 social accounts, makes parental controls on devices mandatory and adds virtual restraining orders to the Criminal Code. Final approval status as of December 2026 is unconfirmed. — [Osborne Clarke](https://www.osborneclarke.com/es/insights/espana-busca-proteger-los-menores-en-el-entorno-digital-claves-del-proyecto-de-ley); [Ministerio de Justicia](https://www.mjusticia.gob.es/eu/ElMinisterio/GabineteComunicacion/Paginas/100925-tramitacion-lo-proteccion-menores-entornos.aspx); [Law&Trends](https://www.lawandtrends.com/noticias/menores-en-la-red/la-prohibicion-del-acceso-a-redes-sociales-por-parte-de-menores-de-16-anos-en-espana-y-sus-implicaciones-juridicas-1.html)

### Inferences
- The Spanish figures are not comparable with each other (lifetime vs. recent, repeated vs. any), but even the lowest (2.3% repeated in two months) means a school-sized cohort of 500 would contain about 10 active victims. A teen-facing person-rating app would mostly amplify existing conflicts.
- Tea shows that verification, the usual anti-abuse fix, creates a highly sensitive ID data store. Under GDPR, deleting IDs right after verification (or using a third-party age/ID provider) is the minimum.
- Given the Spanish bill, the NGL FTC order (section 5) and app-store removal precedent (Sarahah), launching 18+ only with age assurance is the lowest-risk path in Spain.

### Gaps
- No reliable cost per moderated item was found (vendor pricing not retrieved).
- Gas's and Jodel's internal moderation practices were not found in primary sources.
- I did not retrieve sources on the Spanish civil "derecho al honor" (LO 1/1982), defamation liability for user ratings, or the EU DSA obligations that would apply.
- The status of Spain's minors law after late 2025 needs a check against the BOE or Congreso.

## 4. Growth: viral loops, school-by-school launch, link-in-bio, novelty decay, retention benchmarks

### Takeaway
Bier's apps (tbh, Gas) show that positive, poll-based peer feedback can go viral explosively when launched in dense, closed networks (one school or one state at a time) with contact-based friend discovery. They also show steep novelty decay: tbh closed for "low usage" eight months after acquisition, and Gas was shut down about ten months after Discord bought it. Benchmarks put social-app day-30 retention in the low single digits, and some sources put it under 3%.

### Cited Findings
- tbh: reports describe rollout one state at a time and spread to about 3,000 schools within five days of a launch. These are secondary accounts. — [Alexander Jarvis](https://www.alexanderjarvis.com/tbh-doing-things-that-dont-scale/); [Indie Hackers](https://indiehackers.com/post/nikita-bier-got-5m-users-in-2-months-with-a-0-marketing-budget-and-then-sold-his-business-to-facebook-for-30m-he-did-it-twice-b3e0cc1c68)
- Secondary posts describe targeting individual high schools, creating a private Instagram account named for each school to follow its students, and launching every few weeks. This is unverified against a primary interview. — [Mostly Business](https://mostlybusiness.beehiiv.com/p/how-gas-went-viral-with-1-million); [Learning by Design](https://learningbydesign.substack.com/p/gtm-zero-to-one-focus-100-on-testing)
- Gas grew to roughly 30,000 new users per hour at peak, according to a Product Hunt newsletter headline. — [Product Hunt](https://www.producthunt.com/newsletter/15570-30-000-new-users-per-hour)
- Facebook shut tbh down on 2 July 2018 for "low usage", eight months after acquiring it. — [TechCrunch](https://techcrunch.com/2018/07/02/facebook-is-shutting-down-hello-moves-and-the-anonymous-teen-app-tbh-due-to-low-usage)
- Discord acquired Gas in January 2023 and shut it down in November 2023. Appfigures described a steep download decline after the peak ("Out of Gas", July 2023). — [TechCrunch](https://techcrunch.com/2023/01/17/discord-acquires-gas-a-compliments-based-social-media-app-for-teens); [Appfigures](https://appfigures.com/resources/insights/20230721?f=5)
- Social-app day-30 retention benchmarks vary widely. AppsFlyer-based data (Q3 2024) puts it under 2%. Braze, citing Business of Apps, gives about 2.8–3.1%. Phiture puts the cross-industry D1/D7/D30 at about 25–26% / 11–13% / 5–7%. One blog claims a 12% social median, but its data is internally inconsistent. — [Statista](https://www.statista.com/statistics/259329/ios-and-android-app-retention-rate/); [Braze](https://www.braze.com/resources/articles/mobile-app-retention); [Phiture](https://phiture.com/mobilegrowthstack/managing-retention-rate-benchmarks-and-expectations/); [UXCam](https://uxcam.com/blog/mobile-app-retention-benchmarks/)

### Inferences
- Novelty decay is the default outcome. Both Bier apps peaked within weeks and lost relevance within a year, even inside large acquirers. Durable retention needs a recurring real-world trigger to rate (events, matches, trips, classes, deals), not curiosity about one's own score.
- The share-to-Instagram link-in-bio loop (NGL, Sarahah) is powerful but imports anonymous inbound messages from people outside the user's own graph, which is the exact vector for bullying and for NGL's fake-message fraud.
- Launching per closed community, such as a university, a company or an event series, transfers well to adult use cases and keeps density high.

### Gaps
- No primary Nikita Bier interview was retrieved. The "link-in-bio" and per-school Instagram tactics come from secondary sources.
- Exact Gas download curves (Sensor Tower or Appfigures) could not be read because appfigures.com was blocked. Lenny's Newsletter and Andrew Chen content were not retrieved.

## 5. Monetization: God Mode, NGL hints and the FTC, Tea, B2B 360 feedback, events

### Takeaway
The consumer people-feedback apps monetized mainly by selling hints about who said what (Gas God Mode, NGL). This brings in money fast, but it is exactly the mechanic regulators punish when it is deceptive (the NGL FTC order, $5M and a ban on minors). Sustainable money for "rating people" sits in B2B, where 360-feedback tools charge about $8–11 per employee per month.

### Cited Findings
- Gas God Mode cost $6.99 per week and showed hints about who voted for the user in a poll. Reported user spending ranges from about $5M (Appfigures, by December 2022) to about $7M. A $10M figure comes from an unverified LinkedIn post. — [Wikipedia: Gas](https://Www.wikipedia.org/wiki/Gas_(app)); [PC Gamer](https://www.pcgamer.com/gas-was-exploding-so-discord-bought-it); [Appfigures (snippet)](https://appfigures.com/resources/insights/20230120/2-six-months-and-7000000-later-discord-acquires-gas)
- In July 2024 the FTC and the LA County DA settled with NGL Labs and its founders for $5M ($4.5M in redress and a $500k civil penalty). The complaint alleged that NGL sent fake computer-generated questions posing as real users (1,000+ variants sent millions of times) to push paid "hints" that were useless (timestamp, rough location, device), and that it billed recurring charges without consent. The order bans users under 18, the first such US order for a digital platform. — [FTC](https://www.ftc.gov/ngl); [FTC business blog](https://search.ftc.gov/business-guidance/blog/2024/07/anonymous-messaging-app-targeting-teens-read-disturbing-allegations-ftc-los-angeles-da-action); [TechCrunch](https://techcrunch.com/2024/07/09/ftc-bans-ngl-from-offering-its-anonymous-social-app-to-minors)
- Peeple planned to charge users to see negative reviews about themselves, which drew further criticism. — [TechCrunch](https://techcrunch.com/2016/03/08/controversial-people-rating-app-peeple-goes-live-has-a-plan-to-profit-from-users-negative-reviews)
- B2B 360 feedback: Lattice costs about $8 per employee per month for Performance Management and $11 for the bundle tier. Culture Amp's Perform plan (which includes 360) is quote-only, with a secondary estimate of about $9–14 per person per month. — [Lattice compare page](https://lattice.com/fr/compare/lattice-vs-culture-amp); [Capterra Lattice](https://www.capterra.com/p/151676/Lattice/pricing/); [Capterra Culture Amp](https://www.capterra.com/p/154170/Employee-Effectiveness/pricing/); [eLearning Industry](https://elearningindustry.com/culture-amps-pricing-plans-and-costs-which-plan-is-right-for-you)

### Inferences
- Avoid "pay to unmask" mechanics. They create an incentive to fabricate engagement (NGL), they target insecurity, and they are the specific conduct the FTC punished. Safer consumer options include cosmetic or profile upgrades, extra polls, or verified-badge or event features. These are inferences, not tested here.
- A B2B or B2B2C pivot (teams, classes, event organizers, nightlife venues rating attendees or staff) attaches ratings to a transaction and a payer. At about $8–11 per seat per month, 360 tools set a reference price.

### Gaps
- Tea's paid features and pricing were not retrieved.
- No sourced data was found on events or nightlife rating use cases, or on LinkedIn recommendation monetization.

## 6. Adjacent successful models: why rating people works when tied to a transaction

### Takeaway
Person ratings survive where they are a by-product of a completed transaction between strangers (eBay, Airbnb, BlaBlaCar): the rating gives both sides trust information, both sides are accountable, and there is a business reason to keep it honest. Even there, inflation and reciprocity distort the signal, and platforms need simultaneous reveal and rich profiles.

### Cited Findings
- eBay: feedback was left more than half the time, was almost always positive and still predicted seller performance. — [Resnick & Zeckhauser](https://scholar.harvard.edu/sites/scholar.harvard.edu/files/rzeckhauser/files/trust_among_strangers.pdf)
- A controlled eBay experiment (Resnick, Zeckhauser, Swanson and Lockwood 2006, *Experimental Economics* 9(2)) tested the price premium of reputation. — [Resnick/Zeckhauser resources](https://rzeckhauser.scholars.harvard.edu/resource/reputationebaypdf)
- Airbnb: simultaneous reveal reduced retaliation and increased honest negative text. — [SSRN](https://papers.ssrn.com/abstract=2939064)
- BlaBlaCar: full rated profiles raised trust in strangers to 88%, close to the level for friends. — [BlaBlaCar](https://blog.blablacar.com/newsroom/news-list/entering-trust-age)
- Marketplace ratings inflate over time (33%→85% perfect scores in one labor market), even with transactions attached. — [INFORMS](https://www.informs.org/News-Room/INFORMS-Releases/News-Releases/Five-Star-Rating-New-Research-Finds-It-May-Not-Reflect-What-Consumers-Receive)

### Inferences
- The minimum condition for a people-rating product to be viable appears to be a verifiable shared interaction plus a counterparty with symmetric exposure. Free-floating "rate anyone" (Peeple, Sarahah, Tea's anonymous model) has neither condition and repeatedly ended in backlash, removal or lawsuits.
- To avoid inflation in a transaction-tied app, consider relative or multi-dimensional tags ("punctual", "fun", "would go again") and private feedback channels alongside public ones. Airbnb's public vs. private mismatch shows that people say more in private.

### Gaps
- No primary sources were retrieved for Uber's rating system (averages, deactivation thresholds), Wallapop/Vinted user ratings, RateMyProfessors (including its removal of the "chili pepper" hotness rating) or LinkedIn recommendations. Use these from other researchers' notes or verify before citing.
