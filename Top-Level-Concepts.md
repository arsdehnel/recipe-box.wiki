While this started as a recipe box idea it's quickly taken a temporary pivot (gosh I hate that word) to a grocery list app.  That was part of the longer-term vision anyway but given the fact that this app is largely about scratching my own itches the grocery pivot makes sense since my current grocery app is garbage and seems to be getting worse.

## User

Obviously the person that is using the app but they also are the owner of the lists and the owner of the recipes.  They can like another user's recipe, comment on it, fork it and probably some other things I'm not thinking of.  

List sharing gets more complicated because trying to share items from user-to-user here gets messier.  One user might want to organize their list according to the aisles at their Target while another wants it organized how they have their kitchen organized.  And a third might want to organize it based on the menu for their household for a week.  

## Lists

The idea (at least for now) is that these are the collection of items that need to be purchased or maybe checked off for some other reason.  Might need to be organize by the store that they're in, the aisle they are in or who knows what else.  Overall the idea remains that they are things to be purchased or checked off.  A future where lists might just be lists could be considered but is outside the initial vision.

## Recipes

These are _way_ more complicated than lists.  They have ingredients which are items but with some extra information (like quantity and preparation).  They have steps which are longer entries that include embedded items (more details on that later).  And then they have just a few bits of metadata about the recipe itself (source, oven temp, servings, etc).

## Items

These cross between the lists and recipes for sure and because of that the item itself is pretty limited in it's data.  Almost to the point that it's under consideration if it should exist at all.  If we're entering items into a list we could query all previous lists pretty quickly whereas having them broken out into a distinct data structure means the queries for lists themselves involve a join which is not as great for performance.  

Really the only thing an item knows about itself is it's name and perhaps a description and image.  What aisle it is in, how many of them are needed for a recipe (or a particular grocery outing) are all housed elsewhere.  And even the user that "owns" the item is sort of irrelevant.  Could be some benefit to not having an owner of an item so there is just one "ground beef" item in all of the recipe box but then what if user A wants a particular picture for it? Then we're storing the item for that user with a reference to the parent one... but for what purpose? The common name?  What is user A wants it to read "Ground Beef", user B wants it to be "Beef -- Ground" and a third "ground beef"?  Then the name isn't even consistent.  Seems like I'm convincing myself to not have a data entity for item... and I think I agree with myself.