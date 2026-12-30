# SigLIP 2 B/32 for LiteRT

Two model files the SwipeClean Android app downloads for its "Better search":

| File | What it does | SHA-256 |
|---|---|---|
| `image.tflite` | a 256 x 256 RGB photo to a vector of 768 numbers | `1bd9b9dfb021e51ea169a9dbf4e59ffc51fa98714de0e6087914541a13b2504f` |
| `text.tflite` | 64 text ids to a vector in the same space | `7ea142c78ff85a91b1d0402697587168802dd154a26ff4c5bccc420a0a8f40ee` |

They are a modified version of [google/siglip2-base-patch32-256](https://huggingface.co/google/siglip2-base-patch32-256)
(revision `94dffa8cb1179de3e03f091dbc3917e5d5a9ae84`), by Google, under the Apache License 2.0; see `LICENSE`.

Changes made: converted to LiteRT; split into an image and a text model with unit-length outputs;
most weights stored in 8 bits; the vocabulary cut from 256,000 pieces to the 120,859 that lowercase
text in Latin letters can use, so the text ids are not the original's.

Not made or endorsed by Google.
