# Text Clip Editor

Adds a new text clip or changes one: use **Add Clip** or **Edit** in the [Text Clips pane](panes-text-clips). The clip is saved in the clip set selected in the pane. See [Text clips](guides-text-clips) for how clips and their fields work.

![The Text Clip Editor](images/en/images/dialogs/text-clip.png)

### Shortcut and hint
The **Shortcut** is a word that inserts the clip: type it in the editor and press Tab or Ctrl+Alt+Space. It must be a single word; leave it empty if you only want to insert the clip from the pane. The **Hint** is the name of the clip, shown in the Text Clips pane and in the list of clips, and every clip needs one.

### Clip text
The text that is inserted, highlighted in the current document's scheme. Write `$1`, `$2` or `${1:default}` for fields that Tab moves between, `$0` for where the caret ends, and `\$` for a plain dollar sign. Variables such as `${PN_FileName}` or `${PN_SelectedText}` are filled in when the clip is inserted.
