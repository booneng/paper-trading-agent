# Strategy changelog
Every learning step and every change to the strategy, with the evidence for it.

## 2026-11-19 15:01 UTC - daily learning (strategy v1)
Data: last 90 days; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train -4.82% (max DD 7.4%, 59 trades, win 24%) | unseen +0.68% (max DD 3.7%, 11 trades)
- No change: min_vol_ratio 0.0->0.8 looked better in training (-2.10%) but not on unseen data (+0.65%, 11 trades); rsi_max 70->65 looked better in training (-3.81%) but not on unseen data (+0.65%, 11 trades); trail_atr 2.5->3.0 looked better in training (-4.53%) but not on unseen data (+0.20%, 11 trades). Rejected as likely overfitting.
- Lessons from live trades so far: 

## 2026-11-20 05:18 UTC - manual change by Claude (strategy v2)
- **Added short selling and 8 new markets** (forex: EUR/USD, GBP/USD, AUD/USD, NZD/USD; commodities: gold, silver, WTI crude, copper) in agent v2.1, at the user's request.
- **CHANGED risk per trade: 0.01 -> 0.0075**, and max open positions capped at 5. Reason: with 11 markets and both sides, the agent trades about twice as often and holds more positions at once; in a 90-day simulation at 1% risk, drawdowns reached 15-27%, too close to the 20% safety halt.

## 2026-11-20 06:03 UTC - daily learning (strategy v2, agent 2.1)
Data: last 90 days, 3 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train -9.72% (max DD 13.3%, 113 trades, win 27%) | unseen +2.36% (max DD 4.9%, 37 trades)
- By side and market over all 90 days: long 63 trades -70.08 USD; short 87 trades -13.83 USD; crypto 150 trades -83.92 USD
- No change: min_vol_ratio 0.0->0.8 looked better in training (-4.56%) but not on unseen data (-0.94%, 31 trades); cross_lookback 3->1 looked better in training (-5.95%) but not on unseen data (+1.89%, 30 trades); min_er 0.0->0.1 looked better in training (-7.32%) but not on unseen data (+1.28%, 26 trades). Rejected as likely overfitting.
- Lessons from live trades so far: No closed trades yet - nothing to learn from live trading so far.

## 2026-11-20 06:10 UTC - daily learning (strategy v2, agent 2.2)
Data: last 90 days, 7 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train -12.39% (max DD 16.1%, 147 trades, win 28%) | unseen +4.56% (max DD 4.6%, 67 trades)
- By side and market over all 90 days: long 87 trades -120.67 USD; short 127 trades +32.00 USD; crypto 147 trades -61.72 USD; forex 21 trades -24.88 USD; commodity 46 trades -2.06 USD
- No change: min_er 0.0->0.1 looked better in training (-7.37%) but not on unseen data (-0.39%, 48 trades); min_vol_ratio 0.0->0.8 looked better in training (-9.59%) but not on unseen data (+3.44%, 54 trades); cross_lookback 3->1 looked better in training (-9.73%) but not on unseen data (+2.46%, 56 trades). Rejected as likely overfitting.
- Lessons from live trades so far: No closed trades yet - nothing to learn from live trading so far.

## 2026-11-20 06:42 UTC - moved to the cloud
The agent now runs hourly on GitHub Actions instead of the Mac. Account, settings and history carried over unchanged.

## 2026-11-21 12:33 UTC - daily learning (strategy v2, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train -13.10% (max DD 22.6%, 257 trades, win 32%) | unseen +7.24% (max DD 13.1%, 147 trades)
- By side and market over all 90 days: long 174 trades -82.26 USD; short 230 trades +21.63 USD; crypto 131 trades +3.19 USD; forex 146 trades +84.45 USD; commodity 127 trades -148.27 USD
- **CHANGED minimum volume vs average: 0.0 -> 0.8** (now v3). Train -13.10% -> -0.95%, unseen +7.24% -> +10.20%, unseen max DD 13.1% -> 11.4%.
- Lessons from live trades so far: 1 closed trades so far - not enough for reliable patterns (needs ~8+ per group).

## 2026-11-21 20:04 UTC - daily learning (strategy v3, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train -2.22% (max DD 13.5%, 225 trades, win 33%) | unseen +9.38% (max DD 11.4%, 129 trades)
- By side and market over all 90 days: long 155 trades -5.36 USD; short 199 trades +75.85 USD; crypto 110 trades +8.60 USD; forex 148 trades +110.97 USD; commodity 96 trades -49.09 USD
- No change: take_profit_atr 4.0->5.0 looked better in training (+1.21%) but not on unseen data (+8.82%, 130 trades); stop_atr 2.0->2.5 looked better in training (-2.08%) but not on unseen data (+7.94%, 127 trades); min_er 0.0->0.1 looked better in training (-3.68%) but not on unseen data (+5.90%, 104 trades). Rejected as likely overfitting.
- Lessons from live trades so far: 1 closed trades so far - not enough for reliable patterns (needs ~8+ per group).

## 2026-11-22 00:19 UTC - daily learning (strategy v3, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +1.05% (max DD 13.5%, 227 trades, win 34%) | unseen +7.28% (max DD 11.4%, 127 trades)
- By side and market over all 90 days: long 155 trades -1.86 USD; short 199 trades +80.68 USD; crypto 110 trades +9.38 USD; forex 148 trades +110.98 USD; commodity 96 trades -41.55 USD
- No change: take_profit_atr 4.0->5.0 looked better in training (+1.95%) but not on unseen data (+6.17%, 128 trades); stop_atr 2.0->2.5 looked better in training (+0.64%) but not on unseen data (+5.89%, 125 trades); min_er 0.0->0.1 looked better in training (-0.56%) but not on unseen data (+3.70%, 102 trades). Rejected as likely overfitting.
- Lessons from live trades so far: 1 closed trades so far - not enough for reliable patterns (needs ~8+ per group).

## 2026-11-22 07:57 UTC - daily learning (strategy v3, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train -2.02% (max DD 13.5%, 227 trades, win 33%) | unseen +7.98% (max DD 11.4%, 126 trades)
- By side and market over all 90 days: long 155 trades -3.47 USD; short 198 trades +54.36 USD; crypto 110 trades +9.36 USD; forex 148 trades +110.84 USD; commodity 95 trades -69.31 USD
- No change: min_er 0.0->0.1 looked better in training (-2.10%) but not on unseen data (+4.39%, 101 trades); take_profit_atr 4.0->5.0 looked better in training (-0.47%) but not on unseen data (+6.87%, 127 trades); stop_atr 2.0->2.5 looked better in training (-2.09%) but not on unseen data (+6.61%, 124 trades). Rejected as likely overfitting.
- Lessons from live trades so far: 1 closed trades so far - not enough for reliable patterns (needs ~8+ per group).

## 2026-11-22 16:13 UTC - daily learning (strategy v3, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +1.01% (max DD 13.5%, 227 trades, win 34%) | unseen +6.30% (max DD 11.4%, 125 trades)
- By side and market over all 90 days: long 153 trades -12.83 USD; short 199 trades +89.43 USD; crypto 110 trades +16.79 USD; forex 146 trades +101.14 USD; commodity 96 trades -41.33 USD
- No change: min_er 0.0->0.1 looked better in training (+0.71%) but not on unseen data (+2.22%, 101 trades); take_profit_atr 4.0->5.0 looked better in training (+1.59%) but not on unseen data (+4.81%, 126 trades); stop_atr 2.0->2.5 looked better in training (+0.50%) but not on unseen data (+5.02%, 123 trades). Rejected as likely overfitting.
- Lessons from live trades so far: 3 closed trades so far - not enough for reliable patterns (needs ~8+ per group).

## 2026-11-22 22:26 UTC - daily learning (strategy v3, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +0.83% (max DD 13.5%, 225 trades, win 35%) | unseen +6.31% (max DD 11.4%, 125 trades)
- By side and market over all 90 days: long 152 trades -9.39 USD; short 198 trades +80.18 USD; crypto 108 trades +25.48 USD; forex 146 trades +101.07 USD; commodity 96 trades -55.76 USD
- No change: take_profit_atr 4.0->5.0 looked better in training (+2.90%) but not on unseen data (+4.82%, 126 trades); min_er 0.0->0.1 looked better in training (+0.15%) but not on unseen data (+2.25%, 101 trades); stop_atr 2.0->2.5 looked better in training (+0.34%) but not on unseen data (+5.03%, 123 trades). Rejected as likely overfitting.
- Lessons from live trades so far: 3 closed trades so far - not enough for reliable patterns (needs ~8+ per group).

## 2026-11-23 03:41 UTC - daily learning (strategy v3, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +4.00% (max DD 13.5%, 221 trades, win 35%) | unseen +5.13% (max DD 11.3%, 125 trades)
- By side and market over all 90 days: long 149 trades -3.48 USD; short 197 trades +92.87 USD; crypto 106 trades +17.99 USD; forex 145 trades +117.28 USD; commodity 95 trades -45.87 USD
- No change: min_er 0.0->0.1 looked better in training (+4.35%) but not on unseen data (+1.52%, 100 trades); stop_atr 2.0->2.5 looked better in training (+3.97%) but not on unseen data (+4.03%, 123 trades); take_profit_atr 4.0->5.0 looked better in training (+4.52%) but not on unseen data (+3.65%, 126 trades). Rejected as likely overfitting.
- Lessons from live trades so far: All short trades: 4 trades, win rate 25%, -0.21R avg, -4.89 USD.

## 2026-11-23 07:12 UTC - daily learning (strategy v3, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +2.43% (max DD 13.5%, 221 trades, win 35%) | unseen +5.18% (max DD 11.4%, 125 trades)
- By side and market over all 90 days: long 149 trades -4.69 USD; short 197 trades +79.35 USD; crypto 106 trades +17.77 USD; forex 145 trades +117.52 USD; commodity 95 trades -60.63 USD
- No change: min_er 0.0->0.1 looked better in training (+2.83%) but not on unseen data (+1.25%, 100 trades); take_profit_atr 4.0->5.0 looked better in training (+4.34%) but not on unseen data (+3.70%, 126 trades); stop_atr 2.0->2.5 looked better in training (+2.71%) but not on unseen data (+3.88%, 123 trades). Rejected as likely overfitting.
- Lessons from live trades so far: All short trades: 4 trades, win rate 25%, -0.21R avg, -4.89 USD.

## 2026-11-24 08:07 UTC - daily learning (strategy v3, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +0.78% (max DD 13.5%, 217 trades, win 34%) | unseen +10.23% (max DD 9.2%, 124 trades)
- By side and market over all 90 days: long 147 trades -39.32 USD; short 194 trades +138.97 USD; crypto 101 trades +18.87 USD; forex 145 trades +126.58 USD; commodity 95 trades -45.80 USD
- No change: min_er 0.0->0.1 looked better in training (+0.97%) but not on unseen data (+6.22%, 100 trades); stop_atr 2.0->2.5 looked better in training (+1.32%) but not on unseen data (+8.77%, 122 trades); take_profit_atr 4.0->5.0 looked better in training (+1.25%) but not on unseen data (+9.40%, 125 trades). Rejected as likely overfitting.
- Lessons from live trades so far: All short trades: 6 trades, win rate 50%, +0.51R avg, +19.82 USD. All forex trades: 4 trades, win rate 75%, +1.27R avg, +34.21 USD.

## 2026-11-25 08:21 UTC - daily learning (strategy v3, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +0.79% (max DD 13.5%, 218 trades, win 34%) | unseen +11.23% (max DD 9.2%, 129 trades)
- By side and market over all 90 days: long 148 trades -48.63 USD; short 199 trades +138.82 USD; crypto 102 trades +16.79 USD; forex 147 trades +119.43 USD; commodity 98 trades -46.03 USD
- **CHANGED stop-loss distance (ATR): 2.0 -> 2.5** (now v4). Train +0.79% -> +1.24%, unseen +11.23% -> +10.34%, unseen max DD 9.2% -> 6.6%. Evidence: live journal: 1 'stopped out, then price recovered' trades, win rate 0%, -1.02R avg; live journal: 4 'reversed right after entry' trades, win rate 0%, -1.02R avg.
- Lessons from live trades so far: All short trades: 9 trades, win rate 44%, +0.43R avg, +18.17 USD. All forex trades: 6 trades, win rate 50%, +0.56R avg, +27.50 USD. All commodity trades: 4 trades, win rate 25%, -0.05R avg, -9.59 USD.

## 2026-11-26 09:07 UTC - daily learning (strategy v4, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +1.61% (max DD 11.5%, 217 trades, win 34%) | unseen +7.92% (max DD 6.6%, 132 trades)
- By side and market over all 90 days: long 147 trades -84.00 USD; short 202 trades +175.88 USD; crypto 103 trades -14.39 USD; forex 150 trades +133.48 USD; commodity 96 trades -27.20 USD
- **CHANGED maximum directional RSI to enter: 70 -> 65** (now v5). Train +1.61% -> +2.37%, unseen +7.92% -> +8.53%, unseen max DD 6.6% -> 7.2%. Evidence: live journal: 1 'long entered with RSI > 65' trades, win rate 0%, -0.79R avg.
- Lessons from live trades so far: Trades with lower trend efficiency (split at 0.148) did better: +0.29R vs -0.08R per trade. Trades with higher distance beyond the slow EMA (split at 1.66) did better: +0.38R vs -0.22R per trade. All short trades: 14 trades, win rate 50%, +0.32R avg, +18.37 USD. All crypto trades: 4 trades, win rate 50%, -0.43R avg, -11.61 USD. All forex trades: 9 trades, win rate 44%, +0.40R avg, +24.93 USD. All commodity trades: 4 trades, win rate 25%, -0.05R avg, -9.59 USD.

## 2026-11-27 11:13 UTC - daily learning (strategy v5, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train -1.91% (max DD 11.8%, 194 trades, win 34%) | unseen +10.84% (max DD 4.6%, 115 trades)
- By side and market over all 90 days: long 129 trades -77.75 USD; short 180 trades +174.14 USD; crypto 92 trades -2.79 USD; forex 135 trades +136.74 USD; commodity 82 trades -37.57 USD
- **CHANGED minimum directional RSI to enter: 45 -> 50** (now v6). Train -1.91% -> -1.68%, unseen +10.84% -> +11.67%, unseen max DD 4.6% -> 4.6%.
- Lessons from live trades so far: Trades with higher distance beyond the slow EMA (split at 1.66) did better: +0.27R vs -0.24R per trade. All long trades: 4 trades, win rate 0%, -0.88R avg, -20.18 USD. All short trades: 15 trades, win rate 47%, +0.26R avg, +14.85 USD. All crypto trades: 4 trades, win rate 50%, -0.43R avg, -11.61 USD. All forex trades: 11 trades, win rate 36%, +0.21R avg, +15.87 USD. All commodity trades: 4 trades, win rate 25%, -0.05R avg, -9.59 USD.

## 2026-11-28 11:16 UTC - daily learning (strategy v6, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train -5.73% (max DD 11.6%, 196 trades, win 33%) | unseen +13.21% (max DD 4.2%, 107 trades)
- By side and market over all 90 days: long 124 trades -83.08 USD; short 179 trades +154.63 USD; crypto 87 trades -9.13 USD; forex 137 trades +126.49 USD; commodity 79 trades -45.82 USD
- No change: ema_trend 100->150 looked better in training (-2.84%) but not on unseen data (+11.10%, 97 trades); cross_lookback 3->1 looked better in training (-4.62%) but not on unseen data (+10.03%, 74 trades); rsi_max 65->70 looked better in training (-5.61%) but not on unseen data (+11.60%, 119 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with lower RSI in the trade's direction (split at 61.6) did better: +0.17R vs -0.21R per trade. Trades with higher distance beyond the slow EMA (split at 1.69) did better: +0.33R vs -0.38R per trade. Trades with higher trend slope (split at 0.029) did better: +0.30R vs -0.35R per trade. All long trades: 7 trades, win rate 14%, -0.64R avg, -27.57 USD. All short trades: 15 trades, win rate 47%, +0.26R avg, +14.85 USD. All crypto trades: 4 trades, win rate 50%, -0.43R avg, -11.61 USD. All forex trades: 14 trades, win rate 36%, +0.10R avg, +8.48 USD. All commodity trades: 4 trades, win rate 25%, -0.05R avg, -9.59 USD. 'entered late / overextended' trades lose: 5 trades, win rate 20%, -0.51R each, -12.59 USD total.

## 2026-11-29 12:07 UTC - daily learning (strategy v6, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train -6.09% (max DD 11.6%, 202 trades, win 33%) | unseen +13.03% (max DD 4.2%, 99 trades)
- By side and market over all 90 days: long 127 trades -89.23 USD; short 174 trades +136.89 USD; crypto 88 trades +1.27 USD; forex 138 trades +120.39 USD; commodity 75 trades -73.99 USD
- No change: ema_trend 100->150 looked better in training (-2.92%) but not on unseen data (+8.79%, 91 trades); cross_lookback 3->1 looked better in training (-5.53%) but not on unseen data (+11.63%, 68 trades); stop_atr 2.5->3.0 looked better in training (-5.64%) but not on unseen data (+9.58%, 104 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with lower RSI in the trade's direction (split at 61.6) did better: +0.17R vs -0.21R per trade. Trades with higher distance beyond the slow EMA (split at 1.69) did better: +0.33R vs -0.38R per trade. Trades with higher trend slope (split at 0.029) did better: +0.30R vs -0.35R per trade. All long trades: 7 trades, win rate 14%, -0.64R avg, -27.57 USD. All short trades: 15 trades, win rate 47%, +0.26R avg, +14.85 USD. All crypto trades: 4 trades, win rate 50%, -0.43R avg, -11.61 USD. All forex trades: 14 trades, win rate 36%, +0.10R avg, +8.48 USD. All commodity trades: 4 trades, win rate 25%, -0.05R avg, -9.59 USD. 'entered late / overextended' trades lose: 5 trades, win rate 20%, -0.51R each, -12.59 USD total.

## 2026-11-30 12:13 UTC - daily learning (strategy v6, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train -4.76% (max DD 11.6%, 207 trades, win 33%) | unseen +15.97% (max DD 4.2%, 100 trades)
- By side and market over all 90 days: long 127 trades -93.07 USD; short 180 trades +202.22 USD; crypto 89 trades +0.29 USD; forex 139 trades +152.29 USD; commodity 79 trades -43.44 USD
- No change: ema_trend 100->150 looked better in training (-0.69%) but not on unseen data (+11.96%, 91 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with lower RSI in the trade's direction (split at 61.6) did better: +0.37R vs -0.24R per trade. Trades with higher volume vs average (split at 1) did better: +0.24R vs -0.57R per trade. Trades with higher trend slope (split at 0.015) did better: +0.32R vs -0.19R per trade. All long trades: 9 trades, win rate 11%, -0.65R avg, -36.15 USD. All short trades: 19 trades, win rate 58%, +0.40R avg, +41.27 USD. All crypto trades: 8 trades, win rate 50%, -0.31R avg, -15.34 USD. All forex trades: 16 trades, win rate 44%, +0.28R avg, +30.04 USD. All commodity trades: 4 trades, win rate 25%, -0.05R avg, -9.59 USD. 'entered late / overextended' trades lose: 5 trades, win rate 20%, -0.51R each, -12.59 USD total.

## 2026-12-01 13:07 UTC - daily learning (strategy v6, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train -2.77% (max DD 11.6%, 205 trades, win 34%) | unseen +13.59% (max DD 5.1%, 104 trades)
- By side and market over all 90 days: long 123 trades -83.39 USD; short 186 trades +162.30 USD; crypto 91 trades -22.83 USD; forex 136 trades +170.30 USD; commodity 82 trades -68.56 USD
- No change: ema_trend 100->150 looked better in training (+0.75%) but not on unseen data (+9.20%, 95 trades); rsi_max 65->70 looked better in training (-2.45%) but not on unseen data (+12.78%, 116 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher volume vs average (split at 1) did better: +0.16R vs -0.57R per trade. Trades with higher share of its asset class trending the same way (split at 1) did better: +0.16R vs -0.45R per trade. All long trades: 9 trades, win rate 11%, -0.65R avg, -36.15 USD. All short trades: 24 trades, win rate 50%, +0.28R avg, +28.46 USD. All crypto trades: 11 trades, win rate 36%, -0.37R avg, -28.23 USD. All forex trades: 17 trades, win rate 47%, +0.35R avg, +36.56 USD. All commodity trades: 5 trades, win rate 20%, -0.20R avg, -16.02 USD. 'entered late / overextended' trades lose: 5 trades, win rate 20%, -0.51R each, -12.59 USD total.

## 2026-12-02 14:07 UTC - daily learning (strategy v6, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train -0.77% (max DD 11.6%, 200 trades, win 34%) | unseen +12.06% (max DD 5.8%, 112 trades)
- By side and market over all 90 days: long 125 trades -83.98 USD; short 187 trades +179.51 USD; crypto 91 trades -36.90 USD; forex 137 trades +172.06 USD; commodity 84 trades -39.63 USD
- No change: ema_trend 100->150 looked better in training (+3.26%) but not on unseen data (+7.71%, 103 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher volume vs average (split at 1) did better: +0.06R vs -0.57R per trade. Trades with higher share of its asset class trending the same way (split at 1) did better: +0.09R vs -0.37R per trade. All long trades: 13 trades, win rate 8%, -0.54R avg, -45.53 USD. All short trades: 27 trades, win rate 44%, +0.21R avg, +22.30 USD. All crypto trades: 13 trades, win rate 31%, -0.36R avg, -32.92 USD. All forex trades: 21 trades, win rate 38%, +0.22R avg, +25.90 USD. All commodity trades: 6 trades, win rate 17%, -0.21R avg, -16.22 USD. 'most of its asset class trended the other way' trades lose: 4 trades, win rate 0%, -0.62R each, -19.05 USD total. 'entered late / overextended' trades lose: 5 trades, win rate 20%, -0.51R each, -12.59 USD total.

## 2026-12-03 15:07 UTC - daily learning (strategy v6, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train -2.25% (max DD 11.5%, 200 trades, win 34%) | unseen +12.37% (max DD 6.2%, 115 trades)
- By side and market over all 90 days: long 126 trades -89.99 USD; short 189 trades +185.19 USD; crypto 92 trades -25.41 USD; forex 138 trades +173.94 USD; commodity 85 trades -53.33 USD
- No change: ema_trend 100->150 looked better in training (-0.09%) but not on unseen data (+7.44%, 107 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with lower RSI in the trade's direction (split at 61.4) did better: +0.16R vs -0.14R per trade. Trades with higher volume vs average (split at 1) did better: +0.06R vs -0.29R per trade. Trades with higher share of its asset class trending the same way (split at 1) did better: +0.18R vs -0.41R per trade. All long trades: 15 trades, win rate 7%, -0.56R avg, -54.93 USD. All short trades: 29 trades, win rate 48%, +0.30R avg, +38.50 USD. All crypto trades: 14 trades, win rate 36%, -0.23R avg, -23.10 USD. All forex trades: 23 trades, win rate 39%, +0.22R avg, +23.92 USD. All commodity trades: 7 trades, win rate 14%, -0.20R avg, -17.25 USD. 'most of its asset class trended the other way' trades lose: 5 trades, win rate 0%, -0.72R each, -27.42 USD total. 'entered late / overextended' trades lose: 5 trades, win rate 20%, -0.51R each, -12.59 USD total.

## 2026-12-04 16:12 UTC - daily learning (strategy v6, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +1.18% (max DD 11.6%, 199 trades, win 35%) | unseen +11.23% (max DD 6.2%, 109 trades)
- By side and market over all 90 days: long 125 trades -71.40 USD; short 183 trades +195.42 USD; crypto 89 trades -11.25 USD; forex 138 trades +158.94 USD; commodity 81 trades -23.67 USD
- No change: ema_trend 100->150 looked better in training (+3.25%) but not on unseen data (+9.66%, 103 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher volume vs average (split at 1) did better: +0.10R vs -0.29R per trade. Trades with higher share of its asset class trending the same way (split at 1) did better: +0.22R vs -0.41R per trade. All long trades: 15 trades, win rate 7%, -0.56R avg, -54.93 USD. All short trades: 30 trades, win rate 50%, +0.34R avg, +49.88 USD. All crypto trades: 14 trades, win rate 36%, -0.23R avg, -23.10 USD. All forex trades: 24 trades, win rate 42%, +0.27R avg, +35.29 USD. All commodity trades: 7 trades, win rate 14%, -0.20R avg, -17.25 USD. 'most of its asset class trended the other way' trades lose: 5 trades, win rate 0%, -0.72R each, -27.42 USD total. 'entered late / overextended' trades lose: 5 trades, win rate 20%, -0.51R each, -12.59 USD total.

## 2026-12-05 16:14 UTC - daily learning (strategy v6, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +4.03% (max DD 11.6%, 202 trades, win 35%) | unseen +10.52% (max DD 6.2%, 104 trades)
- By side and market over all 90 days: long 121 trades -81.09 USD; short 185 trades +228.70 USD; crypto 87 trades -9.85 USD; forex 138 trades +185.68 USD; commodity 81 trades -28.21 USD
- No change: stop_atr 2.5->2.0 looked better in training (+5.69%) but not on unseen data (+8.33%, 104 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher volume vs average (split at 1) did better: +0.10R vs -0.29R per trade. Trades with higher share of its asset class trending the same way (split at 1) did better: +0.22R vs -0.41R per trade. All long trades: 15 trades, win rate 7%, -0.56R avg, -54.93 USD. All short trades: 30 trades, win rate 50%, +0.34R avg, +49.88 USD. All crypto trades: 14 trades, win rate 36%, -0.23R avg, -23.10 USD. All forex trades: 24 trades, win rate 42%, +0.27R avg, +35.29 USD. All commodity trades: 7 trades, win rate 14%, -0.20R avg, -17.25 USD. 'most of its asset class trended the other way' trades lose: 5 trades, win rate 0%, -0.72R each, -27.42 USD total. 'entered late / overextended' trades lose: 5 trades, win rate 20%, -0.51R each, -12.59 USD total.

## 2026-12-06 17:07 UTC - daily learning (strategy v6, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +3.00% (max DD 11.6%, 203 trades, win 34%) | unseen +10.68% (max DD 6.2%, 103 trades)
- By side and market over all 90 days: long 122 trades -83.25 USD; short 184 trades +223.78 USD; crypto 86 trades -11.44 USD; forex 139 trades +197.07 USD; commodity 81 trades -45.09 USD
- No change: stop_atr 2.5->2.0 looked better in training (+4.42%) but not on unseen data (+7.64%, 103 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher volume vs average (split at 1) did better: +0.10R vs -0.29R per trade. Trades with higher share of its asset class trending the same way (split at 1) did better: +0.22R vs -0.41R per trade. All long trades: 15 trades, win rate 7%, -0.56R avg, -54.93 USD. All short trades: 30 trades, win rate 50%, +0.34R avg, +49.88 USD. All crypto trades: 14 trades, win rate 36%, -0.23R avg, -23.10 USD. All forex trades: 24 trades, win rate 42%, +0.27R avg, +35.29 USD. All commodity trades: 7 trades, win rate 14%, -0.20R avg, -17.25 USD. 'most of its asset class trended the other way' trades lose: 5 trades, win rate 0%, -0.72R each, -27.42 USD total. 'entered late / overextended' trades lose: 5 trades, win rate 20%, -0.51R each, -12.59 USD total.

## 2026-12-07 18:07 UTC - daily learning (strategy v6, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +0.40% (max DD 11.6%, 208 trades, win 33%) | unseen +13.72% (max DD 6.2%, 95 trades)
- By side and market over all 90 days: long 119 trades -89.42 USD; short 184 trades +211.67 USD; crypto 84 trades -21.46 USD; forex 137 trades +191.95 USD; commodity 82 trades -48.24 USD
- No change: min_er 0.0->0.1 looked better in training (+1.65%) but not on unseen data (+7.55%, 71 trades); stop_atr 2.5->2.0 looked better in training (+2.94%) but not on unseen data (+10.62%, 95 trades); rsi_max 65->70 looked better in training (+1.57%) but not on unseen data (+13.22%, 107 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with lower RSI in the trade's direction (split at 61.4) did better: +0.22R vs -0.16R per trade. Trades with higher volume vs average (split at 1) did better: +0.09R vs -0.29R per trade. Trades with higher share of its asset class trending the same way (split at 1) did better: +0.20R vs -0.41R per trade. All long trades: 16 trades, win rate 6%, -0.55R avg, -58.21 USD. All short trades: 30 trades, win rate 50%, +0.34R avg, +49.88 USD. All crypto trades: 14 trades, win rate 36%, -0.23R avg, -23.10 USD. All forex trades: 24 trades, win rate 42%, +0.27R avg, +35.29 USD. All commodity trades: 8 trades, win rate 12%, -0.23R avg, -20.53 USD. 'most of its asset class trended the other way' trades lose: 5 trades, win rate 0%, -0.72R each, -27.42 USD total. 'entered late / overextended' trades lose: 6 trades, win rate 17%, -0.49R each, -15.87 USD total.

## 2026-12-08 18:15 UTC - daily learning (strategy v6, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +2.11% (max DD 11.6%, 206 trades, win 34%) | unseen +11.48% (max DD 6.3%, 99 trades)
- By side and market over all 90 days: long 119 trades -83.41 USD; short 186 trades +223.98 USD; crypto 84 trades -21.92 USD; forex 136 trades +202.95 USD; commodity 85 trades -40.46 USD
- No change: min_er 0.0->0.1 looked better in training (+3.26%) but not on unseen data (+6.89%, 75 trades); stop_atr 2.5->2.0 looked better in training (+4.61%) but not on unseen data (+8.52%, 99 trades); rsi_max 65->70 looked better in training (+2.96%) but not on unseen data (+10.69%, 111 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher share of its asset class trending the same way (split at 1) did better: +0.17R vs -0.30R per trade. All long trades: 16 trades, win rate 6%, -0.55R avg, -58.21 USD. All short trades: 35 trades, win rate 49%, +0.27R avg, +44.72 USD. All crypto trades: 14 trades, win rate 36%, -0.23R avg, -23.10 USD. All forex trades: 27 trades, win rate 41%, +0.20R avg, +26.30 USD. All commodity trades: 10 trades, win rate 20%, -0.13R avg, -16.69 USD. 'most of its asset class trended the other way' trades lose: 6 trades, win rate 17%, -0.35R each, -15.88 USD total. 'entered late / overextended' trades lose: 6 trades, win rate 17%, -0.49R each, -15.87 USD total.

## 2026-12-09 19:19 UTC - daily learning (strategy v6, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train -1.49% (max DD 11.5%, 203 trades, win 34%) | unseen +10.39% (max DD 8.5%, 104 trades)
- By side and market over all 90 days: long 116 trades -109.27 USD; short 191 trades +188.98 USD; crypto 87 trades -47.36 USD; forex 133 trades +187.80 USD; commodity 87 trades -60.73 USD
- No change: stop_atr 2.5->2.0 looked better in training (+0.53%) but not on unseen data (+6.35%, 105 trades); rsi_max 65->70 looked better in training (-0.63%) but not on unseen data (+8.04%, 118 trades); min_er 0.0->0.1 looked better in training (-1.53%) but not on unseen data (+6.34%, 79 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher share of its asset class trending the same way (split at 1) did better: +0.10R vs -0.33R per trade. All long trades: 16 trades, win rate 6%, -0.55R avg, -58.21 USD. All short trades: 40 trades, win rate 42%, +0.16R avg, +20.38 USD. All crypto trades: 17 trades, win rate 29%, -0.30R avg, -37.65 USD. All forex trades: 27 trades, win rate 41%, +0.20R avg, +26.30 USD. All commodity trades: 12 trades, win rate 17%, -0.22R avg, -26.48 USD. 'most of its asset class trended the other way' trades lose: 6 trades, win rate 17%, -0.35R each, -15.88 USD total. 'entered late / overextended' trades lose: 6 trades, win rate 17%, -0.49R each, -15.87 USD total.

## 2026-12-10 20:07 UTC - daily learning (strategy v6, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train -0.10% (max DD 11.6%, 204 trades, win 34%) | unseen +8.14% (max DD 11.0%, 112 trades)
- By side and market over all 90 days: long 121 trades -152.26 USD; short 195 trades +225.38 USD; crypto 88 trades -47.32 USD; forex 136 trades +205.88 USD; commodity 92 trades -85.44 USD
- No change: stop_atr 2.5->2.0 looked better in training (+2.23%) but not on unseen data (+4.53%, 112 trades); rsi_max 65->70 looked better in training (+0.72%) but not on unseen data (+7.99%, 123 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher volume vs average (split at 1) did better: +0.03R vs -0.32R per trade. Trades with higher share of its asset class trending the same way (split at 1) did better: +0.08R vs -0.24R per trade. All long trades: 22 trades, win rate 9%, -0.57R avg, -86.15 USD. All short trades: 44 trades, win rate 45%, +0.23R avg, +45.89 USD. All crypto trades: 18 trades, win rate 33%, -0.28R avg, -37.50 USD. All forex trades: 31 trades, win rate 45%, +0.30R avg, +55.23 USD. All commodity trades: 17 trades, win rate 12%, -0.40R avg, -57.99 USD. 'entered late / overextended' trades lose: 7 trades, win rate 29%, -0.42R each, -15.71 USD total.

## 2026-12-11 21:07 UTC - daily learning (strategy v6, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train -1.17% (max DD 11.5%, 208 trades, win 34%) | unseen +11.42% (max DD 11.2%, 108 trades)
- By side and market over all 90 days: long 121 trades -136.66 USD; short 195 trades +235.57 USD; crypto 88 trades -30.58 USD; forex 137 trades +205.51 USD; commodity 91 trades -76.02 USD
- No change: rsi_max 65->70 looked better in training (+0.40%) but not on unseen data (+10.28%, 118 trades); stop_atr 2.5->2.0 looked better in training (+0.76%) but not on unseen data (+7.86%, 108 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher share of its asset class trending the same way (split at 1) did better: +0.14R vs -0.24R per trade. All long trades: 22 trades, win rate 9%, -0.57R avg, -86.15 USD. All short trades: 46 trades, win rate 48%, +0.28R avg, +67.79 USD. All crypto trades: 19 trades, win rate 37%, -0.19R avg, -26.79 USD. All forex trades: 31 trades, win rate 45%, +0.30R avg, +55.23 USD. All commodity trades: 18 trades, win rate 17%, -0.30R avg, -46.80 USD. 'entered late / overextended' trades lose: 7 trades, win rate 29%, -0.42R each, -15.71 USD total.

## 2026-12-12 22:07 UTC - daily learning (strategy v6, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +1.18% (max DD 11.6%, 218 trades, win 34%) | unseen +10.50% (max DD 11.0%, 99 trades)
- By side and market over all 90 days: long 120 trades -139.44 USD; short 197 trades +257.65 USD; crypto 90 trades -36.08 USD; forex 136 trades +219.62 USD; commodity 91 trades -65.34 USD
- No change: rsi_max 65->70 looked better in training (+3.23%) but not on unseen data (+8.84%, 107 trades); stop_atr 2.5->2.0 looked better in training (+4.31%) but not on unseen data (+6.67%, 99 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher share of its asset class trending the same way (split at 1) did better: +0.14R vs -0.24R per trade. All long trades: 22 trades, win rate 9%, -0.57R avg, -86.15 USD. All short trades: 47 trades, win rate 49%, +0.28R avg, +67.86 USD. All crypto trades: 20 trades, win rate 40%, -0.18R avg, -26.71 USD. All forex trades: 31 trades, win rate 45%, +0.30R avg, +55.23 USD. All commodity trades: 18 trades, win rate 17%, -0.30R avg, -46.80 USD. 'entered late / overextended' trades lose: 7 trades, win rate 29%, -0.42R each, -15.71 USD total.

## 2026-12-13 23:07 UTC - daily learning (strategy v6, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train -2.42% (max DD 11.6%, 215 trades, win 33%) | unseen +10.92% (max DD 11.0%, 99 trades)
- By side and market over all 90 days: long 118 trades -169.38 USD; short 196 trades +256.29 USD; crypto 88 trades -64.44 USD; forex 136 trades +211.99 USD; commodity 90 trades -60.64 USD
- **CHANGED trend EMA length: 100 -> 150** (now v7). Train -2.42% -> -1.86%, unseen +10.92% -> +11.90%, unseen max DD 11.0% -> 10.5%. Evidence: live journal: 8 'most of its asset class trended the other way' trades, win rate 25%, -0.15R avg.
- Lessons from live trades so far: Trades with higher share of its asset class trending the same way (split at 1) did better: +0.14R vs -0.26R per trade. All long trades: 22 trades, win rate 9%, -0.57R avg, -86.15 USD. All short trades: 48 trades, win rate 48%, +0.26R avg, +63.25 USD. All crypto trades: 21 trades, win rate 38%, -0.21R avg, -31.33 USD. All forex trades: 31 trades, win rate 45%, +0.30R avg, +55.23 USD. All commodity trades: 18 trades, win rate 17%, -0.30R avg, -46.80 USD. 'entered late / overextended' trades lose: 7 trades, win rate 29%, -0.42R each, -15.71 USD total.

## 2026-12-14 23:12 UTC - daily learning (strategy v7, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train -2.61% (max DD 11.4%, 203 trades, win 33%) | unseen +11.82% (max DD 10.5%, 93 trades)
- By side and market over all 90 days: long 98 trades -106.01 USD; short 198 trades +197.68 USD; crypto 91 trades -32.57 USD; forex 123 trades +126.74 USD; commodity 82 trades -2.50 USD
- No change: min_er 0.0->0.1 looked better in training (-1.64%) but not on unseen data (+11.22%, 75 trades); stop_atr 2.5->2.0 looked better in training (-0.23%) but not on unseen data (+8.94%, 92 trades); trail_atr 2.5->3.0 looked better in training (-1.85%) but not on unseen data (+7.35%, 89 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher share of its asset class trending the same way (split at 1) did better: +0.17R vs -0.26R per trade. All long trades: 22 trades, win rate 9%, -0.57R avg, -86.15 USD. All short trades: 53 trades, win rate 49%, +0.28R avg, +80.75 USD. All crypto trades: 26 trades, win rate 42%, -0.07R avg, -13.82 USD. All forex trades: 31 trades, win rate 45%, +0.30R avg, +55.23 USD. All commodity trades: 18 trades, win rate 17%, -0.30R avg, -46.80 USD. 'stopped out, then price recovered' trades lose: 4 trades, win rate 0%, -1.02R each, -29.78 USD total. 'entered late / overextended' trades lose: 7 trades, win rate 29%, -0.42R each, -15.71 USD total.

## 2026-12-16 00:07 UTC - daily learning (strategy v7, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train -2.89% (max DD 11.4%, 204 trades, win 33%) | unseen +11.67% (max DD 10.5%, 94 trades)
- By side and market over all 90 days: long 98 trades -106.18 USD; short 200 trades +193.91 USD; crypto 91 trades -32.49 USD; forex 124 trades +127.51 USD; commodity 83 trades -7.29 USD
- No change: min_er 0.0->0.1 looked better in training (-1.64%) but not on unseen data (+10.74%, 77 trades); stop_atr 2.5->2.0 looked better in training (-0.60%) but not on unseen data (+8.49%, 93 trades); trail_atr 2.5->3.0 looked better in training (-2.14%) but not on unseen data (+7.20%, 90 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher share of its asset class trending the same way (split at 1) did better: +0.19R vs -0.26R per trade. Trades with higher trend slope (split at 0.003) did better: +0.20R vs -0.12R per trade. All long trades: 22 trades, win rate 9%, -0.57R avg, -86.15 USD. All short trades: 55 trades, win rate 49%, +0.29R avg, +77.78 USD. All crypto trades: 26 trades, win rate 42%, -0.07R avg, -13.82 USD. All forex trades: 32 trades, win rate 47%, +0.34R avg, +55.69 USD. All commodity trades: 19 trades, win rate 16%, -0.30R avg, -50.24 USD. 'stopped out, then price recovered' trades lose: 4 trades, win rate 0%, -1.02R each, -29.78 USD total. 'entered late / overextended' trades lose: 7 trades, win rate 29%, -0.42R each, -15.71 USD total.

## 2026-12-17 00:53 UTC - daily learning (strategy v7, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train -5.14% (max DD 11.9%, 203 trades, win 33%) | unseen +13.80% (max DD 10.8%, 97 trades)
- By side and market over all 90 days: long 98 trades -105.87 USD; short 202 trades +193.76 USD; crypto 90 trades -29.84 USD; forex 126 trades +151.24 USD; commodity 84 trades -33.51 USD
- No change: min_er 0.0->0.1 looked better in training (-3.80%) but not on unseen data (+10.18%, 78 trades); stop_atr 2.5->2.0 looked better in training (-3.40%) but not on unseen data (+11.05%, 96 trades); trail_atr 2.5->3.0 looked better in training (-4.53%) but not on unseen data (+9.24%, 93 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher share of its asset class trending the same way (split at 1) did better: +0.22R vs -0.26R per trade. Trades with higher trend slope (split at 0.004) did better: +0.29R vs -0.15R per trade. All long trades: 22 trades, win rate 9%, -0.57R avg, -86.15 USD. All short trades: 59 trades, win rate 49%, +0.31R avg, +93.75 USD. All crypto trades: 26 trades, win rate 42%, -0.07R avg, -13.82 USD. All forex trades: 34 trades, win rate 50%, +0.41R avg, +77.25 USD. All commodity trades: 21 trades, win rate 14%, -0.31R avg, -55.82 USD. 'stopped out, then price recovered' trades lose: 4 trades, win rate 0%, -1.02R each, -29.78 USD total. 'entered late / overextended' trades lose: 7 trades, win rate 29%, -0.42R each, -15.71 USD total.

## 2026-12-18 05:09 UTC - daily learning (strategy v7, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train -0.54% (max DD 10.4%, 204 trades, win 34%) | unseen +12.45% (max DD 10.5%, 93 trades)
- By side and market over all 90 days: long 92 trades -90.30 USD; short 205 trades +203.15 USD; crypto 90 trades -33.96 USD; forex 124 trades +160.99 USD; commodity 83 trades -14.19 USD
- No change: ema_trend 150->100 looked better in training (+1.57%) but not on unseen data (+10.79%, 100 trades); trail_atr 2.5->3.0 looked better in training (+1.27%) but not on unseen data (+7.85%, 89 trades); min_er 0.0->0.1 looked better in training (+0.07%) but not on unseen data (+9.13%, 75 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher share of its asset class trending the same way (split at 1) did better: +0.22R vs -0.26R per trade. Trades with higher trend slope (split at 0.004) did better: +0.29R vs -0.15R per trade. All long trades: 22 trades, win rate 9%, -0.57R avg, -86.15 USD. All short trades: 59 trades, win rate 49%, +0.31R avg, +93.75 USD. All crypto trades: 26 trades, win rate 42%, -0.07R avg, -13.82 USD. All forex trades: 34 trades, win rate 50%, +0.41R avg, +77.25 USD. All commodity trades: 21 trades, win rate 14%, -0.31R avg, -55.82 USD. 'stopped out, then price recovered' trades lose: 4 trades, win rate 0%, -1.02R each, -29.78 USD total. 'entered late / overextended' trades lose: 7 trades, win rate 29%, -0.42R each, -15.71 USD total.

## 2026-12-19 07:48 UTC - daily learning (strategy v7, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train -1.52% (max DD 10.7%, 204 trades, win 34%) | unseen +13.81% (max DD 10.8%, 90 trades)
- By side and market over all 90 days: long 92 trades -69.45 USD; short 202 trades +181.81 USD; crypto 87 trades -14.61 USD; forex 124 trades +152.02 USD; commodity 83 trades -25.05 USD
- No change: ema_trend 150->100 looked better in training (+1.94%) but not on unseen data (+10.42%, 97 trades); min_er 0.0->0.1 looked better in training (-1.05%) but not on unseen data (+10.36%, 71 trades); trail_atr 2.5->3.0 looked better in training (-0.78%) but not on unseen data (+9.55%, 86 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher share of its asset class trending the same way (split at 1) did better: +0.24R vs -0.26R per trade. Trades with higher trend slope (split at 0.004) did better: +0.29R vs -0.12R per trade. All long trades: 23 trades, win rate 13%, -0.48R avg, -74.68 USD. All short trades: 59 trades, win rate 49%, +0.31R avg, +93.75 USD. All crypto trades: 27 trades, win rate 44%, -0.02R avg, -2.36 USD. All forex trades: 34 trades, win rate 50%, +0.41R avg, +77.25 USD. All commodity trades: 21 trades, win rate 14%, -0.31R avg, -55.82 USD. 'stopped out, then price recovered' trades lose: 4 trades, win rate 0%, -1.02R each, -29.78 USD total. 'entered late / overextended' trades lose: 7 trades, win rate 29%, -0.42R each, -15.71 USD total.

## 2026-12-20 13:13 UTC - daily learning (strategy v7, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +2.12% (max DD 10.0%, 202 trades, win 35%) | unseen +9.68% (max DD 10.5%, 88 trades)
- By side and market over all 90 days: long 91 trades -62.90 USD; short 199 trades +160.87 USD; crypto 84 trades -26.63 USD; forex 125 trades +160.92 USD; commodity 81 trades -36.31 USD
- No change: ema_trend 150->100 looked better in training (+5.74%) but not on unseen data (+6.42%, 95 trades); trail_atr 2.5->3.0 looked better in training (+2.97%) but not on unseen data (+5.48%, 84 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher share of its asset class trending the same way (split at 1) did better: +0.24R vs -0.26R per trade. Trades with higher trend slope (split at 0.003) did better: +0.24R vs -0.07R per trade. All long trades: 24 trades, win rate 17%, -0.45R avg, -71.88 USD. All short trades: 59 trades, win rate 49%, +0.31R avg, +93.75 USD. All crypto trades: 28 trades, win rate 46%, -0.00R avg, +0.45 USD. All forex trades: 34 trades, win rate 50%, +0.41R avg, +77.25 USD. All commodity trades: 21 trades, win rate 14%, -0.31R avg, -55.82 USD. 'stopped out, then price recovered' trades lose: 4 trades, win rate 0%, -1.02R each, -29.78 USD total. 'entered late / overextended' trades lose: 7 trades, win rate 29%, -0.42R each, -15.71 USD total.

## 2026-12-21 18:52 UTC - daily learning (strategy v7, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +4.52% (max DD 10.2%, 201 trades, win 36%) | unseen +7.92% (max DD 10.5%, 92 trades)
- By side and market over all 90 days: long 87 trades -78.90 USD; short 206 trades +194.97 USD; crypto 85 trades -22.87 USD; forex 124 trades +159.78 USD; commodity 84 trades -20.85 USD
- No change: cross_lookback 3->5 looked better in training (+8.08%) but not on unseen data (+3.55%, 104 trades); ema_trend 150->100 looked better in training (+6.49%) but not on unseen data (+3.36%, 100 trades); trail_atr 2.5->3.0 looked better in training (+5.90%) but not on unseen data (+3.83%, 88 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher share of its asset class trending the same way (split at 1) did better: +0.20R vs -0.28R per trade. Trades with higher trend slope (split at 0.004) did better: +0.23R vs -0.12R per trade. All long trades: 26 trades, win rate 15%, -0.47R avg, -83.18 USD. All short trades: 61 trades, win rate 48%, +0.28R avg, +86.34 USD. All crypto trades: 29 trades, win rate 45%, -0.02R avg, -3.70 USD. All forex trades: 36 trades, win rate 47%, +0.36R avg, +69.83 USD. All commodity trades: 22 trades, win rate 14%, -0.34R avg, -62.97 USD. 'stopped out, then price recovered' trades lose: 4 trades, win rate 0%, -1.02R each, -29.78 USD total. 'entered late / overextended' trades lose: 8 trades, win rate 25%, -0.38R each, -16.61 USD total.

## 2026-12-22 21:54 UTC - daily learning (strategy v7, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +5.12% (max DD 9.4%, 195 trades, win 37%) | unseen +6.17% (max DD 10.5%, 96 trades)
- By side and market over all 90 days: long 86 trades -74.04 USD; short 205 trades +187.00 USD; crypto 82 trades -2.19 USD; forex 125 trades +140.38 USD; commodity 84 trades -25.23 USD
- No change: cross_lookback 3->5 looked better in training (+9.08%) but not on unseen data (+2.76%, 109 trades); ema_trend 150->100 looked better in training (+7.66%) but not on unseen data (+0.44%, 106 trades); trail_atr 2.5->3.0 looked better in training (+6.66%) but not on unseen data (+2.01%, 91 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher share of its asset class trending the same way (split at 1) did better: +0.18R vs -0.29R per trade. Trades with higher trend slope (split at 0.004) did better: +0.20R vs -0.13R per trade. All long trades: 26 trades, win rate 15%, -0.47R avg, -83.18 USD. All short trades: 65 trades, win rate 46%, +0.24R avg, +77.33 USD. All crypto trades: 30 trades, win rate 47%, -0.01R avg, -2.09 USD. All forex trades: 38 trades, win rate 45%, +0.32R avg, +63.44 USD. All commodity trades: 23 trades, win rate 13%, -0.35R avg, -67.20 USD. 'stopped out, then price recovered' trades lose: 4 trades, win rate 0%, -1.02R each, -29.78 USD total. 'entered late / overextended' trades lose: 8 trades, win rate 25%, -0.38R each, -16.61 USD total.

## 2026-12-23 22:50 UTC - daily learning (strategy v7, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +5.84% (max DD 9.4%, 189 trades, win 38%) | unseen +6.17% (max DD 10.5%, 97 trades)
- By side and market over all 90 days: long 80 trades -69.20 USD; short 206 trades +181.90 USD; crypto 77 trades +24.17 USD; forex 125 trades +138.15 USD; commodity 84 trades -49.62 USD
- No change: cross_lookback 3->5 looked better in training (+10.35%) but not on unseen data (+0.80%, 112 trades); ema_trend 150->100 looked better in training (+7.70%) but not on unseen data (-0.97%, 109 trades); min_er 0.0->0.1 looked better in training (+6.62%) but not on unseen data (+3.67%, 77 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher share of its asset class trending the same way (split at 1) did better: +0.18R vs -0.32R per trade. All long trades: 27 trades, win rate 15%, -0.48R avg, -90.17 USD. All short trades: 65 trades, win rate 46%, +0.24R avg, +77.33 USD. All crypto trades: 30 trades, win rate 47%, -0.01R avg, -2.09 USD. All forex trades: 38 trades, win rate 45%, +0.32R avg, +63.44 USD. All commodity trades: 24 trades, win rate 12%, -0.37R avg, -74.19 USD. 'stopped out, then price recovered' trades lose: 4 trades, win rate 0%, -1.02R each, -29.78 USD total. 'entered late / overextended' trades lose: 8 trades, win rate 25%, -0.38R each, -16.61 USD total.

## 2026-12-24 23:26 UTC - daily learning (strategy v7, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +4.69% (max DD 9.4%, 188 trades, win 37%) | unseen +5.99% (max DD 10.8%, 102 trades)
- By side and market over all 90 days: long 81 trades -56.93 USD; short 209 trades +163.79 USD; crypto 76 trades +23.88 USD; forex 130 trades +143.75 USD; commodity 84 trades -60.76 USD
- No change: cross_lookback 3->5 looked better in training (+9.04%) but not on unseen data (+1.97%, 117 trades); ema_trend 150->100 looked better in training (+6.51%) but not on unseen data (+0.51%, 113 trades); min_er 0.0->0.1 looked better in training (+5.48%) but not on unseen data (+4.06%, 80 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher share of its asset class trending the same way (split at 1) did better: +0.16R vs -0.19R per trade. All long trades: 29 trades, win rate 21%, -0.35R avg, -67.52 USD. All short trades: 68 trades, win rate 44%, +0.22R avg, +71.09 USD. All crypto trades: 30 trades, win rate 47%, -0.01R avg, -2.09 USD. All forex trades: 43 trades, win rate 44%, +0.33R avg, +79.85 USD. All commodity trades: 24 trades, win rate 12%, -0.37R avg, -74.19 USD. 'stopped out, then price recovered' trades lose: 4 trades, win rate 0%, -1.02R each, -29.78 USD total. 'entered late / overextended' trades lose: 8 trades, win rate 25%, -0.38R each, -16.61 USD total.

## 2026-12-25 23:54 UTC - daily learning (strategy v7, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +6.27% (max DD 9.4%, 187 trades, win 37%) | unseen +6.36% (max DD 10.5%, 99 trades)
- By side and market over all 90 days: long 80 trades -52.33 USD; short 206 trades +180.67 USD; crypto 74 trades +35.18 USD; forex 128 trades +142.09 USD; commodity 84 trades -48.93 USD
- No change: cross_lookback 3->5 looked better in training (+10.13%) but not on unseen data (+3.41%, 113 trades); stop_atr 2.5->2.0 looked better in training (+7.98%) but not on unseen data (+5.52%, 98 trades); ema_trend 150->100 looked better in training (+8.14%) but not on unseen data (+0.85%, 110 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher share of its asset class trending the same way (split at 1) did better: +0.16R vs -0.19R per trade. All long trades: 29 trades, win rate 21%, -0.35R avg, -67.52 USD. All short trades: 68 trades, win rate 44%, +0.22R avg, +71.09 USD. All crypto trades: 30 trades, win rate 47%, -0.01R avg, -2.09 USD. All forex trades: 43 trades, win rate 44%, +0.33R avg, +79.85 USD. All commodity trades: 24 trades, win rate 12%, -0.37R avg, -74.19 USD. 'stopped out, then price recovered' trades lose: 4 trades, win rate 0%, -1.02R each, -29.78 USD total. 'entered late / overextended' trades lose: 8 trades, win rate 25%, -0.38R each, -16.61 USD total.

## 2026-12-27 01:26 UTC - daily learning (strategy v7, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +8.83% (max DD 9.4%, 187 trades, win 37%) | unseen +3.59% (max DD 10.5%, 96 trades)
- By side and market over all 90 days: long 79 trades -58.33 USD; short 204 trades +174.65 USD; crypto 71 trades +21.79 USD; forex 128 trades +142.15 USD; commodity 84 trades -47.62 USD
- No change: cross_lookback 3->5 looked better in training (+13.01%) but not on unseen data (-1.07%, 110 trades); stop_atr 2.5->2.0 looked better in training (+10.58%) but not on unseen data (+2.73%, 95 trades); ema_trend 150->100 looked better in training (+10.66%) but not on unseen data (-2.29%, 108 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher share of its asset class trending the same way (split at 1) did better: +0.15R vs -0.19R per trade. All long trades: 30 trades, win rate 20%, -0.35R avg, -70.98 USD. All short trades: 68 trades, win rate 44%, +0.22R avg, +71.09 USD. All crypto trades: 31 trades, win rate 45%, -0.03R avg, -5.55 USD. All forex trades: 43 trades, win rate 44%, +0.33R avg, +79.85 USD. All commodity trades: 24 trades, win rate 12%, -0.37R avg, -74.19 USD. 'stopped out, then price recovered' trades lose: 4 trades, win rate 0%, -1.02R each, -29.78 USD total. 'entered late / overextended' trades lose: 8 trades, win rate 25%, -0.38R each, -16.61 USD total.

## 2026-12-28 07:59 UTC - daily learning (strategy v7, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +9.17% (max DD 9.4%, 186 trades, win 38%) | unseen -0.21% (max DD 10.8%, 95 trades)
- By side and market over all 90 days: long 80 trades -56.38 USD; short 201 trades +144.06 USD; crypto 73 trades -19.17 USD; forex 127 trades +152.83 USD; commodity 81 trades -45.97 USD
- No change: cross_lookback 3->5 looked better in training (+14.11%) but not on unseen data (-3.68%, 111 trades); stop_atr 2.5->2.0 looked better in training (+11.94%) but not on unseen data (-0.99%, 96 trades); ema_trend 150->100 looked better in training (+11.70%) but not on unseen data (-5.32%, 107 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher share of its asset class trending the same way (split at 1) did better: +0.12R vs -0.19R per trade. All long trades: 33 trades, win rate 18%, -0.37R avg, -80.67 USD. All short trades: 68 trades, win rate 44%, +0.22R avg, +71.09 USD. All crypto trades: 34 trades, win rate 41%, -0.08R avg, -15.24 USD. All forex trades: 43 trades, win rate 44%, +0.33R avg, +79.85 USD. All commodity trades: 24 trades, win rate 12%, -0.37R avg, -74.19 USD. 'stopped out, then price recovered' trades lose: 4 trades, win rate 0%, -1.02R each, -29.78 USD total. 'entered late / overextended' trades lose: 8 trades, win rate 25%, -0.38R each, -16.61 USD total.

## 2026-12-29 10:48 UTC - daily learning (strategy v7, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +10.98% (max DD 9.4%, 186 trades, win 39%) | unseen -1.98% (max DD 10.8%, 97 trades)
- By side and market over all 90 days: long 78 trades -67.90 USD; short 205 trades +149.20 USD; crypto 74 trades +15.89 USD; forex 127 trades +112.22 USD; commodity 82 trades -46.81 USD
- No change: cross_lookback 3->5 looked better in training (+16.49%) but not on unseen data (-4.50%, 112 trades); stop_atr 2.5->2.0 looked better in training (+13.86%) but not on unseen data (-4.35%, 99 trades); trail_atr 2.5->3.0 looked better in training (+12.45%) but not on unseen data (-5.08%, 92 trades). Rejected as likely overfitting.
- Lessons from live trades so far: All long trades: 33 trades, win rate 18%, -0.37R avg, -80.67 USD. All short trades: 72 trades, win rate 42%, +0.17R avg, +56.01 USD. All crypto trades: 35 trades, win rate 40%, -0.08R avg, -16.39 USD. All forex trades: 44 trades, win rate 43%, +0.30R avg, +72.66 USD. All commodity trades: 26 trades, win rate 12%, -0.40R avg, -80.94 USD. 'stopped out, then price recovered' trades lose: 4 trades, win rate 0%, -1.02R each, -29.78 USD total. 'entered late / overextended' trades lose: 8 trades, win rate 25%, -0.38R each, -16.61 USD total.

## 2026-12-30 15:59 UTC - daily learning (strategy v7, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +9.09% (max DD 9.4%, 184 trades, win 38%) | unseen -0.38% (max DD 10.5%, 105 trades)
- By side and market over all 90 days: long 81 trades -89.13 USD; short 208 trades +165.78 USD; crypto 75 trades +10.07 USD; forex 130 trades +115.00 USD; commodity 84 trades -48.42 USD
- No change: cross_lookback 3->5 looked better in training (+14.07%) but not on unseen data (-2.73%, 120 trades); stop_atr 2.5->2.0 looked better in training (+11.53%) but not on unseen data (-2.93%, 108 trades); ema_trend 150->100 looked better in training (+10.71%) but not on unseen data (-4.97%, 117 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher share of its asset class trending the same way (split at 1) did better: +0.08R vs -0.25R per trade. Trades with higher trend slope (split at 0.015) did better: +0.14R vs -0.18R per trade. All long trades: 37 trades, win rate 16%, -0.41R avg, -96.64 USD. All short trades: 78 trades, win rate 41%, +0.17R avg, +63.68 USD. All crypto trades: 37 trades, win rate 38%, -0.12R avg, -28.63 USD. All forex trades: 48 trades, win rate 40%, +0.23R avg, +59.19 USD. All commodity trades: 30 trades, win rate 17%, -0.28R avg, -63.52 USD. 'stopped out, then price recovered' trades lose: 4 trades, win rate 0%, -1.02R each, -29.78 USD total. 'entered late / overextended' trades lose: 8 trades, win rate 25%, -0.38R each, -16.61 USD total.

## 2026-12-31 16:07 UTC - daily learning (strategy v7, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +9.13% (max DD 9.4%, 181 trades, win 39%) | unseen -2.46% (max DD 10.8%, 110 trades)
- By side and market over all 90 days: long 82 trades -90.37 USD; short 209 trades +150.82 USD; crypto 79 trades -8.60 USD; forex 128 trades +122.60 USD; commodity 84 trades -53.55 USD
- No change: cross_lookback 3->5 looked better in training (+14.60%) but not on unseen data (-4.77%, 125 trades); stop_atr 2.5->2.0 looked better in training (+11.41%) but not on unseen data (-4.50%, 113 trades); trail_atr 2.5->3.0 looked better in training (+10.93%) but not on unseen data (-4.95%, 107 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher share of its asset class trending the same way (split at 1) did better: +0.07R vs -0.28R per trade. Trades with higher trend slope (split at 0.011) did better: +0.13R vs -0.20R per trade. All long trades: 40 trades, win rate 15%, -0.41R avg, -105.34 USD. All short trades: 80 trades, win rate 40%, +0.15R avg, +52.30 USD. All crypto trades: 40 trades, win rate 35%, -0.15R avg, -41.66 USD. All forex trades: 49 trades, win rate 39%, +0.22R avg, +55.80 USD. All commodity trades: 31 trades, win rate 16%, -0.29R avg, -67.18 USD. 'stopped out, then price recovered' trades lose: 4 trades, win rate 0%, -1.02R each, -29.78 USD total. 'entered late / overextended' trades lose: 8 trades, win rate 25%, -0.38R each, -16.61 USD total.

## 2027-01-01 16:19 UTC - daily learning (strategy v7, agent 2.2)
Data: last 90 days, 11 markets; tuned on the first 2/3, checked on the last 1/3 (unseen).
- Current: train +12.92% (max DD 9.4%, 182 trades, win 41%) | unseen -6.71% (max DD 10.4%, 105 trades)
- By side and market over all 90 days: long 80 trades -79.12 USD; short 207 trades +145.84 USD; crypto 78 trades -16.05 USD; forex 126 trades +147.47 USD; commodity 83 trades -64.70 USD
- No change: cross_lookback 3->5 looked better in training (+18.36%) but not on unseen data (-9.03%, 120 trades); stop_atr 2.5->2.0 looked better in training (+15.10%) but not on unseen data (-9.57%, 108 trades); trail_atr 2.5->3.0 looked better in training (+14.82%) but not on unseen data (-8.87%, 102 trades). Rejected as likely overfitting.
- Lessons from live trades so far: Trades with higher share of its asset class trending the same way (split at 1) did better: +0.07R vs -0.29R per trade. Trades with higher trend slope (split at 0.01) did better: +0.11R vs -0.20R per trade. All long trades: 40 trades, win rate 15%, -0.41R avg, -105.34 USD. All short trades: 81 trades, win rate 40%, +0.13R avg, +45.82 USD. All crypto trades: 41 trades, win rate 34%, -0.17R avg, -48.14 USD. All forex trades: 49 trades, win rate 39%, +0.22R avg, +55.80 USD. All commodity trades: 31 trades, win rate 16%, -0.29R avg, -67.18 USD. 'stopped out, then price recovered' trades lose: 4 trades, win rate 0%, -1.02R each, -29.78 USD total. 'entered late / overextended' trades lose: 8 trades, win rate 25%, -0.38R each, -16.61 USD total.
