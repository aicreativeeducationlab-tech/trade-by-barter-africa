# Trade by Barter

**Your surplus is someone's supper.**

A community barter board for Africa. We have the land, the space and the
resources to grow our own food. You have a plate of good food, I have fresh
fruit bowls you will like. Let's trade. No money, just neighbors feeding
neighbors.

- Growers post harvest surplus and seedlings.
- Cooks swap an extra plate for fresh ingredients.
- Traders and helpers offer homemade goods, skills and a helping hand.
- Search and filter by location, category and keyword.

## What can be bartered

Not only food. If you have something useful, or a skill to offer, you can
trade it.

- **Food and farm:** cooked food, fruit and vegetables, grains and staples,
  seeds and seedlings, eggs, livestock and poultry, fish.
- **Goods for home and family:** clothes and shoes, household goods,
  furniture, tools and farm tools, books and school things, electronics,
  crafts, homemade soap, firewood and charcoal.
- **Skills and help:** hair and beauty, tailoring, repairs, transport,
  tutoring, farming, cleaning and building help.

**Not allowed:** illegal items, stolen goods, weapons, drugs, expired
food, or prescription medicine. If it is not safe or not legal, do not
post it.

## No database, no server, no cost

- **GitHub Pages** hosts this page for free.
- A **Google Form** is how people post what they have and what they want.
- The form answers land in a **Google Sheet**, published to the web as CSV.
  This page reads that CSV and shows every post on the board.
- A **Google Doc** can hold the community rules and guide.

## Publish it (about 5 minutes)

1. On [github.com](https://github.com), create a new **public** repository,
   for example `trade-by-barter`.
2. Upload `index.html` and this `README.md` to the repository
   (Add file, then Upload files).
3. In the repository go to **Settings, then Pages**, choose the `main`
   branch, and save. GitHub gives you a public link like
   `https://your-name.github.io/trade-by-barter/`.
4. Share that link with your community.

## Connect Google Forms and Sheets

1. Create a Google Form with these questions:
   - Your name
   - Area / town
   - Country
   - What do you have to trade?
   - Category (Cooked food, Fruit & vegetables, Grains & staples, Seeds & seedlings, Eggs, Livestock & poultry, Fish, Clothes & shoes, Household goods, Furniture, Tools & farm tools, Books & school, Electronics, Hair & beauty, Tailoring, Repairs, Transport, Tutoring, Farming, cleaning & building help, Crafts & homemade soap, Firewood & charcoal, Other)
   - Quantity
   - What do you want in return?
   - Contact method
   - Photo link (optional)
Live Form: https://docs.google.com/forms/d/e/1FAIpQLSezDZfe8QLw_sAjeT4GQPWLIcYdKS6X8fivmqK75imT68wRGQ/viewform
Listings Sheet (private, includes Contact): [private listings sheet, link kept with organizer]
Tabs: `Listings` (private) and `Public` (Contact removed by formula).
2. In the form's Responses tab, link it to the existing Sheet above.
   Google may create a new "Form Responses" tab; if so, the Public formula must be pointed at it.
3. In the Sheet: **File, then Share, then Publish to web**, choose ONLY the
   `Public` sheet, choose **CSV**, and copy the link.
   WARNING: never publish/share the whole spreadsheet or `Listings` tab, that exposes Contact.
4. Open your published page, scroll to **Organizer setup**, paste the Form
   link and the published Sheet CSV link, and save. To make the links
   permanent for every visitor, paste them into the `CONFIG` lines at the
   top of the script in `index.html` and upload the file again.

From then on: anyone taps **Post what you have**, fills the form, and their
trade appears on the board for everyone, searchable by location.

> Note: contact details from the form are never shown on the public board.
> They stay in your Sheet, so you as organizer connect the two traders.
> Remind your community to meet in public places and check food together
> before swapping.

## Barter Safely

Please read this before you meet anyone.

- Barter in the daytime only. Never barter late at night or before sunrise.
- Meet in a busy public place where people can see you, near a market, a police post, a school gate, a place of worship, or a known community spot.
- Best not to barter alone. Bring a friend or family member, especially the first time.
- Tell someone you trust where you are going, who you are meeting, and when you should be back. Share your live location if you can.
- Do not give your home address. Do not invite a stranger to your home, and do not go to their home.
- Keep your phone charged. Keep your money, bank details, and passwords private. Do not carry large cash for a barter.
- Look at the food or goods before you trade. Check freshness, smell, and quantity together.
- Wash fruit and vegetables well. Cook food properly and eat cooked food while it is fresh. If it looks or smells bad, do not eat it.
- Agree the trade before you meet. If the person changes the place, the time, or the deal at the last minute, be careful.
- Trust your feelings. If something feels wrong, walk away. No trade is worth your safety.
- Women, young people, and elders: take extra care. Bring someone, stay in public, and finish before dark.
- Report bad actors to the organizer and to local authorities if needed, so they can be removed and others stay safe.

## Starter examples

Until the Sheet is connected, the board shows a few clearly labeled
**starter examples** so people can see how a post looks. They are not real
people. Real posts from your form appear above them.

## License

Free for any community to copy, adapt and use. Grown by us, traded by us,
eaten by us.
