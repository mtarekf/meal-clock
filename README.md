# Meal Clock

**Earn what you eat!**

A single-page calorie tracker that tells you when to eat next.

Live: https://mtarekf.github.io/meal-clock/

- Profile and goal give a resting metabolic rate (Mifflin–St Jeor) and a daily calorie target.
- The target is spent evenly over 24 hours: meals push the next meal time later, exercise pulls it earlier. Unspent calories carry over until you restart the clock.

### When to restart the clock

**Restart clock** makes your next meal due now and clears calories owed or banked from before; your log is kept. Do it in the morning, before your first meal:

- **Last night is settled.** Overnight hours pay off dinner first, so by morning the clock holds only what you really owe or have banked. A restart clears exactly that.
- **Nothing from today is lost.** Meals and exercise logged before a restart no longer count. Restart after breakfast and that breakfast becomes free calories.
- **Days stay comparable.** Only the hours after a restart count, so a morning restart leaves that day nearly whole in the daily summary.

Restarting at midnight instead would forgive whatever part of dinner hadn't been paid off yet.

- Changing the profile applies the new target from the moment you save it; earlier hours keep the old one.
- Built-in food list and exercise MET table, plus your own foods and activities.
- Data stays in your browser. Optional sync between devices through a private GitHub Gist.

> Meal Clock gives estimates, not medical advice. Calorie needs vary from person to person, and food and exercise values are typical figures. Talk to a doctor before a large or fast weight-loss plan, and if you are pregnant, under 18, or have a medical condition or a history of eating disorders.

## Use it yourself

Anyone can use it: open https://mtarekf.github.io/meal-clock/ and fill in your profile and goal.

- **Your data is yours.** It is saved only in your browser. Nobody else, including the author, can see it.
- **One device:** nothing else to set up. On a phone, add it to your Home Screen (Safari: Share → Add to Home Screen; Chrome: ⋮ → Add to Home screen) and open it from there. Save a backup now and then; clearing browser data deletes your log.
- **Several devices:** you need your own GitHub account. Follow the setup below with your own token; it creates a secret gist in your account.
- **Your own copy:** the code is MIT licensed (see LICENSE). Fork the repository and turn on GitHub Pages to run your own copy.

## Setup (sync between devices)

### 1. Create a GitHub token for sync

1. Open https://github.com/settings/tokens/new?scopes=gist&description=Meal%20clock (a classic token, with only the **gist** permission ticked).
2. Pick an expiry and click **Generate token**.
3. Copy the token. GitHub shows it only once, so keep it somewhere safe, such as a password manager.

### 2. First device (the one that has your data)

1. Open https://mtarekf.github.io/meal-clock/
2. From the menu (☰, or the sidebar on a wide screen), open **Profile and goal**, fill it in and click **Save profile**, if you haven't already.
3. From the menu, open **Sync and backups**, paste the token and click **Connect**.
   This creates a private gist called "Meal clock sync" in your GitHub account and uploads your data.

### 3. iPhone

1. Open https://mtarekf.github.io/meal-clock/ in **Safari**.
2. Tap **Share → Add to Home Screen**, then always open Meal Clock from that icon.
   The Home Screen app keeps its own data, separate from Safari tabs, and iOS doesn't clear it after 7 days the way it can for websites.
3. From the menu (☰), open **Sync and backups**, paste a token and click **Connect**, **before** entering anything.
   Your profile and log download from the gist. (Saving a profile on the new device first would make it the newer one and replace the other device's.)

Android: open the link in Chrome, then ⋮ → **Add to Home screen**, and connect the same way.

### After setup

- Sync runs when you open the page, a few seconds after each change, and every 5 minutes. **Sync now** forces it.
- Use the same or different tokens across devices, from the same GitHub account.
- The token is stored only in each device's browser. **Disconnect** removes it from that device; the data stays on the device and in the gist.
- When the token expires, sync shows an error: create a new token (step 1) and connect again on each device.
- **Save backup** (on **Sync and backups**) now and then. Sync isn't a backup: a mistaken delete reaches every device. **Load backup** merges a file back in without doubling entries.

## How it works

| Item | Rule |
|---|---|
| Resting rate | Mifflin–St Jeor: 10 × kg + 6.25 × cm − 5 × age, +5 (male) or −161 (female) |
| Daily target | resting rate × activity factor − (kg to lose × 7,700 ÷ days) |
| Burn rate | daily target ÷ 24, per hour, day and night |
| Balance (internal) | burn rate × hours since start (or last restart) − meals + exercise |
| Next meal | when the balance climbs back to zero; "Now" if it is already above zero |
| Exercise | (MET − 1) × kg × hours: calories above resting only |

Changes are made in `index.html`; pushing to `main` redeploys the site.
