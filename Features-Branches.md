# Features Branches

WARNING:
This page will use knowledge of the page [General Branches](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/General-Branches#resume-of-general-branches).

Features branches are the branches used to develop features.

These branches must be merged to Dev branch dedicated to your current part.

Here a visual reminder of the dedicated branches:
- Web-Dev
- Server-Dev
- Front-Dev

<p align="center">
    <img src="https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/blob/master/images/uml_dedicated_branches.png">
</p>

These branches must be named by the part "Web", "Server", "Front", following by a "-Feature-", and ending with the name of your feature.

Some examples:
```
Example: Implementing css to the Web Front
Branch Name: Web-Feature-CSS

Example: Implementing CORS protocol to the Front Front
Branch Name: Server-Feature-CORS

Example: Implementing oauth2 to the Mobile Front
Branch Name: Mobile-Feature-OAuth2
```

These branches must be merged with the dedicated branch to your current part (Web/Server/Mobile).

Here a visual representation:

<p align="center">
    <img src="https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/blob/master/images/uml_merge_top.png">
</p>

A full visual representation of merging a Feature branch:

<p align="center">
    <img src="https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/blob/master/images/uml_merge.png">
</p>
