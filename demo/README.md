# VeriPitch Phase A demo: sealed match footage

This folder shows how VeriPitch uses the open C2PA standard to seal football video.

- training-sealed.mp4: a 15-second clip sealed with c2patool. The seal records
  who filmed it, the phone, the date, the place and a match ID.
  Result: valid (screenshot 1).
- training-trimmed.mp4: the same clip trimmed in an ordinary editor.
  Result: the seal is gone (screenshot 2).
- training-tampered.mp4: the sealed clip with a few bytes of video changed.
  Result: the checker reports a mismatch (screenshot 3).
- veripitch-seal.json: the seal contents used.

Limits: this demo uses c2patool's built-in test certificate, and the clip was
sealed on a computer after filming. The VeriPitch app will seal on the phone
at the moment of recording, with a proper certificate.

Check any file yourself: install c2patool and run  c2patool <file name>
