![Preview](assets/preview.png)

![Banner](assets/banner.jpg)

# The Rent-to-Own Verdict

**Live:** https://thebullbrew.github.io/rent-to-own-verdict/
**Repo:** https://github.com/thebullbrew/rent-to-own-verdict

## What it does
Prices a rent-to-own / lease-option deal for homebuyers against the honest alternative: rent a comparable place cheaper and invest the difference. It banks your monthly rent credits, solves your effective purchase price, projects the home's value at exercise, prices the option premium over market rent, builds the rent-and-save down-payment fund you'd hold instead, risk-adjusts the result by your chance of actually qualifying, and solves the break-even appreciation the house must deliver. Verdict seals: EXERCISE PATH PAYS / RENT & SAVE WINS / CLOSE CALL / OPTION TRAP — the trap fires when the locked price sits more than 10% above projected value. Includes an appreciation sensitivity table (−1% to +6%/yr), 4 presets, saveable cases (localStorage), and a copy summary.

## The method
Credits only count if you exercise, so they reduce the locked price rather than counting as savings. The alternative fund compounds the option fee from day one plus the monthly rent gap (option rent − market rent) at your investment return. Net advantage = equity at exercise − closing costs − that alternative fund. Risk-adjusted advantage weights the gain by your qualify probability and charges the lost premium against the failure chance. Break-even appreciation is solved directly from the projected value that makes the net advantage zero.

## How to run
Open `docs/index.html` in any browser, or visit the live link. No backend, no build step. Works offline as a PWA after first load.

Dark aesthetic variation 9 (Smoked Oak).
