# Sátni FST word audio

Spoken Finnish, Norwegian and English words for [Sátni FST](https://github.com/sombyduodji/satni-fst)'s own word
lists. The app downloads only the clips a list needs, when the user asks for them, and keeps them on the device.

- `sanat.json`: index, `{"fi" | "nb" | "en": {"<meaning text>": ["sana/<file>.ogg", <seconds>]}}`
- `sana/`: Ogg Opus clips, named `<language>-<first 10 hex digits of the MD5 of the meaning text>.ogg`

The texts are the first meanings of the most frequent North Sámi dictionary entries (GiellaLT dictionaries,
CC BY 4.0). Every clip was checked with Whisper speech recognition before it was included; a clip whose
transcript did not match its text was left out.

## Voices

- **Finnish:** [Chatterbox Finnish](https://huggingface.co/Finnish-NLP/Chatterbox-Finnish) (Finnish-NLP, MIT; fine-tuned
  from Resemble AI's Chatterbox, MIT). The voice is modelled on a
  [LibriVox recording](https://archive.org/details/salmelan_heinatalkoot_1509_librivox) read by Harri Tapani Ylilammi
  (public domain). The audio carries Resemble AI's inaudible Perth watermark.
- **Norwegian:** [Piper](https://github.com/rhasspy/piper) voice `no_NO-talesyntese-medium` (rhasspy/piper-voices, MIT;
  trained on Språkbanken's talesyntese data, CC0).
- **English:** Resemble AI's [Chatterbox](https://github.com/resemble-ai/chatterbox) (MIT), its built-in default voice.

## Licence

The clips are licensed under [CC BY 4.0](LICENSE). Attribution: Sátni FST word audio, with the voices above.
