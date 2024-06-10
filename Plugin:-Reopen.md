## Description

The ![version shield][shield] Rabbit tracks all buffers that the current window has closed, and orders them in order of most recent close.
This does separate by window, although I should probably add a "global" option.

Also, when opening a new instance of neovim, Rabbit will ask you if you want to recover any of the files you closed with.


### Options
None.



[shield]: https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FVoxelPrismatic%2Frabbit.nvim%2Fmain%2Flua%2Frabbit%2Fplugins%2FVERSION.json&query=%24.reopen&label=Reopen&labelColor=white&color=yellow