# HisnLabs Tajweed v2, CoreML

Used by Dima's owner-only second opinion in the recitation check (تسميع). The app downloads the three files of
HisnTajweed.mlpackage and checks each one's SHA-256 before compiling it on the device.

- Model: HisnLabs Tajweed v2, https://huggingface.co/Hisnlabs/tajweed-v2 (revision b3b0503d32b4d9a8a0447880b4564fd3e9d69c15)
- License: Apache-2.0 (the original model, rule engine and code). This is a converted copy: the phoneme head only,
  Hafs (riwaya 0), float16 compute and 8-bit weights, made with Dima's tools/hisn/convert_coreml.py.
- Input: mel [1, 80, T] (Whisper's 80-bin log-mel, T even, 2..3000). Output: logprobs [1, T/2, 43].
