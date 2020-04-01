# Git Guide

## Introduction

If you're this far, you probably know Git. But, are you _good_ at it? Chances are, the answer is no.

Even if you can already use Git, there are two reasons you should read this following guide.

- Maintaining proper Git hygiene makes your life and your collaborators' lives much easier.

- Making clever use of all the Git commands at your disposal can increase efficiency and reduce error greatly.

As a side note, if you're a fan of GUIs, you might want to consider downloading a GUI for interacting with Git. One great choice is [Sourcetree](https://www.sourcetreeapp.com). If you use Sourcetree, all your changes and Git history can be easily visualized, and the commands will be more accessible without memorizing all the commands and their flags in the terminal. However, this GUI is _not_ more powerful than Git. The terminal version of Git is even more powerful; you just need to do some digging to discover all the functionalities. So if you're a fan of hacker-style maximum efficiency, you can stick to the terminal for now.

## Proper Git Hygiene

As a foreword, these are just general guidelines. There will often be scenarios when it makes more sense to violate some of these guidelines, or it will simply take too much time to correct a violation. For example, if you implement A, then implement B, then realize you forgot to do something for A, it may be too big a hassle to rebase your history to put the second part of A before B. Then it's fine to just put that last bit in a commit after B.

**General procedure**

Do not work directly on the main repo. Fork the repo and do all work on your fork. If multiple people are working on a large project, it is okay to put that work in a branch of the main repo. Otherwise, keep your fork's master branch in sync with `compserv/master`, and do all of your work in your fork's other branches. For example, you might implement an rsvp bug fix in `origin/rsvp-bug` on your local fork. This might seem unnecessary, but it keeps things much cleaner. If you ask ``Why?'' I ask, ``Why not?'' It's not like good hygiene is a big hassle.

**Committing**

Do not, do NOT implement all your changes at once and push them in a giant commit. Not only is it easy to lose your work this way, it's also harder to tell what is going on. Someone might later want to reverse one of these changes, and it is much easier to do so if all those changes are in one or a few commits. To select which changes to put in a commit, you can make flexible use of `add`: `git add .`, `git add directory/`, `git add *.html`.