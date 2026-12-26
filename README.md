# Sátni FST word audio

Optional audio for [Sátni FST](https://github.com/sombyduodji/satni-fst): spoken Finnish, Norwegian and English words.
The app downloads only what the user asks for (one list or a word pack) and keeps it on the device.

The North Sámi audio (voices Biret, Máhtte and Sunná) moved to its own repository,
[satni-audio-sme](https://github.com/sombyduodji/satni-audio-sme), with Sátni FST 1.6.0. Sátni FST 1.5.x and older
fetched it from `s/` in this repository; that folder was removed on 22 December 2026. Sámi clips already downloaded
in those versions keep working.

- `sanat.json`: index, `{"fi" | "nb" | "en": {"<meaning text>": ["sana/<file>.ogg", <seconds>, <rank>, <version>]}}`; `<version>` is the
  first 6 hex digits of the MD5 of the clip file, so a fixed clip gets a new version
  (`<rank>`: frequency rank of the North Sámi word the meaning belongs to, used for the Top 1,000 / 3,000 / 10,000 packs)
- `sana/`: Ogg Opus clips, named `<language>-<first 10 hex digits of the MD5 of the meaning text>.ogg`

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
  Clips added since 26 December 2026 are made with [VoxCPM2](https://huggingface.co/openbmb/VoxCPM2) (OpenBMB, Apache 2.0)
  in the same reader's voice; they don't carry that watermark.
- **Norwegian:** [Piper](https://github.com/rhasspy/piper) voice `no_NO-talesyntese-medium` (rhasspy/piper-voices, MIT;
  trained on Språkbanken's talesyntese data, CC0).
- **English:** Resemble AI's [Chatterbox](https://github.com/resemble-ai/chatterbox) (MIT), its built-in default voice.

## Licence

The Finnish, Norwegian and English clips are licensed under [CC BY 4.0](LICENSE). Attribution: Sátni FST word audio,
with the voices above.
