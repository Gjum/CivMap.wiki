### Add a new claim
<img align="right" src="https://cloud.githubusercontent.com/assets/2612164/19094529/c98d05dc-8a90-11e6-8a54-83b705d68033.png" />

1. open the menu at the top right
2. click `Add a claim`
3. start clicking on the map to add corners
4. set the claim name and a nice color, it should be different from other nearby claims
5. when you are done, copy the `Claim JSON`
  <img align="right" src="https://cloud.githubusercontent.com/assets/2612164/19094558/e7762e7a-8a90-11e6-9657-187ef58e43fe.png" />
  and post it as a comment to your claim announcement on /r/Devoted and **include the text "claim json"**, example:

```
claim json: {"name":"Aquila","color":"#0099ff","positions":[ ... ]}
```

### Edit a claim
<img align="right" src="https://cloud.githubusercontent.com/assets/2612164/19094535/d19cfe80-8a90-11e6-9d69-37a0be8a165a.png" />

1. click on the claim to open its popup
2. on the popup, click `edit` to open the editor
3. edit the claim
    - drag the corners
    - click corners to delete them
    - use the marker in the middle of a line to add a new corner on that line
4. when you are done, post the `Claim JSON` in a new comment as outlined above; do not edit a previous comment because I won't see that it changed

### Notes
- do not reload the page while editing, all changes will be lost
- load a claim by pasting its JSON into the `Claim JSON` field, you can use this for "backing up" and restoring your claim while you edit, or to set coordinates to a "nice" value
- the coordinates in the JSON are ordered `[z, x]`, because `lat, long` is an international standard for map coordinates