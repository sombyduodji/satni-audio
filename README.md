# Sátni FST word audio

Optional audio for [Sátni FST](https://github.com/sombyduodji/satni-fst): spoken Finnish, Norwegian and English words,
and the North Sámi voices Biret, Máhtte and Sunná. The app downloads only what the user asks for (one list, a word pack or a
voice pack) and keeps it on the device.

- `sanat.json`: index, `{"fi" | "nb" | "en": {"<meaning text>": ["sana/<file>.ogg", <seconds>, <rank>, <version>]}}`; `<version>` is the
  first 6 hex digits of the MD5 of the clip file, so a fixed clip gets a new version
  (`<rank>`: frequency rank of the North Sámi word the meaning belongs to, used for the Top 1,000 / 3,000 / 10,000 packs)
- `sana/`: Ogg Opus clips, named `<language>-<first 10 hex digits of the MD5 of the meaning text>.ogg`
- `s/mahtte/`, `s/sunna/`: North Sámi words and phrases of the app's word lists, named
  `<first 10 hex digits of the MD5 of the North Sámi text>.ogg`; `s/packs.json` gives the number of clips and bytes
  and, in `"v"`, the version (first 6 hex digits of the MD5) of each clip
- `s/words/biret/`, `s/words/mahtte/`, `s/words/sunna/`: extra North Sámi word pack, the most frequent dictionary
  headwords that have no clip in the app or in `s/mahtte`, `s/sunna`, offered as Top 5,000 / 10,000 / 20,000 packs (`"t"`: clips and bytes up to each rank); `s/words.json` is its index,
  `{"<voice>": {"n": <clips>, "bytes": <bytes>, "t": {"5000" | "10000" | "20000": [<clips>, <bytes>]}, "upto": <rank>, "w": {"<word>": ["<file>", <seconds>, <rank>, <version>]}}}`
  (`<file>`: first 10 hex digits of the MD5 of the word, `<rank>`: frequency rank, `<version>` as above; `"upto"`: every
  word up to this rank has been processed, so a pack is complete when `upto` reaches its limit). Each clip
  was checked with a North Sámi wav2vec2 speech recogniser (Aalto University, Apache 2.0); clips with no speech
  recognised were left out

The texts are the first meanings of the most frequent North Sámi dictionary entries (GiellaLT dictionaries,
CC BY 4.0); frequency ranks come from North Sámi corpus counts. Further Finnish, Norwegian and English clips speak
the most frequent base forms of each language, from the word frequency lists of the
[Leipzig Corpora Collection](https://wortschatz.uni-leipzig.de/en/download) (CC BY); they have rank 999999 and belong
to the All pack only. Every clip was checked with Whisper speech recognition before it was included; a clip whose
transcript did not match its text was left out.

## Voices

- **Finnish:** [Chatterbox Finnish](https://huggingface.co/Finnish-NLP/Chatterbox-Finnish) (Finnish-NLP, MIT; fine-tuned
  from Resemble AI's Chatterbox, MIT). The voice is modelled on a
  [LibriVox recording](https://archive.org/details/salmelan_heinatalkoot_1509_librivox) read by Harri Tapani Ylilammi
  (public domain). The audio carries Resemble AI's inaudible Perth watermark.
- **Norwegian:** [Piper](https://github.com/rhasspy/piper) voice `no_NO-talesyntese-medium` (rhasspy/piper-voices, MIT;
  trained on Språkbanken's talesyntese data, CC0).
- **English:** Resemble AI's [Chatterbox](https://github.com/resemble-ai/chatterbox) (MIT), its built-in default voice.
- **North Sámi (Biret, Máhtte, Sunná):** Divvun's and Giellatekno's speech synthesis (UiT The Arctic University of Norway),
  generated with their public API, which they allow to be used and bundled freely.

## Licence

The Finnish, Norwegian and English clips are licensed under [CC BY 4.0](LICENSE). Attribution: Sátni FST word audio,
with the voices above. The North Sámi clips (Biret, Máhtte, Sunná) are output of Divvun's and Giellatekno's speech synthesis, shared
with their permission; credit: Divvun and Giellatekno, UiT The Arctic University of Norway.
