# Note
Any changes you apply are in your browser only and will be reverted once you reload the page.

If you want your claim to be published, either [send /u/Gjum the coordinates](https://www.reddit.com/message/compose/?to=Gjum) or
edit [`claims.json`](https://github.com/dev3map/dev3map.github.io/blob/dev/data/claims.json)
(click the pencil button at the top right)
and [create a pull request](https://help.github.com/articles/about-pull-requests/).

# Adding a new claim
Click the `▱` button at the top left, below the zoom buttons.
Your mouse cursor will turn into a plus sign or similar.
Click on the map to add points to your claim.
To finish drawing, click on the most recently placed corner again.

The coordinates of your claim will be displayed in the Javascript console.
To open it, press `F12` (Chrome or Firefox) and select the `Console` tab.
It will look like this:

![2016-09-25-183420_454x175_scrot](https://cloud.githubusercontent.com/assets/2612164/18816740/9c38fe9e-834f-11e6-8bb2-11a27e825d6f.png)

The relevant part is the `[[[-884,2094],[-658,2314],[-898,2640]]]`
at the bottom, which are the corners of your claim.

# Editing a claim
Click on a claim you want to edit. On the popup, click `edit`:

![2016-09-25-183710_224x151_scrot](https://cloud.githubusercontent.com/assets/2612164/18816741/9e5e096c-834f-11e6-9755-a9545dd6ed3f.png)

Now you can change the shape of that claim.
When you are done, click on the claim again, and click `edit` again.
The coordinates of the claim will again be displayed in the Javascript console, see above.
