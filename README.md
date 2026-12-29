# SeeVault downloads

The files that SeeVault downloads: its versions for Mac and Windows and its optional search models. Get the app at [seevault.seekerscentral.com](https://seevault.seekerscentral.com).

SeeVault's source code isn't here.

SeeVault was called SeeFile until version 1.3 on Mac and 1.3.1 on Windows. From version 1.4 on, each file is here under both names. The two are the same file: `SeeVault-…` is the one to download, and `SeeFile-…` is there because older copies look for that name when they update.

## Search models

Both run on the Mac. SeeVault installs them itself, under Settings, Content Search, and checks every file.

| Release | Model | Licence |
|---|---|---|
| `pictures-1` | [SigLIP Base](https://huggingface.co/google/siglip-base-patch16-224), by Google | Apache License 2.0 |
| `sounds-1` | [CLAP, larger, general](https://huggingface.co/laion/larger_clap_general), by LAION | Apache License 2.0 |

They were changed from the originals: converted to Core ML so they run on Macs. Each release has its licence and the exact source revision in `LICENSE.txt`.
