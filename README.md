# SidelineReel – Roster Tagging Confidence Check

A clickable prototype built for the **Product Manager assessment at [Ajaia](https://ajaia.ai)**.

**▶ Live demo:** https://sidelinereel-prototype-chi.vercel.app

**📄 Full write-up:** [SidelineReel_PM_Assessment.md](./SidelineReel_PM_Assessment.md) (roadmap call, spec, AI workflow note)

**🎥 Video walkthrough:** https://www.loom.com/share/71768aa8443a4cc1bdd0b97989c5d267

---

## The problem
SidelineReel automatically cuts youth sports footage into a personal highlight reel for each kid. Roster tagging matches jersey numbers to names, and it breaks when numbers on the same roster look alike (**4 / 14, 1 / 11, 23 / 32**). The wrong kid's clip ends up in another family's reel, sometimes as the thumbnail. That hurts trust, raises a privacy issue, and is one reason ~30% of reels are never opened.

## The solution: hold, don't guess
- **Look-alike detection:** flags similar jersey numbers on each roster.
- **Confidence gate:** auto-confirms at ≥90%, or ≥97% when the number has a look-alike. Everything else is held.
- **Coach review:** a one-tap confirm for the few held clips. Unreviewed clips are left out after 24h and never guessed.
- **Parent "Not my kid?":** removes a clip instantly and sends it back to the coach for re-tagging.
- **Honest metrics:** share rate measured across *all* generated reels (~64%), not just opened ones (92%).

## Try the flow (2 minutes)
1. **Coach review:** resolve the 3 held clips (pick a player or remove the clip), then send reels.
2. **Parent reel:** as Sofia (#14), tap **"Not my kid?"** on the #4 clip and pick a reason.
3. **Coach review:** the flagged clip is back, marked "Flagged by a parent". Re-tag it to Maya (#4).
4. **Product health:** see the counters and event log update live.

Click **↺ Reset demo** to start again.

## Tech
A single self-contained `index.html` (HTML, CSS, vanilla JavaScript) with no dependencies and no backend, deployed on Vercel. All data is mock.

## Author
**Sri Pardhiv Uppalury** 

· Product Manager [LinkedIn](https://www.linkedin.com/in/u-sri-pardhiv) 

· [GitHub](https://github.com/0xsri) 

· sripardhiv.work@gmail.com
