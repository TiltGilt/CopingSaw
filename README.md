# Photo-guided Three.js reconstruction

Drafts for each prompt photo are written through the competition witness and rendered beside the photo.
The closest candidate is refined over gated rounds and returned as a single module.

## Origin

This code is based on [Olauge-Secret/gadwall-tarn-wick](https://github.com/Olauge-Secret/gadwall-tarn-wick) (commit 88d49dd), with three changes for photos at least 1200 px wide: the round 7 and round 9 edits use gpt-6.3-astra, from round 8 a whole rewrite of a large module is sent as a single SEARCH/REPLACE edit, and the budget planner uses measured per-round token costs.

## Third-party code

`miner404/patch.py` and the SEARCH/REPLACE edit format come from kaito0311/3d-gen-sub (MIT License, see `NOTICE.md`).
