Welcome to the Dungeon Finder wiki!

Here we'll enter the spec for our web app, Dungeon Finder (name tbc).

## What it does

This web app will provide an easy way for Dungeons & Dragons players to match with Game Masters (also known as Dungeon Masters, or DMs for short). Players will be able to view a list of games that have been created by DMs, filterable by a number of different attributes. Players will then be able to rate and review their DM.

## Stack

The app will consist of 2 different systems, an API built by @tomhamiltonstubber using a Python web framework (starlette is the current choice). A frontend app will be built by @codetopixels in HTML, CSS and JavaScript. We'll use 2 different repos for this as we will want to deploy different bits at different stages.

## Views

### Homepage

Not sure what will go on here. Depends if you're logged in I suppose

### Game list view

Search and filter for a list of available games. Filters include:
- No. players
- Paid for
- Date of next game
- How many sessions have been played already
- DM rating
- Adventure module
- Starting level

The information displayed per game in the list will be decided later.

### Game detail view

Shows details on the upcoming game including:
- Players
- Game desc
- Game thumbnail
- No. sessions
- Next session
- In game chat (see below for details)
- Other info from the DM?

Functionality wise, there should be options for the player to leave the game here.

### Edit/New game view

The form for DMs creating/updating a game. Allows them to fill in information about the game

### Player profile view

Views the public profile of a player. Information about how many games they've played etc.

### DM profile view

Views the public profile of a DM. Information on how many games they've hosted, how many have finished, how many are still going etc. There should be an option to review the DM here.

### User profiles

View for editing your user profile

## Functionality

### Users

All users are players, some users can also be DMs. They are different to view the profiles of, as the DM gets proper reviews etc.

### Emails

Currently it looks like [the cheapest option is SES](https://aws.amazon.com/ses/pricing/), they allow 62k emails to be sent for free.

### In game chat

There should be option for users to put messages on the in game group. Once a message has been entered, all users in the group should get an email notifying them of the message with content. Players should have the option to unsubscribe from a group's messages, though DMs messages should always email.

Whether we do private messaging between players/DMs is TBD.

### Reviews

There should be ways for players to review one of their DMs. A DMs should have a rating, not sure how to calculate this as of yet. Perhaps the best way to do it is to only allow reviews once per 6 hours of play time per player per game. That way, people can't spam players and the rating can be created as an average of how much play time they've gotten reviewed.

Should just be a simple star rating plus extra comment.

### Paid games

As an MVP we won't host payments in the system, though we will in time. The best way of doing this is to use Stripe Connect Express payments (each DM has an Express account linked to a main Stripe account owned by us). The cost of this option is currently ~2%. If we were to monetise the product, we could add out fee to this.

## Monetisation

Not totally sure how we would do this currently. One solution is the option above with Stripe CX accounts. Otherwise I think ads with carbon or google ads.

## Long term plan

It would be fantastic to get this integrated with a currently popular D&D site, either roll20 or dndbeyond.