# AI models for Lumafell

The AI models that the photo editor Lumafell downloads (AI settings > Models). They are kept here so that the app does not
depend on the places they came from. Other people made them: the notices credit them and say what was changed.

| Folder | For | Credits and licenses |
| --- | --- | --- |
| `models-1` | masks, noise reduction, search | [NOTICE.md](models-1/NOTICE.md), `licenses.zip` |
| `models-2` | object removal, faces | [NOTICE.md](models-2/NOTICE.md), `licenses.zip` |
| `models-3` | subject masks | [NOTICE.md](models-3/NOTICE.md), `licenses.zip` |

Every model has its own license, there is none for the repository as a whole. The noise reduction model is under the GPL 3.0;
its source is in `models-1/gpl-sources.zip`. For the older subject mask model (`isnet-general-use`), which
Lumafell uses up to 0.38, the authors only license the code by name, and its training photos are for non-commercial use.

**Files here never change or move**, because the app expects exactly these bytes and checks them against `SHA256SUMS`.
A new or different model goes into a new folder. Single files must stay under 100 MB, GitHub's limit.
