# Pollinations

Pollinations is an network of generative art that is free & open source.

## Overview

Pollinations have python notebooks that can be used for generative art. Generated content is stored on IPFS afterward. Another notebook called `pollinator` runs on colab servers. `pollinator` will fetch the correct notebook from IPFS storage and run it. The logs are piped back to the pollinations.ai from **art notebook** with the help of `pollinator`.

## Pollinator

The main responsibilities of `pollinator` are,

- Preparing the environment.
- Creating a connection with the front-end.
- Running the selected notebook.

The notebook and frontend communication happens through IPFS.

## IPFS

A folder in IPFS is where pollinations start from. The IPFS hash must include input/ folder and a `notebook.ipynb` file inside.

## Notebooks

Notebooks will have their params parsed and delivered to the pollinations.ai frontend.
