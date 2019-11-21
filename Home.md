# Publication workflow

## Jekyll templated book website

This is a working document to figure out the publication workflow so that someone else can reproduce or use the publications and its environment.

When the guide is complete it can be transferred back to the main repository in the best way we think fit.

## What does the workflow do?

The process allows the publishing of a book on the Web.

The workflow takes an HTML book file with its assets from the Fidus Writer platform and transforms it into a responsive website published at a URL live on the Web.

The workflow is a manual process that will be automated at some time, but is aimed to have a few steps as possible to avoid introducing errors and to facilitate future multi-format publishing.

## Required software for users machine

* Git - 
* GitHub Desktop (optional) -  https://desktop.github.com/
* Ruby - 
* Jekyll - 
* R - 
* Text editor - your favourite or Atom, Sublime, etc. - Atom - 

## Accounts / logged in preparation needed

* A GitHub account
* logged into GitHub web and GitHub desktop
* Atom - GitHub login via Atom
* RSA key loaded locally if using command line
* Fidus Writer account at https://handbuch.io/ 

## Major steps in work process

* Sign off book in Fidus Writer
* Download HTML book files
* Process HTML files to MD locally
* Enable the MD files to be used in the Jekyll static website publishing system
* Make use of the 'Just the docs' Jekyll layout template
* Preview the site locally
* Send publication to GitHub and GitHub pages
* Rinse Repeat

## Workflow guide

_What I need help with here is the sequence of the steps involved and how specific key parts are configured. What I would suggest is that we get a video call to talk through the steps or we document them some other way here._ 

I have questions like:

* Whats the basic setup
* How are you configuring the theme to be available locally and on GitHub
* Setting source and output locations for Jekyll
* How do you get the copy of the theme to edit locally
* Are you using gh-branch or /docs to serve GitHub pages from?

### Guide

(I will add in more detail, but for the moment just getting the basics in)

1. Confirm that packages are installed: Ruby; Jekyll; Bundler; R

* Ruby -v; Jekyll -v; Bundler -v

## Additional publishing support work

* Metadata
* GitHub files and considerations etc

## Vivliostyle Book-in-Browser Paginated CSS book website

To be done next

# Notes

For the moment I'm just working on a [local copy](https://github.com/mrchristian/just-the-docs) of the theme as it comes from the maker and making the SASS and other configurations needed to enable the styling list [here](https://docs.google.com/document/d/1f59BX8Chs-GUkMYYzY0sa2P3d9OMmwMJB7ArB9lzJIA/edit#heading=h.s799g6rmvv8n). 
