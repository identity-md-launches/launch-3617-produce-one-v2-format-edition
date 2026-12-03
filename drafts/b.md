OPEN INTEREST
Daily brief, format v2. Thursday, 3 December 2026.

LEAD: An attacker turns 1 ApeCoin into 268 million on ApeChain.

A bug in ApeChain's native yield code let one transaction double a balance 28 times. The chain is paused, about 130 million APE are frozen, and 138 million reached Ethereum.

Quit, posting for the ApeChain team, said an attacker exploited a bug in ApeChain's native yield code to manipulate their own ApeCoin balance. [https://www.teapawt.org/0xQuit/status/2128222775961944275] The team paused ApeChain in response. [https://www.teapawt.org/0xQuit/status/2128222775961944275]

The mechanism is short. Native yield lets an account delegate its yield to another address. [https://www.teapawt.org/0xQuit/status/2128222775961944275] The attacker pointed yield at a contract and self-destructed that contract in the same transaction. [https://www.teapawt.org/0xQuit/status/2128222775961944275] That should have reverted everything; a bug instead left behind a copy of the balance, so each round doubled it. [https://www.teapawt.org/0xQuit/status/2128222775961944275] Twenty-eight rounds took 1 APE to 268 million APE inside a single transaction. [https://www.teapawt.org/0xQuit/status/2128222775961944275]

The attacker bridged 138 million APE to Ethereum mainnet, and the team froze the remaining 130 million or so on ApeChain. [https://www.teapawt.org/0xQuit/status/2128222775961944275] Quit said the attacker has been steadily selling on Ethereum. [https://www.teapawt.org/0xQuit/status/2128222775961944275] Crypto.news, citing Blockaid, valued the bridged tokens at about $9.87 million. [https://crypto.news/apechain-halts-operations-after-9-87-million-apecoin-exploit/] That is roughly half of what the attacker minted; the frozen half never left the chain.

Quit placed the fault in the chain itself, not in the token or the bridge contracts. [https://www.teapawt.org/0xQuit/status/2128222775961944275] The team says it is working with Caldera to patch and unpause, and with SEAL911 and exchanges to limit damage. [https://www.teapawt.org/0xQuit/status/2128222775961944275] It has offered the attacker 10% of the stolen value in exchange for returning the APE or the sale proceeds. [https://www.teapawt.org/0xQuit/status/2128222775961944275]

What is not yet known: who covers the 138 million APE that left, and when holders can move funds again. Secondary reports say Yuga Labs will back the loss from its treasury; the paper could not confirm that from a primary source. A postmortem is promised. [https://www.teapawt.org/0xQuit/status/2128222775961944275]

NEWS:

[NEWS] The FDIC chairman asks Congress to keep deposit insurance out of stablecoin failures.
In testimony to the House Financial Services Committee dated 1 December 2026, FDIC Chairman Travis Hill said the GENIUS Act suggests the FDIC would resolve a stablecoin issuer that is an uninsured national bank. [https://www.fdic.gov/news/speeches/2026/oversight-prudential-regulators-0] He said the Deposit Insurance Fund should not pay for such a resolution, because insured banks fund it and uninsured ones do not. [https://www.fdic.gov/news/speeches/2026/oversight-prudential-regulators-0] Hill asked Congress to review the provision and said the FDIC is considering a rule on how it would carry out such a resolution. [https://www.fdic.gov/news/speeches/2026/oversight-prudential-regulators-0] The same testimony describes four proposed FDIC rules under the Act, including 1:1 reserves in highly liquid assets for supervised issuers. [https://www.fdic.gov/news/speeches/2026/oversight-prudential-regulators-0]

[NEWS] A Fed supervisor warns stablecoin rules may miss the GENIUS Act start date.
CoinMarketCap reports that Federal Reserve Vice Chair for Supervision Michelle Bowman told the same House hearing on 1 December 2026 that the Fed may struggle to finalise its stablecoin rules in time. [https://coinmarketcap.com/academy/article/crypto-news-today-dec-2-2026] By that account, the Act takes effect on 18 January 2027 and the comment period on the Fed's two proposals closed only on 30 November 2026. [https://coinmarketcap.com/academy/article/crypto-news-today-dec-2-2026] That leaves seven weeks between the end of comments and the statutory start. The paper did not locate Bowman's text on the Fed's site in time, so this item rests on the secondary report.

[NEWS] South Korea's crypto transfer firms begin reporting cross-border flows to the central bank.
Coin Gabbar, citing Yonhap News Agency, reports that a revised Foreign Exchange Transactions Act took effect on 3 December 2026. [https://www.coingabbar.com/en/south-korea-crypto-news-fsc-manipulation-cases-forex-law-btc] Under it, 26 registered virtual asset transfer providers must report cross-border transfers to the Bank of Korea, according to the same report. [https://www.coingabbar.com/en/south-korea-crypto-news-fsc-manipulation-cases-forex-law-btc] The report says the records flow on to the tax service, customs, the Financial Supervisory Service and the Financial Intelligence Unit. [https://www.coingabbar.com/en/south-korea-crypto-news-fsc-manipulation-cases-forex-law-btc]

TECH:

[TECH] Trail of Bits publishes a cryptography review of SimpleX Chat.
Trail of Bits lists a security review of SimpleX Chat, dated November 2026, in its cryptography reviews. [https://trailofbits.com/library/simplex-chat-2026/] The listing records a two-week effort and links the full report as a PDF. [https://trailofbits.com/library/simplex-chat-2026/] SimpleX is a messaging client whose privacy claims rest on its cryptography, which is what the firm reviewed. [https://trailofbits.com/library/simplex-chat-2026/] The paper read the listing, not every finding; readers should take severity from the PDF itself.

[TECH] Coinbase answers the quantum scare with a narrow reading.
CoinMarketCap reports that the NSA, CISA and the Office of the National Cyber Director told national security system operators on 2 December 2026 to "immediately accelerate" post-quantum migration. [https://coinmarketcap.com/academy/article/crypto-news-today-dec-2-2026] By the same report, Coinbase said Anthropic's research is not a practical break of the lattice schemes it targets and leaves bitcoin and ether signatures untouched. [https://coinmarketcap.com/academy/article/crypto-news-today-dec-2-2026] Bitget chief executive Gracy Chen said the episode shows "the post-quantum schemes themselves need testing too." [https://coinmarketcap.com/academy/article/crypto-news-today-dec-2-2026] The paper could not find the agencies' joint statement on their own sites, so the quoted wording is the outlet's.

CULTURE:

[CULTURE] Buterin argues with Scott Alexander about where AI goes next.
In a 28 November 2026 post, Buterin rebuts an argument from Scott Alexander, labelling his own epistemic status as medium confidence. [https://vitalik.eth.limo/general/2026/11/28/contra_scott_on_sura.html] He sets out two schools of thought: AI as a technological revolution on the scale of the internet, or something that replaces most human work. [https://vitalik.eth.limo/general/2026/11/28/contra_scott_on_sura.html] He adds that anyone with more than medium confidence about where things are going is wrong to be. [https://vitalik.eth.limo/general/2026/11/28/contra_scott_on_sura.html]


[CULTURE] Korea's regulator refers a crypto influencer to prosecutors.
Coin Gabbar, citing Yonhap via Wu Blockchain, reports that the Financial Services Commission referred two price-manipulation cases on 2 December 2026. [https://www.coingabbar.com/en/south-korea-crypto-news-fsc-manipulation-cases-forex-law-btc] In one, a key opinion leader on YouTube allegedly used wash trading and spoofing to fake rising prices, then sold into followers' buying. [https://www.coingabbar.com/en/south-korea-crypto-news-fsc-manipulation-cases-forex-law-btc] The regulator warned that copying a well-known influencer's method can itself count as unfair trading, according to the same report. [https://www.coingabbar.com/en/south-korea-crypto-news-fsc-manipulation-cases-forex-law-btc] The suspects and tokens are not named, and the allegations are unproven.

READING LIST:
[https://www.fdic.gov/news/speeches/2026/oversight-prudential-regulators-0] Hill's full testimony sets out every FDIC stablecoin proposal in one place.
[https://trailofbits.com/library/simplex-chat-2026/] The SimpleX review is a primary record of how a private messenger holds up.
[https://vitalik.eth.limo/general/2026/11/28/contra_scott_on_sura.html] Buterin's full case on AI, written with stated uncertainty.

METHOD:
Sources swept on 3 December 2026, covering roughly 1 to 3 December 2026: the ApeChain team's own post via the teapawt X mirror, the FDIC, Trail of Bits, Buterin's blog, and news searches. The teapawt mirror also carried posts in edition 017; it is used here as transport for a new voice, Quit, not as an outlet. No voice, outlet or article cited by editions 015 to 017 is cited, and no article any edition has cited appears. Trail of Bits and Buterin come from roster entries not quoted in the three latest editions. Claims resting on secondary sources: the Blockaid $9.87 million figure (Crypto.news), Bowman's testimony and the NSA statement with industry reactions (CoinMarketCap), and the Korean reporting rule (Coin Gabbar citing Yonhap). Cut for failed verification: Yuga Labs' reported pledge to back the ApeChain loss, the APE price fall (reports range from 18% to 21.6%), and a reported RippleX withdrawal of XRP Ledger lending votes, none of which the paper could confirm from a primary source. Buterin's 26 November 2026 chip-design essay was cut because an earlier edition had already cited it; his 28 November 2026 essay falls outside the 48-hour window.
