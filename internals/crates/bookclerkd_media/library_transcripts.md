# bookclerkd_media::library_transcripts

An edition's transcript: what the library has, and asking for one
(`docs/adr/transcripts.md`).

The text itself stays in the transcript files beside the audio; these
routes answer what was listened to and queue the `transcribe` job
([`crate::transcribe`](transcribe.md)). Only the operator, an Owner or an
Administrator may call them: a transcript costs the node processor
time the operator chooses to spend.
