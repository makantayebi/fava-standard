# v0.0.7 — Y/D swap correction, اْ added for the glottal stop

## Y and D swap back

`v0.0.6` put یْ (the /j/ consonant reading — Yale, Yemen, York) on
Y/AD06, and left ی (the /i/ vowel reading) on D/AC03. Every actual
target that forked from it disagreed: Android's own fork swapped the
two on exactly this point as of its `v0.0.8`, and kept that swap
through every version since, calling it out each time as "an
intentional, explicit divergence — not a copy error."

Three independent targets ending up on the same swapped assignment is
a sign the *base script* had it backwards, not the forks. This version
corrects it: Y/AD06 now takes ی (/i/), D/AC03 now takes یْ (/j/) — so
a target forking from `v0.0.7` onward needs no divergence here at all.

## اْ — the glottal stop

ع has never had a key in any version of this layout, going back to
`v0.0.1`'s original `.klc` authoring. That was never a deliberate
decision to drop it — it simply wasn't addressed, the same way a few
other gaps have surfaced one at a time as real words exposed them (see
`v0.0.3`'s word-initial اُ/اِ/اَ, `v0.0.4`'s وْ).

This one surfaced from بعدا ("later"): /bæʔd/, with a glottal
catch — not a pharyngeal consonant, Persian never had that Arabic
sound — between the /æ/ and the /d/, and nothing in standard spelling
marks it. The same catch shows up word-medially in plenty of
Arabic-origin words (معنی, تعداد, جماعت) that otherwise spell
perfectly normally in Fava.

The fix follows the same letter+سکون pattern already used for یْ and
وْ: the base letter read in its non-default value. Here the base
letter is ا, and اْ (الف + سکون) marks "a glottal stop, no vowel of
its own" — distinct from plain ا (which never appears on its own
outside the existing word-initial combinations) and from آ (a real
long vowel).

اْ goes on shift+ه/H, alongside آ: both are alef-family sounds on the
same physical key, with shift distinguishing the glottal stop from the
long vowel on the base level. No existing shift value needed to move
to make room — H's shift was unassigned through `v0.0.6`.

## Target forks

Android's fork had already arrived at a form of this independently —
its `v0.0.10` replaced ع (which it had briefly introduced in its own
`v0.0.8`, for unrelated row-reshuffling reasons) with اْ at a different
physical position (U/AD07, not shift+H), for Android-specific key
economy reasons that don't apply to a real physical keyboard. That
fork's `forked_from_script_version` moves to `0.0.7` here (it already
matches this version's Y/D assignment and already has its own اْ), but
its own layout_version does not change — nothing about its actual key
content needs to.
