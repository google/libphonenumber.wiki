# How to Contribute to libphonenumber

Shaopeng Jia, May 25, 2011

## Introduction

This document explains how to contribute patches to the libphonenumber project.

## Details

The libphonenumber is a project for the opensource community, and we are glad to accept patches from the community to make it better. Here are a few simple steps you could take to make a code contribution to the project:
  1. Before starting to write a patch, read the [open issues](https://github.com/googlei18n/libphonenumber/issues) and the [discussion group](https://groups.google.com/group/libphonenumber-discuss) to see if similar issues are already being addressed.
  1. If the issue is not currently being addressed, [create an issue](https://github.com/googlei18n/libphonenumber/issues/new) or start a discussion in the [discussion group](https://groups.google.com/group/libphonenumber-discuss).
  1. Once an agreement is reached on how to address the issue, start to work on a patch and test it in your local environment.
    * Change requests such as adding new phone number ranges must be accompanied with authoritative evidence such as official government or carrier documents.
    * If you cannot share an official document publicly, you can send it to libphonenumber-supporting-docs mailbox. Only the core libphonenumber team has access to view emails sent to this mailbox. You can request to be whitelisted to send emails to this mailbox after signing the CLA (see below).
  1. Meanwhile, sign the CLA for contributing to libphonenumber:
    * If you are contributing as an individual, sign the [individual CLA](https://cla.developers.google.com/about/google-individual?csw=1)
    * If you are contributing as part of a corporation, sign the [corporate CLA](https://developers.google.com/open-source/cla/corporate?csw=1)
  1. Upload the patch to [Rietveld Code Review Tool](http://codereview.appspot.com/) for code review:
    * Click _Create Issue_
    * Click _Go to the Create Issue Form_
    * Fill in the appropriate _Subject_ and _Description_
    * Choose _Google libphonenumber - **trunk**_ under _Base URL_, and leave _Base_ blank
    * Add one of the owner/committers in _Reviewers_
    * Upload the patch under _Data_
    * Click _Create Issue_
  1. Once the patch is reviewed, one of the owner/committers will commit the change on your behalf.