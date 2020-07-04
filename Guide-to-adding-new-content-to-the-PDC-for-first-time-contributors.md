**THIS GUIDE IS NOT YET HELPFUL - I am working on turning much of the data input into .json, until then this guide is not super useful.**

This guide is meant to provide a quick, accessible overview of how to add specific features to the Pressure Drop Calculator (PDC). It's intended for people who want to add a thing, but don't know where to start. It mostly deals with changing the program's data files, aside from a bit on python programming (not covered in this article).

## Hey! What if this Calculator had:
 - An extra component calculation
 - A way to include correlations into our calculations
 - A different way to calculate a parameter

All of these can be added into the program mostly via the editing of .txt files. Since a lot of the top level functionality is based around .json files, by altering or adding new .json files these can all be included.

## A Brief Intro Into .json
The PDC's data files are stored in a text format called JSON. JSON looks complicated and intimidating when you first start, but it is just text. You can learn to read it and understand it, and then it isn't mysterious.

### Why should you care about .json?
JSON defines the program's data. If you add JSON to the program that matches the program's expectations about what a bit of JSON should look like, you can add new content to the game.

You can edit JSON with a text editor, like [notepad++](https://notepad-plus-plus.org/) on Windows. Notepad++ has a syntax highlighting mode that understands JSON, so it will help highlight possible mistakes. On Linux, you can use any text editor that you prefer and most of them have JSON syntax modes.

### Json Overview
The PDC's data files are stored in lib/ inside the game's folder. The json files that represent different user-input systems are stored in /saves/. Each JSON file has content that looks something like this:

```json
{
"viscosity_kinematic" : {
    "m^2/s"       : 1,
    "cm^2/s"      : 0.0001,
    "stokes"      : 0.0001,
    "centistokes" : "0.0001/100",
    "ft^2/s"      : "((2.54*12)/100)^2"
  },
"temperature" : {
    "K" : [1, 0],
    "C" : [0, 273.15],
    "F" : ["5/9", "273.15 - 32*5/9"],
    "R" : [1.8, 0]
  }
}
```


JSON has 5 types of things in it:

 - lists are collections of other things, and are enclosed in brackets like this [ "thing", "other thing" ]. items in a list are separated by commas.
 - objects are also collections of other things, but each item in an object consists of a key and a value, like this "volume": 2, . Again, items are separated by commas, and the entire object is enclosed in braces likes this { "sample_object": "value" }
 - strings are words or sentences, and are always enclosed in quotes like this "string". the keys of an object are strings.
 - numbers are numbers, and aren't enclosed in quotes.
 - true and false are special words that are never enclosed in quotes. they're referred to as booleans.

So the sample bit of JSON above is a list with two objects in it. Each object has several keys, some of which have string values, others have number values, and some have a list value and that list is made up of strings and/or number values.

#### About file locations

All files locations referenced in these guides in the program's folder. So if your program is in C:\Users\bob\PDC, then bin\units.json is at C:\Users\bob\PDC\lib\units.json

## Getting your content merged as part of default

The process for getting your new content merged goes like this:

1. Fetch and branch the repo, develop your new content, test it.
2. Verify that your JSON content matches the PDC's JSON style. 
3. Commit your changes and push them to your repo.
4. Go to https://github.com/louvill/AAE535dPCalc/pulls and open a new pull request. Read the instructions in the pull request and format your summary line correctly.
5. Wait a few minutes or so, and then review your pull request. If there is a cell at the bottom stating that there are conflicts in the PR, you will need to enter conflict resolution and modify any commits you've made to ensure they don't break the software.
6. Wait some more. Possibly for 2-3 days.
7. At some point, someone who isn't a first time contributor will review your PR and request that you make changes. Make them. There's a slight chance that the reviewer is requesting a nonsense change, and if so, defend your content, but most likely they know more than you do and you should make the requested changes.
8. Repeat steps 6 and 7 until no one is requesting any changes and at least a week has passed since you last updated.
At this point - when your PR passes all tests, you've made all the requested changes, and you've waited at a week - and not sooner, if your PR hasn't been merged, then you should email one of the main contributers and see what it will take to have your contribution merged.
9. At some point, your PR will be merged. Bask in the glory of contributing to the PDC, and then get started on your next PR.

I may have made the process of submitting a PR sound difficult, but the PDC community is friendly and welcoming to new content. There's just a process that you need to go through, because there are a lot more people who want to add new content than there are people who can review content for inclusion. Be patient, ask for advice, and soon you'll be one of the main contributors reviewing other people's pull requests.
