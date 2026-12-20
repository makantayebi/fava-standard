# The Fava alphabet

28 letters, as of `v0.0.7`. This is the official count — the policy
behind it is below, since "how many letters" only has one answer once
"what counts as a letter" is settled first.

## Letter vs. mark

A **letter** represents a sound — a consonant or a vowel — that's part
of a word's actual phonemic content. A **mark** changes *how* a letter
is pronounced without being a sound of its own:

- **ـّ (shadda)** marks gemination — the preceding consonant doubled.
  It isn't a sound by itself, it's a modifier on one.
- **اْ (الف + سکون)** marks a glottal pause — the *absence* of a sound,
  the opposite of a stress in that sense. Also not a letter.

Neither counts toward the 28.

## Forms of the same letter aren't separate letters

ـُ / اُ, ـِ / اِ, and ـَ / اَ are each **one letter**, not two. Same
vowel sound, same letter — the ا+mark spelling is just that letter's
*word-initial form*, required because a word can't start with a bare
combining mark (there needs to be a carrier letter in front of it).
This is a form distinction, the same kind of thing as a letter having
a different joined-up shape depending on where it sits in a word — not
a difference in what sound is being written.

یْ and وْ are **not** forms of ی and و — they're distinct letters in
their own right, with their own distinct sound (the consonant /j/ and
/w/-ish reading, vs. ی/و's vowel readings). The سکون here is
disambiguating *which letter this is*, not just marking a form of the
same one.

## The 28

**23** — single-codepoint consonants and vowel-letters:

```
ق ف ی ج ه خ چ ش س ب ل آ ت ن م ک گ ژ ز ر د پ و
```

**3** — short vowels (each one letter, word-initial form shown second):

```
ـُ / اُ      ـِ / اِ      ـَ / اَ
```

**2** — consonant-reading letters, disambiguated from a vowel-letter
by سکون:

```
یْ      وْ
```

23 + 3 + 2 = **28**.

## Not in the alphabet at all

ث ح ذ ص ض ط ظ ع غ — none of these have ever had a key in any version
of this layout. Not merged into a mark, not a dropped letter — they
were never part of Fava to begin with; the sounds they'd represent are
already covered by the 28 above. Bare ا (no mark) is the same story:
no key types it alone, only ever pre-combined with a vowel mark or
سکون.

## This will drift

This list is accurate for `v0.0.7` specifically. Any future base
script version that adds, drops, or reclassifies a letter should
update this file in the same commit — it's describing data, not
policy that stands on its own once the data moves.
