# Resume of General Branches

On this page, you'll find references for the following topics in the given sections:
- [Dev & Prod Branches](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/General-Branches#dev--prod-branches)
- [Splited Dev & Prod Branches](https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/wiki/General-Branches#splited-dev--prod-branches)

# Dev & Prod Branches

For this project, general branches will be the major branches.

There will be 2 general branches:
- Dev
- Prod

Dev branch has the goal to be the branches where we will push feature and "work in progress" features.

Prod branch has the goal to be a fully functional branch, this code must always be ready to be merged to master.

There is a visual representation of Dev Prod and Master.

<p align="center">
    <img src="https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/blob/master/images/uml_to_master.png">
</p>

# Splited Dev & Prod Branches

Since this project has 3 sides:
- Web Front
- Mobile Front
- Server

There will be one Dev & Prod Branche for each.

The goal of each Dev and Prod stay the same, but here a remainder:

Dev branch has the goal to be the branches where we will push feature and "work in progress" features.

Prod branch has the goal to be a fully functional branch, this code must always be ready to be merged to master.

Every merge must follow the following order:
- 1/ Feature branch TO Dev dedicated branch
- 2/ Dev dedicated branch TO Prod dedicated branch
- 3/ Prod dedicated branch TO GENERAL Dev
- 4/ GENERAL Dev TO GENERAL Prod
- 4/ GENERAL Prod TO Maset

Each Dev or Prod branch for the Web, Mobile, and Server side must be named as on the following visual representation

<p align="center">
    <img src="https://github.com/EpitechIT2020/B-YEP-500-PAR-5-1-area-thomas.pean/blob/master/images/uml_branches.png">
</p>