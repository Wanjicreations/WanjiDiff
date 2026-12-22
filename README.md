<p align="center">
  <img src="assets/banner.png" alt="WanjiDiff: Diff your opponent. Every. Single. Time." width="100%">
</p>

You know the moment. It's 15 minutes in, you're two levels and a couple thousand gold up on your laner, and someone types "adc diff" in chat. That's what this app is for.

I made WanjiDiff during my own rank grind. I got tired of having a bunch of different apps and websites open just to figure out my build, my runes and my matchup every game, so eventually I got fed up and built one app that does all of it.

WanjiDiff tells you what to pick, which runes to take, how to level your skills and what to build, based on what actually wins games instead of what everyone else happens to be doing. Get those small things right before you even load in, and the gap starts building itself.

<img src="assets/section-edge.png" alt="The edge" width="100%">

Pick a champion and a role and you get the whole plan on one page. Your skill order for all 18 levels, your runes, your starting items, your core build, your boots and what to buy after that. There's a counters tab that shows who you beat and who you'd rather dodge, and duo stats if you play bot lane. The Champions page shows who's actually strong this patch in Emerald and above. If a champion has more than one good way to build it, build path cards at the top let you switch between them, like Fleet Footwork into Stormrazor, Hubris or Youmuu's on Jhin, and the whole page follows the path you pick.

Live Draft is probably the best part. Keep the app open during champ select and it reads your client and suggests picks and bans for your team as the draft plays out. Picks are for your lane, only champions you own, ranked by how much they should raise your team's chance to win: how they do against what the enemy has locked in, how they fit with your team, and how strong they are in that lane on their own. You can narrow it to your own champion pool or let it show off-role stuff like bot lane mages. When you lock in, it can drop the recommended runes, item set and summoner spells straight into your client so you don't have to set anything up (you can turn that off). It never picks or bans for you.

The build also changes with the game. Once all five enemies are picked and they're mostly magic damage, your 3rd item becomes a magic resist one, as long as you're jungle, mid or bot and your champion is one that actually builds them. Under the build there's a short list called "If the game goes like this", for things like an AD enemy getting fed. I tested a lot of the usual advice on games the app hadn't seen, and only what clearly won more made the list. Anti-heal did worse than just buying your usual item, so the app doesn't suggest it.

You can have that list follow your game live too. Turn on **Item advice during games** under **Menu → Draft** and it reads your scoreboard and tells you when one of those rules kicks in. It's off by default, and it draws nothing over your game, so keep WanjiDiff on a second screen or alt-tab to it.

<p align="center">
  <img src="assets/screenshot.png" alt="The Builds page for Ahri mid, showing build paths, skill order, runes and items with their win impact" width="100%">
</p>

<img src="assets/section-gap.png" alt="How the gap is made" width="100%">

Most build sites sort everything by win rate, and win rate on its own is kind of misleading. When you're already ahead you buy more items and take more objectives, so a lot of things end up with great win rates just because winning players buy them.

WanjiDiff uses win probability added (WPA) instead. If you've used Coachless, it's the same idea. A model went through nearly 280,000 Emerald+ ranked games minute by minute and learned how gold, levels, kills, towers and dragons turn into a team's chance of winning. Then every item, rune and skill order gets scored on how much it actually moved that chance. So an item gets credit for what it did, not for who bought it.

Everything runs on your own PC. The match data comes with the download, so there's no account, no sign-in and no API key. When a new patch drops and there's fresh data, the app lets you know.

<img src="assets/section-get.png" alt="Get WanjiDiff" width="100%">

1. Grab **WanjiDiff.zip** from **[Releases](../../releases/latest)**. It's 614 MB because all the match data is in there.
2. Unzip it wherever you like. Just keep the `data` folder next to the app.
3. Run **WanjiDiff.exe**. Windows will probably warn you because the app isn't signed. Click **More info**, then **Run anyway**.

When there's an update, a banner shows up in the app. Click **Update now** and it downloads just what changed, restarts and keeps your settings. If you're on 1.0 or 1.1, grab the latest zip from Releases once; from then on updates install themselves.

---

<sub>WanjiDiff isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games and League of Legends are trademarks or registered trademarks of Riot Games, Inc.</sub>
