# Developer Documentation

## Introduction

This document is a short piece of documentation to help future developers of the project hoping to build on this codebase.

Written by Oscar Manglaras 2021-10-06

## Structure

All code for the server is stored inside the `static` directory. The top level of this directory contains the html files for the main pages of the application.
`index.html` is the homepage, `faq.html` is for a future faw page, `workspace.html` contains the main application, and the visualisation
pages are for future graphing of the results of the algorithm.

The contents of the further subdirectories are:

### `build`

This contains the Blockly source code, taken from the [Blockly Github](https://github.com/google/blockly), and installed as instructed
[here](https://developers.google.com/blockly/guides/get-started/web#github).

See the [Blockly](#Blockly-Finicky-Stuff) section before updating this.

### `css`

Contains CSS stylesheets for the application. The initial build of Elea I worked with used mostly in-line or in-html styles, so this directory was not
used as much as it should have been. There are still many styles that could be moved here to make maintenance easier, but I don't have a full
grasp on the overall styling of the site, largely because of how spread out it is.

### `examples`

This directory contains xml files for pre-defined Elea programs, which can be loaded into the workspace. The examples available through
the examples tab of the header loads the xml from these files.

### `scripts`

The Javascript for the site. `acorn_interpreter.js` and `prism.js` are external libraries, and can generally be ignored.

`newblock.js` contains the definitions for all the custom Elea blocks, as well as the generator code for each of those blocks.
See [here](https://developers.google.com/blockly/guides/create-custom-blocks/define-blocks) for how defining blocks works, and
[here](https://developers.google.com/blockly/guides/create-custom-blocks/generating-code) for how code generation works.
`threadblocks.js` is the same, but for the multi-threading blocks; it has been separated for readability.

Most of the important code occurs in `main.js`. This file handles Blockly setup, the triggering of Blockly code generation,
the creation of [Web Workers](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers) to run that code,
and the handling of messages between the browser thread and the web worker to control the code and the UI.
This script also contains code for copying and downloading the Blockly program in either xml or js, something which
could potentially be moved to a separate script to keep things easier to understand.

`workspace.js` handles the dynamic loading of example workspaces without reloading the page. This is separate from main.js due
to that script becoming uncomfortably long. The save/restore code from `main.js` could be moved here since it is thematically
similar, and would clear up `main.js` to only be about generating and running the Blockly code.

`MessageHandler.js` is used to handle multiple threads, and the messages passed between them. This will be covered in more detail in
the [Multi-Threading](#Multi-Threading) section.

`toolbox.js` dynamically loads the Blockly block palette into the html. This was very useful when every example
had its own html page, but now that all pages have been merged into one it should probably be moved back into `workspace.html`.

## How the workspace works

## How `main.js` works

## Multi-Threading

## Blockly finicky stuff

## Known vulnerabilities
