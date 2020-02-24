# Tools for engineers
Welcome to my collection of Kubernetes / Docker tools.

This repository should continue to grow and expand with more tools and fixes to the ones already here as I progress in my knowledge and understanding of the wonderful world of Kubernetes.

***
Quick, shameless, plug for myself: I am an IT (DevOps) engineer with over 30 years of experience, currently specialized in Linux, Java, Kubernetes, Docker, MySQL, Tomcat, Ansible... ok, long list.

I am available for freelance/contractor work or (paid) coaching, presentations and/or lectures.

My tarifs are very reasonable (in the Netherlands). 
***



# Menu
[[menu_empty.png|alt=Menu]]

Just a whole lot of options that open floating windows with the actual tools.

Any issues with the cluster as also displayed here.
Normally (happy flow) the display area is empty, as shown.
Sometimes you will briefly see conditions here, when for instance scaling a deployment, until the cluster resettles.

If conditions **are** showing here and do not go away or keep reappearing, you will probably have to investigate and fix an issue! 

## View menu 

### Debug
Not for the faint of heart, dumps the entire cluster configuration in a massive tree view. No other function, this is read-only.
### [Diagram](Diagram)
### Resources
[[resources.png|alt=resources]]
### Show all conditions
[[menu_all_cond.png|alt=show all conditions]]

## [YAML Editor](Yaml_editor)
## [Generator for simple applications](Generator)

Shows the resources as collected by Kubernetes.
I find this far from realistic and am looking into better collection techniques.
Disk usage, for instance, is just computed by adding up all the docker image sizes.

## Delete
Weapon of mass destruction. It shows a tree view of all the objects in your cluster, point and click to delete it. With great power and so on.

As of version 1.3 there is a small bug / inconvenience in that the whole application will freeze until a delete action is actually done. That can take up to a minute, I'm looking into an alternative solution.

## Load, Save, Reset and Edit config
Just manages the configuration file for the tool. Nothing exciting here.

