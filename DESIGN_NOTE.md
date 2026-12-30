# Note: Menu layout

The menu has 15 fictional dishes in five categories: BBQ, Desi Handi, Rice, Desserts and Drinks.

I used CSS Grid for the cards: three equal columns on desktop, two on tablets and one on phones. Grid keeps columns even, so a new card takes the next place without any layout change.

Each card is a Flexbox column. The description has `flex: 1`, so it takes the free space and pushes the price to the bottom. Prices therefore line up across a row even when descriptions differ in length.

The header also uses Flexbox, with the logo on the left and links on the right. Filter buttons (All and the five categories) use a small piece of JavaScript to show only the chosen dishes. No card has a fixed height, and no margins are used to force alignment.
