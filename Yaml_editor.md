# YAML editor
[[yaml_editor.png|alt=YAML editor]]

If you are **anything** like me, you have a huge, probably messy, directory somewhere with bits and snippets of
Kubernetes YAML in there.
This tool is a simple tabbed-pane editor that can load these in tabs for easy copy&paste actions.
 
The "Open", "Save" and "Close" buttons are pretty obvious. Close does **not** warn about discarding the tab's
content. "Save" makes a backup of the current file (if any). Save also test-parses the YAML and won't save it if not valid (error box will pop up).

"Copy" and "Paste" work with an in-tool clip area to just copy the whole tab and append it in another tab.
Or just keep a quick copy of the current tab. This is intended mostly for merging pieces of YAML into one file.
Paste will add the three dashes as well.

"Pack" will recode the current snippet in the usual Kubernetes "partially JSON" style. It just parses the
content of the tab and sticks the result back in the tab. This does produce an error message if the YAML is not valid.

"Delete" deletes the snippet and closes the tab, no questions asked. There **is** a backup though.

"Restore" allows to load backups.





