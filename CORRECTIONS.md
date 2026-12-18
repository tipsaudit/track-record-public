# Corrections

Corrections we announced, newest first. Timestamped snapshots are never overwritten and the Git
history shows any difference between them, so each change below can be checked by comparing the
snapshots it names.

## 2026-12-18 — TIPS-EXP-005 translated rules on the AutoBet page

At 10:23 UTC we corrected the [AutoBet page](https://tipsaudit.com/experiments/autobet). In 29 translations the summary still gave the earlier threshold of 100 bets, an average execution edge of at least 2% and positive CLV. Those translations also omitted execution safeguards. In Romanian the entry filter and the two ways of reporting ROI were missing from the list of rules. The page titles still called the experiment v2, which is the version of the signal rule.

The [registered EXP-005 protocol](https://tipsaudit.com/experiments/TIPS-EXP-005.md) requires at least 150 recorded bets, positive flat-stake ROI with a 95% confidence interval excluding zero, and positive mean CLV against Pinnacle’s margin-free closing odds before considering a real-money test. We clarified the execution window and filters in all 33 languages. The separate 100-bet threshold for displaying ROI on the strategy board remains in place. The protocol, execution, ledger and results are unchanged.

## 2026-12-16 — River Plate – Rosario Central (12 December 2026): Pinnacle prices stored in the other team order

Row 24610 of our public file, River Plate – Rosario Central (Argentina Liga Profesional, 12 December 2026), was logged on 8 December 2026 at 06:00 UTC in the order our fixture feed then gave. Our odds feed listed the match as Rosario Central – River Plate, and on 8 December at 10:35 UTC we linked the two despite the opposite order. The Pinnacle prices written into the row at 11:15 UTC, 4.32 / 3.09 / 2.03, are therefore in the odds feed's order: 4.32 is Rosario Central's price and 2.03 is River Plate's.

What was wrong in public:
- From 8 December at 10:35 UTC until this note was published, the match page, its description and its preview image showed each team's price and percentage under the other team. After kick-off they said that Rosario Central was the most likely outcome at 48% (fair odds 2.10); it was River Plate.
- The prediction was published as X2 (draw or Rosario Central), at 78.37% and odds 1.23. Read in the right order, it is 1X (River Plate or draw), with the same 78.37% and 1.23.
- Until kick-off, our free API gave the two teams' fair odds the wrong way round; the copies of `data/predictions-latest.json` in this repository from 9 to 12 December 2026 show River Plate at 4.57 to 4.69 and Rosario Central at 2.08 to 2.10.
- After kick-off, the page also said that no value had been flagged for this match, and its value box spoke in the present tense ("right now"). A value flag had been recorded and sealed before kick-off, on 8 December at 11:00 UTC, on the draw at 3.37 (1xBet) against fair odds of 3.256; it is void (`teams_swapped`). From 16 December 2026 at 18:20 UTC, this page and the pages of the other settled matches whose value flag is void say that the flag is void; in 25 of our 33 languages the new sentence arrives with the next translation.

What did not change. The fixture feed swapped home and away on 11 December, so under the rule of 6 November 2026 the prediction was void at kick-off and its value flag when it was settled (`teams_swapped`): they count in no rate, and no figure moves. The row is unchanged in our files: pick X2, probability 0.7837, odds 1.23 and hash f4a58198ecfebea7. That hash replaced 7541e1c9c9c70c20 (snapshots of 9 and 10 December) on 11 December because the kick-off time moved from 21:00 to 22:00 UTC, not because of this correction. In our monthly dataset, where this row first appears in the file of 1 January 2027, its `pin_*`, `best_soft_*` and `fair_prob_*` columns are therefore in the odds feed's order, the other way round from its home and away names: for this row, the description of `teams_reversed_after_logging` does not hold for those columns.

What we changed. With this note, the match page and its preview image show each price and percentage under the right team, with a short note; its prediction record still shows what was published. Since 16 December 2026 at 17:02 UTC, our link between The Odds API and our fixtures no longer accepts a match whose team names show the other order; when the names alone cannot show it, the order must be confirmed explicitly and the link is flagged for a human check. We also removed the two team aliases that had been saved crossed for this match. Checked on 16 December, no other upcoming match was linked in the other order. This did not touch the track-record snapshots.

## 2026-12-16 — TIPS-EXP-007 and TIPS-EXP-006: matches whose odds feed lists the teams the other way round

From 16 December 2026 at 17:02 UTC, our link between The Odds API and our fixtures no longer accepts an event whose team names show the other order, whose team aliases contradict each other, or whose order the names cannot show and that was not confirmed explicitly. Such a match receives no prices from The Odds API: not the over/under and both-teams-to-score prices TIPS-EXP-007 uses, so that experiment cannot flag it, and not the 1X2 prices TIPS-EXP-006 reads from that feed, including its re-read (rule 4). The rules of both experiments did not change. Checked on 16 December 2026 on the links whose event names we kept, this would have changed no figure of either experiment: TIPS-EXP-007 had no flag on a match linked in the other order, and the one TIPS-EXP-006 flag on such a match (row 24610, see the entry above) was already void. TIPS-EXP-006 was decided on 24 October 2026 (see the entry of 6 November 2026). This did not touch the track-record snapshots.

## 2026-12-16 — the favourites article: a wrong sentence about Serie A and eight figures rounded twice

Our article [How Often Do Football Favourites Win? 2026 Data](https://tipsaudit.com/blog/how-often-do-football-favourites-win), published on 3 December 2026, said that Serie A was the one top-five league whose 95% interval did not include its average fair chance. That was wrong: its interval (53.4% to 70.9%) included it (54.1%), and so did the interval of every other league in the table.

Eight figures in that edition were also 0.1 point too far from zero, because they were rounded to one decimal from values already rounded to two (57.5455 became 57.55, then 57.6):
- the 50% to 60% band: upper end of the win interval 57.6%, should have been 57.5%;
- the 70% to 80% band: won 77.5%, should have been 77.4%;
- the 80%-or-more band: upper end of the return interval +5.2%, should have been +5.1%;
- home favourites: upper end of the win interval 54.6%, should have been 54.5%; return −2.9%, should have been −2.8%;
- away favourites: won 47.9%, should have been 47.8% (also in the FAQ);
- Premier League: upper end of the win interval 56.7%, should have been 56.6%;
- the live list: lower end of the return interval −5.6%, should have been −5.5%.

The method and the other figures of that edition were right. On 16 December 2026 at 11:01 UTC we published a new edition with matches played up to 15 December 2026, each figure rounded once from the unrounded value; it says what was wrong in the first one. This did not touch the track-record snapshots.

## 2026-12-08 — more Chinese sentences that described a number wrongly, and two in Japanese

After the entry below, a full review of the Chinese pages on 8 December found more sentences where a number was put in the wrong role or given the wrong meaning. Most came from a machine retranslation of the Chinese pages that was live from 08:45 UTC that day until the fix. The bet slip audit, its share text and its preview image read "of 2 selections, 4 could be priced" where they meant 2 of 4. The line that says how many prediction sites back a pick and the hits line of the "Beat the closing line" game made the same swap. The lead of the page on the most likely wins put the number of matches and the number of wins in each other's place. Other errors were older. On the pages of prediction sites not yet judged, the Chinese and Japanese text gave the number of settled predictions a verdict needs the wrong way round. One Chinese cell said how many closing prices were still missing where it meant how many we already have. In other Chinese sentences a number was described as something else:
- fair odds were called a fair probability, and the reverse;
- percentages were counted as matches or as bookmakers;
- a minimum for showing a figure read as its basis;
- "1 in N" was written as a ratio;
- a time window was placed before kick-off instead of after the flag;
- an Asian handicap of -0.75 was explained as two thirds of a goal;
- a margin difference was labelled "below" next to a plus sign.

No figure changed, and the English pages were right. On 8 December 2026 we corrected these sentences by hand, along with Chinese wording that said something different from the English. Our translation check now also catches the forms it missed in the morning: a noun between the number and the word for "of", and "X 的 Y". This did not touch the track-record snapshots.

## 2026-12-08 — "X of Y" with the two numbers swapped on the Chinese, Japanese and Korean pages

On the Chinese, Japanese and Korean versions of the site, 27 sentences of the form "X of Y" showed the two numbers in each other's place. In those languages the total comes first, and our machine translation had kept the English order of the two numbers. On 8 December, for example, the Chinese home page said that of yesterday's 15 most likely wins, 17 had won, where the English page said 15 of 17 won; and that since 18 October, of 1,062, 1,453 had won, instead of 1,062 of 1,453. The same swap was in the record of the most likely wins, the bet slip audit (how many selections could be priced), the rows and the summary that compare prediction sites, the realizable-CLV line of the live value flags, the number of matches shown on a page and a few counts of settled picks. One more Chinese sentence, in the tables of verdicts, said how many settled picks were still missing where it meant how many were already settled. No figure changed, and the English pages were right. On 8 December 2026 we rewrote these 28 sentences by hand, and our translation check now rejects a sentence that puts the part before the total in these three languages. This did not touch the track-record snapshots.

## 2026-12-03 — figures we changed from 8 October to 28 November 2026 without a note at the time

Between 8 October and 28 November 2026 we changed figures that the site, our public files or our posts had already shown, and did not say so on this page at the time. From today, when we correct a figure we have already shown, we add a dated entry here; figures that move because new matches are settled are not corrections. This entry lists those earlier changes, oldest first, with the figures before and after. Where we can no longer reproduce a figure exactly, we write "about"; where we cannot reproduce it at all, we give no number. Changes of wording that moved no figure are not listed.

### What changed

- **8–9 October: tipster audits.** We found four faults in how we graded public Telegram tipsters. Bet builders, combinations and handicaps were read as single 1X2 picks, so their combined odds were compared with a 1X2 close, which gave false CLVs of up to +93%. Summaries of results posted after the matches were settled as picks. Once a tipster had 15 settled picks, it got the verdict "beats the close" from an average CLV of 1% or more on any number of measured closing prices, even one. And our own channel was counted among the tipsters we audit. On 8 October we took 202 such picks out of the audit, marked 31 posts made after kick-off as unverifiable, and made "beats the close" need at least 30 measured closing prices with a 95% interval above zero. The summary line went from "47 public tipster channels tracked; 7 have at least 15 settled picks, enough for a verdict, and 5 of those beat the closing line on average" to "46 … 4 … and 0 of those beat the closing line with statistical confidence". Puskás Tippek's average CLV went from +25.0% to +0.95%, on 3 measured picks. VBH (Value Bets & Sports Betting) fell below the threshold for a verdict: 17 of its 18 measured picks had been bet builders.
- **9 October: tipster CLV against the close with the margin removed.** Until then we measured tipster CLV against Pinnacle's raw close, which flattered every figure. All tipster 1X2 picks with a CLV, taken together, went from +2.05% to −1.33% on the same 135 picks (−1.15% on 145 later that day, after we restored 10 values the recalculation had wrongly erased). hj-rh's average CLV went from −2.4% to −5.0% and its verdict from "at the market" to "below the market"; AnalysisTips' went from +2.5% to +1.2%, and our own channel's from +6.7% to +2.8%. The same day we read again the 163 tipster picks on goals and put each on its real line (156 confirmed by an independent check; 38 were other markets and left the audit), then settled them again. Returns moved, for example AnalysisTips from +4.0% to +14.8% and hj-rh from −4.6% to +0.1%; both moved again on 6 November 2026 (see that entry). Also on 9 October, "channels tracked" started counting only the channels whose posts we read: 46 became 10.
- **24 October: tipster verdicts.** Every verdict, not only "beats the close", started to need 30 measured closing prices, and a return is now shown only from 100 picks with a price. Channels with a verdict went from 4 to 1. AnalysisTips and Puskás Tippek lost "at the market". analysis-tip, a channel that reposts AnalysisTips and had no measured closing price, lost "below the market" and left the list, so 10 channels became 9. hj-rh keeps "below the market".
- **The tipster article of 4 September 2026 keeps its original figures.** The text of [our article on Telegram tipsters](https://tipsaudit.com/blog/we-read-1106-tips-from-47-tipsters-and-could-verify-11-percent), first titled "We read 1,106 tips from 47 Telegram tipsters", still shows the figures of that time, below a "Live update" box with today's figures. Its average CLV of +3.85% on 129 picks includes 61 picks from our own channel and is measured against the raw close. Its CLVs for Puskás Tippek (+16.4% on 13 picks) and VBH (+25.7% on 5) include bet builders read as single picks: under today's rules those two channels have 7 and 2 measured picks from the same period.
- **9 October: what a bookmaker's margin costs.** /bookmaker-margins and the bookmaker pages showed the expected loss per 100 staked as equal to the margin: 10.00 for a 10% margin. The correct figure is margin ÷ (1 + margin): 9.09 for 10%, about 4.8 for 5%. Every "per 100" and "per year" cost on those pages went down accordingly.
- **9 and 14 October: prediction sites.** On 9 October the CLV of prediction-site picks also moved from the raw close to the close with the margin removed. That day we recomputed 193 of them, most of which had had no CLV, because the close came in after the pick was settled. We did not keep the values from before; the one we noted at the time is Zulubet's average CLV, which went from about +3.4% to about −1.4%. On 14 October we found 24 picks read after kick-off that were still counted, and 408 1X2 picks priced at an exchange (Betfair Exchange or Matchbook) instead of a bookmaker. We moved the 24 out of scope and priced the 408 at the best bookmaker price when we read them. Statarea's average CLV went from −0.62% to −1.95% [−2.70; −1.21], ProSoccer.gr's from −1.36% to −2.68%, and Zulubet's from +0.50% to +0.37%, an interval that still includes zero. The returns shown for Statarea and ProSoccer.gr moved by about one point or less. We also marked 1,901 older picks that never matched a fixture as unlinked, instead of pending.
- **10–11 October: "cheapest bookmaker" and exchanges.** Our 14 weekly margin reports from 6 July to 5 October 2026 named an exchange as the cheapest bookmaker, from "Matchbook cheapest at 1.50%" to "Betfair Exchange cheapest at −0.01%". An exchange takes commission on winnings instead of a margin in its prices, so it does not belong in that ranking. On 10 October we rewrote the titles and rankings of those reports in place: the cheapest bookmaker is now Coolbet or BetAnything, at 4.93% to 5.54%. The cheapest bookmaker per league on /bookmaker-margins, the league pages and our API changed the same way. Copies of those reports posted elsewhere keep the old title. From 11 October we also stopped showing anywhere the Betfair Exchange price we compute ourselves (the middle of back and lay); the daily margin files in this repository from 26 July to 11 October 2026 list it as "Betfair Exchange", with a margin close to 0% (a different entry from the one named `Betfair`; see the entry of 27 October 2026). Until 27 October 2026 it was still counted in our public CSV. In `datasets/tipsaudit-predictions-all.csv` as published on 8 October 2026 (our export of 1 October), 1,901 of the 5,202 rows (kick-off 20 July to 1 October 2026) have one book too many in `books_priced`, and on almost all of them `market_margin_min_pct` is 0.5% or less, where the file of 27 October 2026 has a median of about 5%. The first version of the file, of 15 September 2026, has the same fault. Across the 5,202 rows, the median lowest margin is 0.71% in the first file and 4.89% in the second. The Zenodo version of 27 October 2026 holds the corrected file.
- **12 October: the real kick-off time.** In some leagues the fixture feed first gives a provisional kick-off time. We kept the time known when a prediction was logged and cut its closing price there: when a match was brought forward, the close could come from prices quoted during the match; when it was put back, the close was stale. On 12 October we moved predictions and value flags to the real kick-off time and recomputed their closes. Between the snapshots of 12 and 13 October 2026, 814 rows of the public file, 805 of them settled, changed `kickoff_utc`, and so their `hash`. 384 settled rows changed their closing price, about 200 of them getting one for the first time. Prediction CLV went from −0.876% on 5,685 rows to −0.873% on 5,885, shown as −0.9% both times, and the hit rate stayed at 72.1%. Two live value flags turned out to have been recorded one second after the real kick-off and became void (rows 8144 and 8358), so the live flags in the file went from 349 to 347. Row 8397, whose match had been suspended, lost its result (2) and is void (`suspended`).
- **15 October: Marathonbet listed twice.** Two of our odds feeds stored Marathonbet under two names, and our margin index showed two bookmakers: "Marathon Bet", 6.8% on 1,181 matches, and "Marathonbet", 10.8% on 1,115 matches, the one with a bookmaker page (file of 14 October 2026). On 15 October we merged them; the file of 17 October 2026 shows one Marathonbet at 8.8% on 2,403 matches.
- **16 October: 1X2 after 90 minutes.** Our rule settles 1X2 on the score after 90 minutes. Until 16 October, matches decided in extra time or on penalties took the 1X2 of the final score. That day we corrected 103 stored results. No row of the public file changed: the predictions involved are World Cup rows or rows without a Pinnacle price. On the World Cup 2026 page, four knockout matches level after 90 minutes (Belgium – Senegal, Argentina – Cape Verde, Norway – England and Spain – Argentina) had counted as correct picks; they now count as wrong, so the number of correct picks there went down by 4. Four backtest value flags on those matches changed too; like every World Cup flag, they are outside our figures. This repair did not reach tipster picks; see the entry of 6 November 2026.
- **18 October: exchange prices used as the benchmark.** From 9 October 2026, 15:03 UTC, when Pinnacle had no price, prices from two exchanges in our odds feed (Betfair UK and Smarkets) could become the benchmark. With no liquidity they quoted 1.10 on all three outcomes, which gave a fair price of 3.00 on each and false "Strong value +10%" flags. On 18 October we voided the 84 live value flags with such a benchmark (`bench_not_pinnacle`). In the public file this shows between the snapshots of 18 and 19 October 2026: 33 settled rows lost their live flag, and on the rows settled in the first of the two, the live flags went from 649 to 616, CLV at the flag from +1.51% [+0.80; +2.23] to +1.45% [+0.71; +2.19], realizable CLV from +0.75% to +0.60%, and return from +2.8% to +3.9%. The return went up because those flags had lost more than the others. The same 84 flags left TIPS-EXP-006 (see the entry of 6 November 2026). We also deleted the exchange prices that could not be real on 141 predictions; on 33 of them they had been the recorded benchmark.
- **25 October: the favourites backtest and the calibration page.** The backtest on /most-likely-wins/record ran past the day the live register began and overlapped with it. It now stops on that day, 17 October 2026, which took it from about 7,000 to about 6,500 matches. /calibration stopped counting World Cup and UEFA Nations League matches, which our track record already leaves out; we no longer have its figures from before.
- **Since 6 November: results read again.** The automatic second read of results described in the entry of 6 November 2026 changed stored scores four times, never the 1X2, and withdrew one result. Quindío – Real Cartagena (16 November 2026) was changed three times between 0–2 and 0–1 as the feed changed its answer; we hold 0–1. Manchester City U21 – West Bromwich Albion U21 (27 November 2026) went from 4–1 to 6–3. Both are in competitions we show at the market price only, outside our track record. Inhulets – Oleksandria (28 November 2026) was stored as 0–5 and settled row 19680 of the public file at 17:00 UTC, and six prediction-site picks on it (Vitibet, MyBets Today and API-Football, two each) at 16:55 UTC. The feed then listed the match as abandoned; at 20:41 UTC, after a second read, the result was withdrawn and the row and the six picks were opened again. No daily snapshot holds that row as settled.

### How to check

- The kick-off times: compare `data/track-2026-10-12T04-40-01Z.json` with `data/track-2026-10-13T04-40-01Z.json`, using only the ids in the first.
- The exchange benchmark: compare `data/track-2026-10-18T04-40-01Z.json` with `data/track-2026-10-19T04-40-01Z.json` the same way (`value_*` columns).
- Marathonbet: `data/margins-2026-10-14.json` and `data/margins-2026-10-17.json`.
- The CSV: `datasets/tipsaudit-predictions-all.csv` at commit `8d830a0` (8 October 2026) and at commit `9c2e82e` (27 October 2026).
- The tipster and prediction-site figures and the weekly margin reports are not in this repository. For them, this entry is our statement; the figures before come from our backups, from the notes we wrote at the time and from the pages as we published them.

## 2026-11-06 — two articles showed a publication date before the site existed

Our first two articles, "What is Closing Line Value (and why it's the only number that matters)" and "Why most tipsters hide their losses", showed 20 and 27 May 2026 as their publication date, although the domain tipsaudit.com was registered on 7 June 2026; both first went online on 8 June 2026, the date they now show. This correction changes only the date shown; it does not touch the articles' text.

## 2026-11-06 — wrong stored results and swapped home/away: what we repaired and what moved

27 matches held a wrong score, 4 matches decided after extra time had the 1X2 of the score after extra time, 11 predictions had home and away swapped after we logged them, and one prediction was settled on a match it was not logged for. We repaired all of it on 6 November 2026. In all, 132 matches changed their stored result: 27 with a wrong score, 4 with the 1X2 after extra time, 99 with no score, one interrupted and one not yet played; on 3 more only the team IDs changed. The return of the live value flags, our live record, goes down from +2.0% to +1.8% (95% interval [−3.5; +7.2], which includes zero): on Macarthur – Western Sydney Wanderers (31 October 2026) we had stored 0–1, the final score is 0–0, and a live flag at 2.90 counted as won is lost. All but 2 of the 21,051 results we hold since 1 June 2026 have now been compared with a second read; the feed no longer returns those 2, and nothing is settled on them. The last reads, on 5 November 2026, added 7 corrections: Macarthur – Western Sydney Wanderers (0–1 to 0–0), Partick – Stenhousemuir (4–0 to 3–0) and Atvidabergs FF – Utsikten (no result, now 1–2), and the 4 after extra time.

The backtest return goes from +2.2% to +2.1%, ±3.9, which also includes zero. 2 predictions became void: one was a loss, one a win. The prediction hit rate we show goes from 72.3% to 72.2%. Some figures get worse and some get better. All of them are below, after what happened.

**How to check this.** The last snapshot before the repair is `data/track-2026-11-06T05-40-01Z.json`. Compare it with the next day's snapshot, using only the ids in the old one: ids that are only in the new one are new predictions, and rows that were not settled in the old one are ordinary settlements. The snapshots hold `result`, `prediction_*`, `value_*` and `hash`, but no scores, raw prices or model probabilities. So we also publish [2026-11-06-results.csv](https://github.com/tipsaudit/track-record-public/blob/main/corrections/2026-11-06-results.csv), every corrected match with its fixture id, stored score, final score, half-time score and whether the league table agrees (plus the match of row 7001, which keeps its score), and [2026-11-06-hash-preimages.csv](https://github.com/tipsaudit/track-record-public/blob/main/corrections/2026-11-06-hash-preimages.csv), the text behind the old and new hash of the 4 rewritten rows. The moved prices are in `datasets/tipsaudit-predictions-all.csv` from the next snapshot on (`pin_open_*`, `pin_close_*`, `best_soft_*`). In the snapshots a void row has an empty `result` and `prediction_won` 0, but it is not a loss and it counts in no rate, return or CLV; from this repair on, a new column at the end of the file, `void_reason`, says why it is void.

Earlier snapshots keep the old values. So do the copies on Hugging Face and Kaggle until their next upload. A published Zenodo version keeps its files (DOI 10.5281/zenodo.23683502); the corrected data goes into the next version, which the concept DOI 10.5281/zenodo.23683501 will point to.

### Fault 1: wrong scores saved once and never read again

Our collector saves a score the first time the fixture feed gives the status "finished", 100 to 170 minutes after kick-off. We did not keep the feed's responses, so we infer that status from the collector, which saves only on "finished". Nothing corrected a score once it was saved: from 12 October a later read stored the final score in a separate column, on 16 of these matches, and nothing compared it with the result.

On 5 November we read again the matches that looked most at risk and the results listed under "What was read" below, and took only the status "finished". 27 held a wrong score. All 27 were saved within three hours of kick-off, so the rate that says something is among results saved within 24 hours of kick-off and then compared with a later read. 19 of the 27 kicked off in one 22-hour window, from 21 August 16:00 to 22 August 14:00 UTC: 19 of 169 results (11.2%), and all of that window has been compared. Outside it: 8 of 10,757 (0.07%), with 2 more not compared. Results saved later than 24 hours after kick-off: 0 of 10,123 compared. We do not know why that window. On 21 of the 27 the stored score was the half-time score. On the other 6 it was not (0–1 stored, half-time 0–0, final 0–0; 1–1 stored, half-time 2–0, final 2–1; 2–3 stored, half-time 1–0, final 2–2; 1–2 stored, half-time 1–1, final 2–2; 0–1 stored, half-time 0–0, final 0–0; 4–0 stored, half-time 2–0, final 3–0). On Macarthur – Western Sydney Wanderers the stored score counted a goal that VAR cancelled; the feed's own event list shows both the goal and the cancellation. On the others we cannot say why.

The league table from the same feed agrees with the corrected score for both teams on 16 of the 27. On the other 11 the table cannot say, so one reading of the feed is all we have. The last column below says which is which; it is not a second source.

14 of the 27 are in the public file. `prediction_won` and the value flag follow the new `result`; `hash`, seals and closing prices do not depend on the result and do not change.

| Row | Match | Stored | Final | `result` | `prediction_won` | Value flag | Table agrees |
|---|---|---|---|---|---|---|---|
| 2106 | Cheongju – Suwon Bluewings | 2–3 | 2–2 | 2 → X | 1 → 0 | – | yes |
| 2422 | Sonderjyske – Viborg | 0–1 | 0–0 | 2 → X | 1 → 0 | won +1.33 → lost −1.00 | yes |
| 3594 | FC Cajamarca – Atletico Grau | 1–1 | 1–3 | X → 2 | 1 → 0 | lost −1.00, unchanged | yes |
| 3627 | Nantong Haimen Codion – Shandong Taishan II | 1–0 | 2–2 | 1 → X | 1 | won +1.88 → lost −1.00 | cannot say |
| 3628 | Tai'an Tiankuang – Shanghai Second | 1–2 | 2–2 | 2 → X | 0 | lost −1.00, unchanged | cannot say |
| 3631 | Shanghai Port II – Qingdao Red Lions | 0–0 | 2–0 | X → 1 | 1 | won +2.25 → lost −1.00 | cannot say |
| 3632 | Dalian Yingbo B – BIT | 1–1 | 3–4 | X → 2 | 0 | – | cannot say |
| 3903 | Club Queretaro – Toluca | 0–0 | 1–2 | X → 2 | 1 | – | yes |
| 4081 | Leones del Norte – Independiente del Valle | 1–0 | 2–3 | 1 → 2 | 0 → 1 | – | cannot say |
| 5124 | Njardvik – Afturelding | 1–1 | 2–1 | X → 1 | 0 → 1 | lost −1.00 → won +2.10 | cannot say |
| 12829 | Macarthur – Western Sydney Wanderers | 0–1 | 0–0 | 2 → X | 1 → 0 | live, won +1.90 → lost −1.00 | yes |
| 3619 | Alianza Atletico – Sporting Cristal | 1–0 | 3–1 | 1 | 1 | lost −1.00, unchanged | yes |
| 3929 | Leon – Monterrey | 1–0 | 2–0 | 1 | 1 | lost −1.00, unchanged | cannot say |
| 5374 | Ahrobiznes Volochysk – Probiy Horodenka | 2–0 | 6–0 | 1 | 1 | – | yes |

- Net effect on the hit rate: 4 picks go from won to lost, 2 from lost to won; row 7001, below, also leaves the count as a won pick. Net effect on the backtest flags: 3 go from won to lost, 1 from lost to won, −4.36 units in all, including the void below. On the live flags: 1 from won to lost, 0 from lost to won, −2.90 units.
- **The last reads, on 5 November 2026,** added 7 matches: the 4 after extra time, below, and these three. Macarthur – Western Sydney Wanderers is in the table above and moves the live record. Partick – Stenhousemuir (24 October 2026, 4–0 stored, 3–0 final) keeps its 1X2, and its only prediction row is a display-only price, so it moves team and league statistics; its match page now lists three goals, not four. Atvidabergs FF – Utsikten (1 November 2026) had no result at all and now holds 1–2; it is among the 99 below.
- **4 matches decided after extra time** still had the 1X2 of the score after extra time, though our rule since 16 October 2026 is the score after 90 minutes. Our repair of that day did not reach them, because we did not hold their 90-minute score. The stored scores stay; only the 1X2 changes: Dinamo Tbilisi – US Mondorf-les-bains (16 July 2026, 1–1 after extra time, 0–1 after 90 minutes, 1X2 X → 2), Riga – Vardar Skopje (28 July 2026, 5–2 after extra time, 1–2 after 90 minutes, 1X2 1 → 2), Drita – Floriana (28 July 2026, 2–1 after extra time, 1–1 after 90 minutes, 1X2 1 → X) and Fylkir – HK Kopavogur (13 September 2026, 2–2 after extra time, 1–2 after 90 minutes, 1X2 X → 2). In the public file: row 6310: `result` X → 2, `prediction_won` 0, unchanged. Not in the public file, because they have no Pinnacle price: row 1657: `result` 1 → 2, `prediction_won` 1, unchanged; row 1658: `result` 1 → X, `prediction_won` 1 → 0. No value flag sits on them. Two more reads of the same kind contradicted themselves (Pafos – HNK Hajduk Split, Ilves – Stjarnan, both 30 July 2026): the score in the response does not match its own list of goals. That list agrees with what we hold, 4–0 and 2–1 after extra time, so those results stay.
- **Row 4838, Coquimbo Unido – Huachipato (16 September).** We stored 0–1. The feed now says "Match Interrupted" and gives no finished status, though the same response still shows 0–1 and Huachipato as winner. The league table from the same feed does not count this match for either team (games played: Coquimbo Unido 25 (38–35) and Huachipato 25 (34–40)); without it, our results and that table agree. We count no result without a finished status, and a prediction with no result after 7 days is void, so this row and its backtest flag are now void (`no_result`), with blank closing prices like every void row. The rule does not look at the score, but both were losses, so this helps us: counted as lost, the backtest return would be +2.04% instead of +2.07%, and the hit rate 72.231% instead of 72.240%. One row in the favourites backtest and one in each /dropping-odds count leave with this match. That favourites row was a lost pick, and it explains the whole move in that backtest below: 670 picks won, of 891 before and 890 after.
- 10 predictions on these matches are not in the public file, because they have no Pinnacle price. Their pages now show the corrected score. On 3580, 3598, 3711 and 3719 the result changes too: the pick on 3580 and 3711 goes from won to lost; on 3598 from lost to won; on 3719 it stays as it was. 3 of the 27 matches have no prediction from our model.
- **99 matches with no stored score**, in three competitions we do not forecast (Ettan Södra, Liga Pro Serie B, Victoria NPL 2), now hold their final score. No prediction or flag depended on them. On 14 of them we also took the feed's kick-off time, which differed by more than an hour.
- **43 site picks** had stayed unverifiable because the result reached us after the 6-day limit, or for lack of a score: most are on UEFA Nations League matches in September, 4 are on the matches above. They are now graded, and the counts of settled picks move (table below). 1 has a price, on API-Football, and moves its return on double chance (table below); the others have none.
- **Four tipster picks on the 1X2 market** (#188, #203, #366, #733) were still graded won on the score after extra time, though the matches were level after 90 minutes. Our repair of 16 October did not reach tipster picks. They are now lost, on the rule on /methodology; the tipsters involved are analysis-tip, analysistips and hj-rh.
- **Grasshoppers – FC Basel (28 November).** We had stored a 0–0 on 26 October for a match not yet played. It is cleared. Nothing depended on it.
- **Shakhtar Donetsk – Obolon-Brovar (30 October).** The feed still said "not started" when our 48-hour window for first reading a result closed, so this match had no result, and row 12975 and a live favourite stayed open. It is now read and settled like any new match (2–0). The figures below already include it.
- Team and league statistics are recalculated after both repairs. The repairs themselves change 21 league rows and 249 team rows.

### Fault 2: home and away swapped after we logged a prediction

The feed can swap home and away after we log a prediction. Searching by team name, we found 11 such predictions, with kick-offs from 6 August to 1 November 2026; 5 are in the public file. A prediction keeps what we logged: the team order, the model's probabilities and the log time. Prices and results had followed the feed's new order, so on some rows they sat under the wrong team name. We do not know when each swap happened.

- **Rows 3636, 4299, 4474, 6074.** Pinnacle prices, closing prices, best soft prices and `result` moved into the logged team order. Won or lost, odds taken, closing odds and CLV are unchanged. The pick is the same team at the same price, but its letter follows the swap: `prediction_pick` goes from X2 to 1X on 3636 and from 1 to 2 on 4474 and 6074 (4299 stays 12). The old letter pointed at the wrong name. `hash` changes because it covers the Pinnacle prices, and these match pages carry a dated line pointing here:
  - 3636: 20d508a30543d28e → 958256f1dbaf27e4
  - 4299: 60a6db5637dfa6a4 → 0a831a3de5a2fa0a
  - 4474: 22cd492516d85611 → 394c9725da143002
  - 6074: 2fed0182b5c6b4c0 → f3316885d9cedf4f

  We do not store which order the feed used when we read a price; our raw price captures stay as the feed sent them. On 3636 and 4299 we inferred the order from the range of prices those teams closed at, so neither is direct proof. On 4299 both prices rule out the old order: Koper at home at 3.33 is outside its home range (1.48–2.68), and Aluminij away at 2.09 is outside its away range (2.80–5.90). On 3636 only one does: Bucheon away at 2.54 is outside its away range (4.19–7.85, 7 matches), while Pohang at home at 3.09 fits its home range (2.24–4.78). The new reading fits all four ranges on both rows. 3636 is the weaker of the two.
- **Row 6074.** `best_soft_*` mixed prices from before and after the swap. It now holds the highest price seen for each team: 8.60 (Marathonbet) for Livyi Bereh, first seen on 10 September 2026, and 1.47 (Betano) for Polessya, first seen on 13 September 2026. The row was logged on 6 September 2026, so on this row, unlike other rows of that age, `best_soft_*` includes prices seen after logging.
- **Row 3636.** Its backtest flag and seal are unchanged. `value_selection` goes from 1 to 2, because the `home` in its `value_preimage` is the fixture's home team, Bucheon. That flag is a win of +2.30 units and rests on the inference above. Without it the backtest return would be +2.00% instead of +2.07%.
- **Row 4052** was already consistent in the logged order and keeps its values. One tipster's pick on that match read the other team's closing price and showed CLV −78.57%. That was wrong because the row is swapped, so we removed the value and put nothing in its place: the last Pinnacle price we hold on that match is from 12 August, nearly 12 days before kick-off and before the pick was posted. That tipster's verdict stays below market and the grade stays D. But the same problem sits on other picks of the same tipster that we did not touch: 10 more of its CLV values rest on a last price more than 24 hours before kick-off, most from 12 August. Without them its average is −2.84% [−6.20; +0.56], n=68, which is no longer below market. See "closing prices" below.
- **Rows 2468, 2475, 2916, 8482, 12842, 13561** have no Pinnacle price and are not in the public file. On the site, the result of 2468, 2475, 8482 and 13561 now reads in the logged order; the pick on 2468 shows as lost, not won. Row 12842 is SK Poltava – Viktoriya Mykolaivka, as we logged it; the fixture has them the other way. It had both faults, a half-time score and swapped teams, which cancelled out on its `result`; the score is now the final 2–1.
- **Team IDs.** On 4 matches (Yarud Mariupol' – Chernihiv, Viktoriya Mykolaivka – SK Poltava, Shakhtar Donetsk – Obolon'-Brovar, Pogoń Siedlce – Ruch Chorzów) the team IDs were swapped relative to the names. That moves only their team pages and team statistics.

We keep these 11 forecasts counted, even though the model's percentages on them were calculated with the other team at home. Voiding them now would be a choice made with their results known, and the rule below applies before the result is read. For comparison: under that rule, the 5 rows in the public file would be void, with a hit rate of 72.248% instead of 72.240% and a backtest return of +2.00% instead of +2.07%. On their own these rows leave hit rate and CLV unchanged and improve the model's /calibration Brier from 0.6138 to 0.6136 and log-loss from 1.0236 to 1.0233. A new column at the end of the public file, `teams_reversed_after_logging`, marks the 5 rows. It is documented on /data and in the README of the public repository.

### One prediction settled on a match it was not logged for

**Row 7001** was logged on 17 September 2026 as Deportivo Maldonado – Juventud. The fixture data then changed the opponent, the match became Deportivo Maldonado – Cerro Largo, and on 20 September 2026 the row was settled on that match, 2–0, as a won pick. Juventud played another match the next day (row 7003). The row has no value flag, and nothing else depends on it, though it leaves /calibration and the favourites backtest count.

It is now void (`opponent_changed`), with blank closing prices like every void row. The match keeps its result, which is right for Cerro Largo. This goes against us: it removes a won pick. Kept, the hit rate would be 72.244% (5,838 of 8,081) instead of 72.240% (5,837 of 8,080); prediction CLV moves by less than 0.001 points.

We decided this with the result known, which is what we refused to do for the 11 swapped forecasts above. The difference: those forecast the match that was played, with the two teams in the other order. This one names a team that was not in the match.

### What moved

Figures from our data at 2026-11-06 05:52 UTC, at the precision the site shows. "Before" is the snapshot named above.

| Figure | Before | After |
|---|---|---|
| Predictions settled | 8,082 | 8,080 |
| Predictions void | 42 | 44 |
| Prediction hit rate | 72.3% (5,840 won) | 72.2% (5,837 won) |
| Prediction CLV, raw | −0.9% (−0.949) | −1.0% (−0.951) |
| Backtest value flags | 3,085 | 3,084 |
| Backtest flags, return | +2.2% ±3.9 (+68.30 units) | +2.1% ±3.9 (+63.94 units) |
| Backtest flags, CLV at the flag | +1.9% ±0.3 (+1.860) | +1.9% ±0.3 (+1.857) |
| Backtest flags re-quoted within 60 minutes | 28% (879 of 3,085) | 29% (879 of 3,084) |
| Live value flags | 1,582 | 1,582 |
| Live flags, won | 51% | 51% |
| Live flags, return | +2.0% [−3.4; +7.4] (+2.033) | +1.8% [−3.5; +7.2] (+1.850) |
| Live flags, CLV at the flag | +1.6% ±0.5 | +1.6% ±0.5 |
| Live flags, realizable CLV | +1.0% on 1,319 | +1.0% on 1,319 |
| /experiments/soft-value, flat-stake return on 1,295 flags (secondary measure) | +0.6% (+0.577) | +0.4% (+0.353) |
| Favourites backtest, matches | 6,575 | 6,573 |
| Favourites backtest, picks | 891 | 890 |
| Favourites backtest, hit rate | 75.2% | 75.3% |
| Favourites backtest, return | −0.3% [−4.1; +3.5] | −0.2% [−4.0; +3.6] |
| /calibration, matches | 8,082 | 8,080 |
| /calibration, market Brier / log-loss | 0.597 / 0.999 (0.5965 / 0.9991) | 0.596 / 0.999 (0.5964 / 0.9990) |
| /calibration, model Brier / log-loss | 0.614 / 1.024 (0.6138 / 1.0236) | 0.613 / 1.023 (0.6134 / 1.0230) |
| API-Football, settled picks | 2,349 (1,678 won) | 2,350 (1,679 won) |
| API-Football, return on double chance | −3.1% | −3.0% |
| Statarea, settled picks | 1,769 (923 won) | 1,805 (944 won) |
| Zulubet, settled picks | 293 (153 won) | 300 (159 won) |
| Tipster hj-rh, average CLV on 1X2 | −4.54% [−8.28; −1.10], n=79 | −3.59% [−6.79; −0.48], n=78 |
| Tipster hj-rh, trust score | 50 D | 52 D |
| Tipster hj-rh, picks won of 302 | 217 | 216 |
| Tipster hj-rh, return | −0.96% | −1.74% |
| Tipster analysistips, picks won of 100 | 76 | 74 |
| Tipster analysistips, return | +14.82% | +12.09% |
| Tipster analysis-tip, picks won of 49 | 42 | 41 |
| /dropping-odds, shortened prices (rolling 90 days) | 1,046, won 49.9% | 1,045, won 49.9% |
| /dropping-odds, drifted prices (rolling 90 days) | 980, won 35.0% | 979, won 34.9% |

The two /dropping-odds rows sit on a window that moves every day, so their totals will not reproduce on another day. The effect of the repair is one row less on each.

On /track-record, these rows of the breakdown move. Return is shown from 100 flags, with its 95% interval. The first 2 rows are live and backtest apart; every other row combines the two.

| Row | Flags before | after | Win before | after | Return before | after | CLV before | after |
|---|---|---|---|---|---|---|---|---|
| recorded: Live | 1,582 | 1,582 | 51% | 51% | +2.0% ±5.4 | +1.8% ±5.4 | +1.6% ±0.5 | +1.6% ±0.5 |
| recorded: Backtest | 3,085 | 3,084 | 50% | 50% | +2.2% ±3.9 | +2.1% ±3.9 | +1.9% ±0.3 | +1.9% ±0.3 |
| strength: Strong value | 1,445 | 1,445 | 47% | 47% | +5.8% ±6.2 | +5.4% ±6.2 | +3.7% ±0.5 | +3.7% ±0.5 |
| strength: Value | 1,283 | 1,283 | 51% | 51% | +3.6% ±5.9 | +3.4% ±5.9 | +1.5% ±0.5 | +1.5% ±0.5 |
| strength: Micro-edge | 1,939 | 1,938 | 52% | 52% | −1.5% ±4.5 | −1.5% ±4.5 | +0.5% ±0.3 | +0.5% ±0.3 |
| odds: < 1.80 | 1,395 | 1,394 | 69% | 69% | +3.8% ±3.7 | +3.9% ±3.7 | +2.0% ±0.3 | +2.0% ±0.3 |
| odds: 1.80 – 2.49 | 1,826 | 1,826 | 49% | 49% | +1.6% ±4.8 | +1.5% ±4.8 | +1.9% ±0.4 | +1.9% ±0.4 |
| odds: 2.50 – 3.99 | 1,446 | 1,446 | 34% | 34% | +1.2% ±7.3 | +0.8% ±7.3 | +1.4% ±0.5 | +1.4% ±0.5 |
| month: 2026-08 | 1,034 | 1,034 | 51% | 51% | +5.3% ±6.8 | +4.4% ±6.8 | +2.0% ±0.4 | +2.0% ±0.4 |
| month: 2026-09 | 1,410 | 1,409 | 48% | 48% | −2.4% ±5.7 | −2.1% ±5.7 | +1.8% ±0.5 | +1.8% ±0.5 |
| month: 2026-10 | 1,366 | 1,366 | 50% | 50% | +1.1% ±5.8 | +0.9% ±5.8 | +1.6% ±0.5 | +1.6% ±0.5 |
| league: Primera Division Chile | 55 | 54 | 53% | 54% | — | — | +3.9% ±2.6 | +3.8% ±2.6 |
| league: Danish Superliga | 51 | 51 | 51% | 49% | — | — | +0.9% ±2.2 | +0.9% ±2.2 |
| league: 1. Deild | 48 | 48 | 65% | 67% | — | — | +1.8% ±1.8 | +1.8% ±1.8 |
| league: China League Two | 41 | 41 | 41% | 37% | — | — | +4.4% ±1.6 | +4.4% ±1.6 |
| league: A-League | 15 | 15 | 27% | 20% | — | — | +4.1% | +4.1% |

On /calibration, the observed share moves in these bands: market 10–20%: 17.1% → 17.0%; market 50–60%: 55.7% → 55.8%; market 60–70%: 64.6% → 64.5%; model 10–20%: 15.9% → 15.8%; model 50–60%: 55.7% → 55.8%; model 60–70%: 63.2% → 63.5%. The favourites backtest band 65–70% goes from 350 matches at 67.1% to 349 at 67.3%.

Not moved, on the reads we have: backtest realizable CLV (+0.8%), the live favourites record, API-Football's rate on priced picks (70.2%) and CLV (−2.58%), Statarea's rate on priced picks (52.7%) and CLV (−2.01%), Zulubet's rate on priced picks (51.6%) and CLV (+0.33%), the other prediction sites, the other tipsters and the Value Alerts register. No repaired match carries any pick of the Italian draw ledger, any TIPS-EXP-007 flag, any Beat the Close pick or any Loto Foot row. AutoBet bet #40612 (TIPS-EXP-005, row 12829: selection 1 at 3.25, stake 14.95) sits on Macarthur – Western Sydney Wanderers. This is its dated entry. The ledger row stays as settled: lost, −14.95, on the stored 0–1. The real result is 0–0, on which it would also be lost. The live flag on Macarthur – Western Sydney Wanderers counts in the population of TIPS-EXP-006. Its primary measure is CLV, which does not depend on the result, and its decision was already recorded, so neither changes; its secondary flat-stake return goes from +0.6% to +0.4%. TIPS-EXP-007 rule 10, settlement on the final score we record, is unchanged.

### What changes from today

- A prediction with a Pinnacle price that is found swapped when it is settled is void (`teams_swapped`). That decision looks at team names only, never at the result.
- A prediction with no price that is found swapped gets its result in the logged order and the marker.
- A value flag on a match found swapped is void too (`teams_swapped`).
- No new price is written on a swapped row.
- A prediction whose opponent changes in the fixture data after logging is not settled on the new match. It is void 7 days after kick-off (`opponent_changed`). A value flag or a favourite on such a match is void when it would settle. Row 7001, above, was settled before this rule.
- We read saved results again, 2 to 30 hours and 24 to 48 hours after saving them, or after kick-off if they were saved before it. We also read matches that have started, have no result and have something open on them. A reading that differs changes nothing until a second reading, at least 30 minutes later, says the same. Then one code path corrects the score, settles again what depends on it and alerts us. If more than 10 readings disagree at once, nothing changes and we are alerted, until a person has checked the feed.
- If the feed no longer gives a final result, also read twice, the result is cleared and what depended on it is reopened. It is void if there is still no result 7 days after kick-off.
- These corrections rewrite settled rows of the public file by themselves. They show up first as a difference between two daily snapshots. We add the ones that touch the public file to this page by hand, so an entry can come later than the change.
- These corrections do not change two pre-registered ledgers: the Italian draw (TIPS-EXP-001) and AutoBet (TIPS-EXP-005 and the AutoBet experiments before it). Their specifications forbid editing or removing a row after kick-off (rule 9 of TIPS-EXP-001 and TIPS-EXP-005), so a row stays as it was settled. If a correction touches one of their rows, we publish a dated entry here with the old and the real result, and the final evaluation uses the real result. The rules above do not close their rows either: a bet on a prediction found swapped stays and is settled at the real result, with no CLV because the row has no close, and a bet on a prediction whose opponent changed stays open and gets a dated entry here.
- TIPS-EXP-007 says something else. Rule 10: "settled on the final score we record for the match". No rule forbids that score from being corrected, so its secondary return follows a correction by itself; its CLV and its decision do not depend on the result.

These rules are also on /methodology.

### What this does not cover

- **What was read.** We hold 21,051 results since 1 June 2026. 21,049 have been compared with a later read: 8,472 when another of our collectors stored the 90-minute score, 7,353 in one read on 5 November 2026 (368 requests, 1 difference: Partick – Stenhousemuir, stored 4–0, final 3–0), 4,618 in a second read the same day, after we found that the first list had missed them (232 requests, 6 differences: the 4 after extra time and the 2 that contradicted themselves), and 606 read in smaller lots that day, among them every result under a live flag, a live favourite or a Value Alert.
- **What was not read: 2 results.** The feed no longer returns these fixtures (Trujillanos FC – Rayo Zuliano and Portuguesa FC – Estudiantes de Merida FC, Venezuela, 16 September 2026, stored 2–4 and 2–1). No prediction, flag or pick rests on them.
- **A second read is not proof.** Macarthur – Western Sydney Wanderers had been read again on 1 November and the feed still said 0–1; we found it by comparing our results with the league table, and the feed changed to 0–0 later. So "not moved" above means not moved on one more read of the same feed. Results saved after those reads are covered by the new rule above.
- **Matches with no result.** 456 matches that kicked off since 1 June hold no result at all: 151 are postponed or cancelled, and most of the rest are in competitions we do not forecast. The reads above cover the results we hold, not these. No settled prediction or figure rests on them.
- **Closing prices.** On 394 rows of the public file, the last Pinnacle price we hold is more than 24 hours before kick-off (340 between 1 and 7 days, 54 more than 7 days; 371 kick off in August, most of them in the time our odds feed ran out of provider credits, 12 August to 1 September). They stay counted, row 4052 among them, with that price as their close. 158 of them have a backtest flag. Without them, backtest flag CLV would be +1.83% instead of +1.86% (shown +1.8% instead of +1.9%) and prediction CLV −0.98% instead of −0.95%. Whether a price that old can count as a close is a decision we have not taken here.
- **Row 5223**, Utrecht – GO Ahead Eagles, has closing prices of 19.15 / 7.33 / 1.16 from 5 September 2026, three days before kick-off, which gives the largest negative CLV in the file (−75.67%). They look wrong, but we hold no better price, so the row stays as it is. Here the error goes against us: without it, prediction CLV would be −0.94% instead of −0.95%.
- We looked for swaps by team name. A swap visible only in the prices would not show up that way. 4 predictions look like candidates (rows 4899, 5223, 5986, 10878), and none is proven.
- Results from before 1 June 2026 were not read again in bulk. No prediction is settled on them. Among those we did read, two matches from 2022 (Eibar – Girona, Sligo Rovers – Dundalk) differ from the feed; we left them. A friendly from 2026, Finland U18 – Norway U18, keeps its score, because the feed now returns another match under that fixture id.
- All scores come from one feed, API-Football.
- A match awarded by a competition keeps the score played on the pitch, so our table differs from the official one there. We know of three: two in Chile in February 2026, with no prediction on them, and Altay – Kyzyl-Zhar on 8 August, stored 2–2 where the table counts 3–0, with one prediction that is not in the public file.

## 2026-11-06 — TIPS-EXP-006: decided, inconclusive

TIPS-EXP-006 (`TIPS-EXP-006.md`, SHA-256 7a5b74695fe5...) has reached its decision point of 300 takeable settled flags. The result is inconclusive under the pre-registered rule, on all three readings below: every 95% interval includes zero, so it shows neither that the flags beat the devigged close at the bookmaker's price nor that they do not. The decision was recorded on 24 October 2026 and is shown on /experiments/soft-value.

- **The flags as they stood when 300 was first reached, on 17 October 2026 at 01:25 UTC.** This is the literal reading of the specification. Average closing line value at the bookmaker's own price: +0.49%, 95% interval −0.55% to +1.53%.
- **The first 300 flags after a later exclusion, a point reached on 17 October 2026 at 08:25 UTC.** On 18 October, after that point, we voided 84 flags whose benchmark was an exchange and not Pinnacle, 8 of them in the sample above. Rule v2 was meant to require a Pinnacle benchmark, but the specification has no such exclusion, so this reading is ours and not the specification's. It is the one the page shows: +0.57%, 95% interval −0.50% to +1.64%.
- **The same exclusion, the first 300 flags in order of detection, not of settlement:** +0.26%, 95% interval −0.84% to +1.36%.

**How to check the first two.** Take the flags with `value_origin` = live, `value_recorded_at_utc` from 2026-10-05 07:20:00 UTC on and a `value_realizable_clv_pct`, order them by `kickoff_utc`, keep the first 300 and average that column. `data/track-2026-10-18T04-40-01Z.json` gives +0.50%, ±1.04; `data/track-2026-11-06T05-40-01Z.json` gives +0.57%, ±1.07. The file rounds each value, so the last digit can differ from the figures above.

Rule 9 asks that every flag be listed publicly. The page lists the latest 100; all of them are in the daily snapshots, in the `value_*` columns. Flags settled after the decision point are descriptive and do not change the decision. The result of a flag does not enter this measure, so the corrections in the entry above do not change it.

## 2026-10-27 — "Betfair" prices from two feeds (repaired on 2026-10-15)

Until 15 October 2026 one of our odds feeds stored Betfair Sportsbook prices under our Betfair
Exchange entry (named `Betfair` in the margin files). On that day we moved them (103,298 price rows on 4,159 matches) to a separate
Betfair Sportsbook entry and recomputed the bookmaker margins of the matches involved. What it
changes in material we had published:
- In the flag rule v2 note (2026-09-30, below), 28 of the 550 backtest flags counted as
  exchange-priced were Betfair Sportsbook prices. Without them, exchange-priced flags had CLV
  −0.36% (±0.67, n=522), against −0.32% (±0.65, n=550) as published. The conclusion is unchanged.
- In the monthly CSV, `best_soft_*` values named `Betfair` mix Betfair Exchange and Betfair
  Sportsbook prices for rows logged up to 15 October 2026 (see `datasets/README.md`).
- In the daily margin files up to 15 October 2026, the `Betfair` entry (later
  `Betfair Exchange (EU)`) held both, so its margin (between 5.4% and 9.0%, depending on the day) was not an exchange's. From
  16 October 2026 it holds exchange prices only.

## 2026-10-09 — TIPS-EXP-007 registered

**TIPS-EXP-007 registered** (`TIPS-EXP-007.md`, SHA-256
fcc30e8b5f02a236a588dee42e858023c274420a8c4a3d27104c2c33771675e2). A paper test of value flags on
goal markets (over/under on half-goal lines and both teams to score): soft-bookmaker prices 5% to
12% above Pinnacle's devigged price on the same line, one flag per match, measured by closing line
value against the devigged Pinnacle close. Flags count from the timestamp of this commit; decided
on the first 300 flags with a close or on 2027-03-31. Flags are listed only after kick-off. It runs
in parallel with TIPS-EXP-005 and TIPS-EXP-006, which are unchanged.

## 2026-10-05 — TIPS-EXP-006 registered; how TIPS-EXP-005 actually executes

**TIPS-EXP-006 registered** (`TIPS-EXP-006.md`, SHA-256
7a5b74695fe5fdb0a5b838cdf707df6e4f8ecc354dcabd813c0cdec2ec85e492). A paper test of the public
value flags (rule flag-v2) at the soft bookmaker's own price, from 2026-10-05 07:20 UTC, decided at
300 takeable flags or on 2026-12-31. It runs in parallel with TIPS-EXP-005, which is unchanged.

**TIPS-EXP-005, two executor behaviours its spec does not state.** Both have applied since its first
day and stay unchanged until it ends, so its rules do not change mid-test:
- between 2.5 and 3 hours before kick-off the executor requires 2 percentage points more edge than
  rule 4 states (a setting inherited from TIPS-EXP-003's executor);
- the half-Kelly stake (rule 5) is computed from the soft-bookmaker gap and price that triggered the
  signal, not from the Betfair edge at execution.

**Daily exposure cap.** The 20%-per-day cap compared days in server time (UTC+3) instead of UTC
until today; it now uses UTC days. No TIPS-EXP-005 bet was affected: its largest daily exposure so
far is 22 units against a cap of 200.

**Strategy Board.** From 30 September to 5 October the public Strategy Board and the admin summary
still showed TIPS-EXP-003 instead of the running TIPS-EXP-005. Fixed; the AutoBet page itself was
correct. Returns there are now shown only from 100 settled bets, as everywhere else.

## 2026-09-30 — backtest repaired, realizable CLV published, flag rule v2, TIPS-EXP-005

**Backtest repaired.** The reconstruction of value flags before 26 September 2026 had two
fidelity errors. It evaluated prices when a quote arrived but stamped the flag at the next
30-minute refresh, ignoring quotes that arrived in between. It also read `logged_at` before
2026-07-28 as UTC, although it was server time (UTC+3). Both are fixed, and the backtest was
re-run over the same matches: of 3,220 backtest flags, 2,919 are unchanged, 276 changed
(price, bookmaker, selection or time), 25 were withdrawn (kept in the database as
`flag-v1-old`, `replay_corrected`) and 3 were added. Changed rows have new seals; the previous
values remain in earlier snapshots.

**Realizable CLV.** A flag's CLV compares its price with the devigged Pinnacle close. That price
could be hours old when the flag appeared. Next to it we now publish realizable CLV: the first
price the same bookmaker quoted on the same selection after the flag was recorded, within 60
minutes and before kick-off, against the same close. Flags with no such quote are left out and
the coverage is reported. After the repair (95% intervals):
- backtest flags: CLV at signal +1.85% (±0.27, n=3,199); realizable +0.79% (±0.54), coverage
  932 flags (29%);
- live flags since 26 September: +0.50% at signal (n=16); realizable −0.07% (n=6) — too few to read;
- live Value Alerts (all candidates): +1.68% at signal (n=54); realizable +0.48% (n=21).
Most of the backtest's CLV at signal came from prices that did not survive the next quote.

**Flag rule v2** (from 2026-09-30 18:09 UTC). Exchange prices (Betfair Exchange, Matchbook) are
no longer treated as a soft bookmaker's best price: in the backtest they had CLV −0.32% (±0.65,
n=550) even before commission, against +2.29% (±0.30, n=2,649) at soft bookmakers. A flag now
needs a soft price and a Pinnacle price seen within the last 90 minutes. Flags recorded earlier
keep their rule (`flag-v1`); new ones are `flag-v2`. Value Alerts become `va-v2` (Betfair
Exchange also excluded). A gap seen only on older prices is shown as "not re-checked", not as
value and not as expired.

**AutoBet.** TIPS-EXP-003 is closed as recorded (4 settled bets): the rule change would have
altered its trigger mid-test. TIPS-EXP-005 is registered with the new trigger (`TIPS-EXP-005.md`,
SHA-256 a1ece343cecdf81b055a34e385faf401603a82a2f0bf33f40155baa13950fb05).

## 2026-09-30 (erratum) — the 14 "late" predictions were logged before kick-off; void withdrawn

The entry below was wrong about the 14 predictions. Until 27 July 2026 our pipeline stored
`logged_at` in server time (UTC+3), not UTC. Read correctly, all 14 were logged 36 to 156 minutes
before kick-off. Their void was withdrawn the same day and their results count again, as before.
The 29 September note that called 13 of them "logged after kick-off" was wrong for the same reason.
For every row logged before 2026-07-28, `logged_at_utc` is server time: subtract 3 hours.
`logged_before_kickoff` now accounts for this. The part of the entry below about the 8 replay
flags stands.

## 2026-09-30 — late predictions voided; replay flags on unplayed matches superseded

- 14 predictions were written after kick-off by pipeline errors (13 on 2026-07-25, one on
  2026-07-15; 13 of them are in this export). They are now void (`void_reason =
  logged_after_kickoff`): their result is no longer scored and they are excluded from every figure.
  The rows stay in the export with `logged_before_kickoff = 0`.
- 8 value flags reconstructed on 2026-09-26 sat on matches that had not been played yet, which
  blocked recording the live flag for those matches. They were withdrawn before kick-off (kept in
  the database as `superseded_live`, not deleted), so those matches are flagged live like any other.

## 2026-09-30 — TIPS-EXP-003: proposal step aligned with rule 1

Rule 1 of `TIPS-EXP-003.md` covers every public value flag. The step that turns flags into
proposals only picked up matches that already had a Pinnacle price when the prediction was logged.
Flags on matches where Pinnacle opened later (shown on the site from the live Pinnacle price) were
never proposed and are missing from the EXP-003 ledger — for example matches 7160 and 7648 on
28 September 2026. From 30 September 2026 they are proposed like every other flag; rule 2 (fresh
live fair price, otherwise skipped) applies to all of them. The frozen specification is unchanged,
and the missed signals are not added retroactively.

## 2026-09-29 — fields added, claims made precise

- Four fields were added at the end of every row: `value_origin` (`live` | `replay`),
  `value_recorded_at_utc`, `value_sealed_before_kickoff` and `logged_before_kickoff`.
  Existing columns keep their positions.
- The note in each snapshot now states exactly what the row `hash` covers: id, match_id, league,
  home, away, kickoff_utc, our model probabilities, the Pinnacle 1X2 prices at logging and
  logged_at. It does not cover closing prices, results or any `value_*` field.
- 13 predictions logged on 2026-07-25 were written after kick-off because of a pipeline error.
  They were in every snapshot since; they are now marked `logged_before_kickoff = 0`.
- When Pinnacle had no price at logging, the first Pinnacle price quoted after logging and before
  kick-off is filled in later, sometimes after the match. Such a row first appears in the export
  (and here) only once that price is filled in. The row `hash` includes those prices.

## 2026-09-26 — value-flag fields recomputed; flags before this date are a reconstruction

**What changed.** Between snapshots `data/track-2026-09-26T04-40-01Z.json` and
`data/track-2026-09-27T04-40-01Z.json` the `value_*` fields of 3,519 settled rows changed:
1,468 rows gained a value flag, 449 lost one, and the rest changed price, bookmaker or result.
The prediction fields and the `hash` of every row did not change, because that hash has never
covered the `value_*` fields.

**Why.** Until then, flags on settled matches were scored at the highest soft price logged for
the match (before 21 September 2026, the highest price ever seen across all bookmakers, not
necessarily one available at a given moment), and closing line value was measured against
Pinnacle's raw closing odds, margin included. That overstated the result: the site showed
+7.9% average CLV.

**What the values are now.** Every flag before 26 September 2026 was reconstructed on that day by
applying the current display rule to the prices stored before each match (`value_origin =
replay`). This is a backtest, not a record of what the site showed at the time. Its seal
(`value_commitment`) was created at reconstruction, almost always after kick-off
(`value_sealed_before_kickoff = 0`), so it only shows that the reconstruction has not changed
since it was first published (snapshot 2026-09-27T04-40-01Z). Flags recorded live, when the site
shows them, start on 26 September 2026 (`value_origin = live`): the first flag on each match is
recorded, with its seal, before kick-off (`value_recorded_at_utc`). The seal appears in the public
export once the match's prediction row is published, and this log timestamps it externally only when
a daily snapshot (07:40 Bucharest time: 04:40 UTC in summer time, 05:40 UTC in winter) falls between
the recording and kick-off.
