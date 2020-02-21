# Generator for simple applications.
![create](create.png)

You get here with the "Create" button.

You can choose to generate a Pod, a Deployment (recommended) or a Replication Controller.
Optionally you can generate a Namespace section as well.

The "Clone" button will populate the fields from an existing object.

"Clear fields" just resets everything to blank.

"Apply" creates the YAML and sends it to your cluster. You must have the "kubectl" program installed and pointing to the same cluster as this tool -- so take care!

"Delete" will open tree view of objects in your cluster which you can then obliterate as you please.

"Show YAML" will just show the YAML as generated.

"Add detail" is a bit clunky but adds a row to the details table.

Each row is either a local mount (I use NFS to share data between nodes in my clusters so all I need is to
mount something inside the container) or a port definitions.

The tool figures out what is what by the first field. Only the first letter is evaluated: D=DirectoryOrCreate, T=TCP, U=UDP.
 