# Modern Ijyiakaryai Writing Systems

**Updated reference document — 10 December 2026**

This revision also records the relationship between the ancient guardian networks and the surviving Ulthyriakyiai mainframes.

This document consolidates the current worldbuilding decisions about the ancestral languages, the development of the two modern Ijyiakaryai writing systems, and the newer design direction for the symbolic tradition. It distinguishes established decisions from working ideas and unresolved design questions so that proposals are not accidentally treated as canon.

## 1. Modern Ijyiakaryai: two writing systems

Modern Ijyiakaryai uses two writing systems concurrently:

1. **Alphabetic writing** — inherited from the shared Kulsirakyil–Sulmakaraik alphabetic tradition. It is the more widespread and usual system for everyday writing, education, administration, law, publications, websites, and modern software development.
2. **Symbolic writing** — inherited from the Niariekyiai, Hayakiyiai, and Merassyilri traditions, which were synthesized through Ulthyriakyiai. It is less common in everyday use but remains fully functional and legally recognized. Complete texts may be written entirely in Symbolic, and the two systems may also be mixed within one text.

The two systems preserve different aspects of Ijyiakaryai history. Alphabetic writing has comparatively strong continuity with its ancestral form. Symbolic writing preserves recognizable ancestral shapes and components, but their uses and conventions have been substantially adapted.

## 2. The two ancestral writing branches

### 2.1 Kulsirakyil and Sulmakaraik: shared alphabetic heritage

- Kulsirakyil and Sulmakaraik inherited and developed the same broad alphabetic writing tradition from a shared ancestor.
- Their spoken languages were distinct despite using the same alphabet.
- Their vocabulary, pronunciation, and speech patterns influenced one another over time. Each developed its own mixed or contact-influenced speech varieties rather than simply becoming identical to the other.
- Their original vocabularies are not merely pronunciation variants of one inherited word list. Each tradition contributed its own words for concepts, and modern Ijyiakaryai may preserve both words when they refer to the same or closely related concepts. In some cases, one becomes the standard term while both may remain in use.
- The alphabet has a European-style visual direction as a design reference. It should have its own Ijyiakaryai identity rather than simply looking like ordinary English typography.
- The shared alphabet can represent Ulthyriakyiai names and words using its existing writing resources; it does not need an entirely separate alphabet just to spell those terms.

The modern alphabetic system therefore has a relatively direct orthographic relationship with Kisarakyil and Sakigaraik, even though modern speech has changed through contact and convergence.

### 2.2 Ulthyriakyiai: a synthesis of three writing traditions

Ulthyriakyiai emerged as the Niariekyiai, Hayakiyiai, and Merassyilri civilizations blended into one civilization. Their writing traditions did not simply remain three separate scripts used side by side. Their components and conventions merged into one integrated symbolic writing tradition.

The unified system draws on all three ancestral traditions, while changing how some inherited forms are used. It is a cultural synthesis, not a literal preservation of three untouched scripts.

The convergence of the three cultures and the emergence of early Phuryiai both predate the Great Elven Tragedy of **18,247 BC**. The tragedy therefore did not create Phuryiai or cause the three cultures to merge; both developments had already taken place.

### 2.3 Kulsirakyil and Sulmakaraik: lost symbolic-script heritage

Kulsirakyil and Sulmakaraik also possessed extensive collections and traditions of symbolic writing in antiquity. These were distinct from the Ulthyriakyiai Phuryiai tradition. Much of this older symbolic heritage was lost during a historical tragedy associated with **Isindor**. The exact chronology and circumstances of that loss have not yet been fully established, and it should not automatically be equated with the Great Elven Tragedy of 18,247 BC.

Some glyphs and fragments survived. Over time, selected surviving forms were modified and adapted into more readable alphabetic letters, contributing to the visual ancestry of modern **Aphyriakar**. Their transformation was not a simple preservation of the original symbolic writing: the surviving forms took on new alphabetic functions, while much of the original symbolic vocabulary, conventions, and technical knowledge was lost.

This loss helps explain why modern Aphyriakar can preserve visual traces of older Kulsirakyil and Sulmakaraik glyphs without providing direct access to the full ancient scripts or to every system that once used them. It also provides important historical context for the difficulties encountered when restoring and communicating with their ancient automated guardians (see Section 9.5).

## 3. The three ancestral symbolic traditions

The ancient language names currently associated with the three traditions are:

| Ancestral people / language tradition | Ancient language name | Main writing contribution |
|---|---|---|
| Niariekyiais | **Niahagiraiz** | Phonetic signs and multi-component word construction; visual design may use Hiragana as a reference. |
| Hayakiyiais | **Haeon Kaeen** | Single-character words and meaning-bearing symbols; its basic inventory may use common elementary Chinese characters as a reference for coverage and distribution. |
| Merassyilris | **Maene`Saayi** (earlier recorded spelling; see note below) | Its own phonetic letter tradition, syllable-block construction, and inherited modifier conventions. |

**Name-spelling note:** a later message used **Maieve`Saayi** when referring to the Merassyilri tradition. It is not yet clear whether this is a correction, a revised name, or a separate form. Both spellings are retained here as an unresolved naming issue; do not silently replace one with the other until settled.

### 3.1 Niariekyiai: phonetic signs and assembled words

**Current design direction:** use Japanese Hiragana as a visual and structural reference when designing Niariekyiai's written signs.

A technical distinction matters here: **Hiragana is a syllabary, not an alphabet**. Each basic kana represents a moraic sound unit rather than a consonant or vowel letter that can always be separated into independent pieces. It is therefore best described as a model for the shape and behavior of Niariekyiai phonetic signs, unless the Niariekyiai inventory is later defined to work differently. [Unicode's description of Hiragana](https://www.unicode.org/versions/Unicode18.0.0/core-spec/chapter-18/) identifies it as a cursive syllabary.

The design problem identified so far is that a purely phonetic sign system can record pronunciation but does not, by itself, distinguish meanings. Niariekyiai's role in the eventual unified system is therefore not to carry every semantic distinction alone. Its multi-component constructions can coexist with Hayakiyiai's meaning-bearing symbols:

- Niariekyiai-style signs can represent pronunciation or phonetic components.
- Multiple signs can be assembled into longer written words.
- Hayakiyiai symbols can be incorporated where a compact meaning-bearing character is useful.
- The combination can distinguish words that would otherwise look alike if written only phonetically.

The exact unit represented by each Niariekyiai sign—mora, syllable, phoneme, or another unit—has not yet been finalized. Hiragana is a reference, not a requirement to reproduce Japanese phonology or Japanese spelling rules.

### 3.2 Hayakiyiai: single-character words and semantic symbols

Hayakiyiai's distinctive contribution is its use of single written characters that can represent complete words, concepts, or meaningful roots. These characters are not merely phonetic letters.

**Current design direction:** use the distribution and coverage of common, elementary Chinese characters as a reference when planning Hayakiyiai's foundational semantic inventory. The intention is to identify a useful range of basic concepts and common written units, not to reproduce the entire Chinese character system or its full complexity.

The reference should help answer questions such as:

- Which basic concepts deserve a standalone character?
- Which concepts can be expressed through combinations of existing characters?
- Which characters should be common and productive, rather than rare or highly specialized?
- How can a compact foundational inventory cover a large vocabulary?

Chinese character formation includes more than repetition. Repeated components are one possible strategy—for example, tree-related forms can combine repeated tree elements to express a grove or forest—but not every Chinese character or word is formed this way. Hayakiyiai can learn from the semantic richness of a character-based system without inheriting every construction habit.

The user has also established that ancient Hayakiyiai writing was once more elaborate than necessary. After contact with Merassyilri and then Niariekyiai, its character construction became progressively simpler. Older complex forms may remain in historical or ceremonial records, while later forms use more economical construction.

### 3.3 Merassyilri: its own phonetic letters, blocks, and modifiers

Merassyilri must have had a complete writing tradition before meeting Niariekyiai and Hayakiyiai. Its script should not be treated merely as a collection of features borrowed by the later unified system.

Its ancestral writing tradition has a phonetic foundation:

- It has its own inventory of letters or phonetic components.
- Those components are arranged into syllable blocks, with a broad structural inspiration from Hangul.
- The blocks combine to form words.
- Its letter forms and block rules should have a visual identity distinct from both Niariekyiai and Hayakiyiai.
- It has its own modifier conventions, including the backtick-derived marks described in Section 5.

Merassyilri's contribution to the unified system is therefore not redundant. Its phonetic components provide a systematic way to write pronunciation, while Hayakiyiai provides meaning-bearing single-character words and Niariekyiai provides its own multi-component construction tradition.

Merassyilri's modifiers may also have helped Hayakiyiai simplify its older, more repetitive character construction. The broad idea is that a modifier can alter or extend an existing character's interpretation, reducing the need to create a new glyph or repeat a base component in every case. The exact semantic-modifier glyph and its rules remain to be designed. This proposed semantic role must not be confused with the already established reading-modifier function of the smaller backtick.

## 4. How the three traditions influenced one another

The current historical model is a sequence of cultural and writing-system exchange, not three isolated contributions made only at the moment of unification.

### 4.1 Hayakiyiai's influence on the other two

- Hayakiyiai contributed single-letter or single-character words to both Merassyilri and Niariekyiai.
- It also contributed ancient symbols that could be used as compact meaning-bearing elements.

The term “single-character word” describes a written form that can stand for a complete word or concept. It should not automatically be interpreted as a one-syllable spoken word.

### 4.2 Niariekyiai's influence on the other two

- Niariekyiai contributed multi-component word constructions.
- Its constructions could incorporate Hayakiyiai's ancient symbols when those symbols simplified the spelling.
- Niariekyiai's influence later helped make Hayakiyiai's writing more economical.

### 4.3 Merassyilri's influence on the other two

- Merassyilri brought its own phonetic letters, syllable-block construction, and modifier conventions.
- Its component-based approach helped simplify Hayakiyiai's older, more elaborate character construction.
- Its modifier approach may have offered alternatives to repeatedly duplicating a base symbol to express related or intensified meanings. The exact rules are not finalized.

### 4.4 Mutual intelligibility before unification

Niariekyiai, Hayakiyiai, and Merassyilri speakers could understand one another directly without an intermediary language. Their linguistic relationship therefore predated their political and cultural unification.

This mutual intelligibility is a property of their spoken-language relationship, not merely a consequence of sharing writing conventions. The exact degree of mutual intelligibility, regional variation, and limits of comprehension have not yet been specified.

## 5. The backtick convention

The backtick is an inherited feature most consistently associated with the Merassyilri tradition. It appears more occasionally in Niariekyiai and Hayakiyiai.

Two distinct sizes have been assigned different functions:

| Backtick form | Established function | Scope |
|---|---|---|
| Larger backtick | Marks the beginning of a sentence. | Sentence-level punctuation. |
| Smaller backtick | Acts as a reading modifier. | Modifies how written material is read or interpreted. |

The smaller backtick is a **reading modifier**, not a semantic modifier. It can apply either to an individual written component or to an entire written group.

When it modifies an entire group, it is rendered as a **forward tick** placed before the group. This group-level mark is flipped upside down and positioned **below the sentence line or lines** occupied by the group. Although it appears before the group horizontally, it sits beneath the writing; its scope covers the whole group as one reading-modified unit.

This group-level form must remain distinct from the larger backtick, which marks the beginning of a sentence, and from the semantic modifier systems associated with Hayakiyiai and Merassyilri. The backtick should not be treated as a name/subname separator.

## 6. The unified Ulthyriakyiai symbolic system

The Ulthyriakyiai system combines components of all three ancestral traditions into one writing system.

A useful working model is that different written units can serve different purposes within the same text:

| Component type | Main role |
|---|---|
| Hayakiyiai-derived semantic character | Represents a word, concept, or meaningful root. |
| Niariekyiai-derived phonetic / assembled sign | Records pronunciation and participates in multi-component word construction. |
| Merassyilri-derived phonetic component and syllable block | Provides a systematic way to construct and represent spoken syllables. |
| Inherited modifier | Changes a reading or, if a separate semantic modifier is established, changes or extends meaning. |

A word does not have to use every component type. Some words may be represented by one meaning-bearing character; others may use multiple phonetic components; still others may mix semantic characters and phonetic signs. The system should not force every word into one spelling pattern.

### 6.1 Simplification and historical layers

The symbolic tradition preserves ancestral shapes but adapts their functions. Ancient documents may therefore look familiar in their component shapes while remaining difficult for modern readers to interpret because vocabulary, grammar, and writing conventions have changed.

Ancient Hayakiyiai forms may be more elaborate than their later simplified descendants. Historical, ceremonial, or specialist writing may preserve older forms alongside modern conventions.

### 6.2 Borrowed vocabulary from the alphabetic tradition

Ulthyriakyiai has a special writing convention, broadly comparable in function to Japanese Katakana, for Kulsirakyil- and Sulmakaraik-origin words that retain a recognizable borrowed-word status.

- This convention does not automatically apply to every word with a distant borrowing history.
- Native Ulthyriakyiai words retain their ordinary symbolic spelling conventions.
- Borrowed terms can coexist with native words that have the same or similar meanings.
- Historical or source-preserving documents may retain the original Kulsirakyil or Sulmakaraik spelling in the shared alphabetic system.

This is a writing convention, not a separate language.

## 7. Modern cross-script representation

The two modern writing systems have an asymmetrical relationship when representing one another's vocabulary:

- The shared alphabetic system can readily spell Ulthyriakyiai names and words using its existing letters and conventions.
- The Ulthyriakyiai symbolic system requires an additional alphabetic or alphabet-like adaptation to represent Kisarakyil and Sakigaraik names and words directly.

This additional alphabetic adaptation would be a companion tool within the broader symbolic writing environment, not a replacement for the symbolic script. Its exact design, name, and status are not yet established.

## 8. Spoken-language evolution and script continuity

The written and spoken histories do not have to evolve at the same rate.

### 8.1 Kisarakyil and Sakigaraik

- Their writing remains comparatively close to the shared ancestral alphabetic tradition.
- Their spoken languages were distinct, even while using the same alphabet.
- Their speech influenced one another over time, producing different mixed or contact-influenced forms rather than one completely uniform speech variety.
- Their vocabulary contributions remain traceable in modern Ijyiakaryai, including cases where both ancestral terms survive for the same concept.

### 8.2 Niariekyiai, Hayakiyiai, and Merassyilri

- Their writing traditions merged into Ulthyriakyiai, preserving recognizable ancestral shapes but adapting their functions.
- Their spoken languages were mutually intelligible before unification.
- The speech that developed through and after unification changed so substantially that modern speech may no longer sound recognizably like any one ancient language.
- Modern Ijyiakaryai can still retain vocabulary, sound patterns, expressions, and other references inherited from those languages.

This can be described as relatively conservative alphabetic-script continuity on one branch and a more extensively transformed symbolic-script tradition on the other, alongside substantial spoken-language change.

## 9. Modern roles of the symbolic system

The symbolic system is not merely decorative or historical. It remains a functional and recognized writing system.

### 9.1 Cultural and semantic role

It preserves ancestral concepts, semantic roots, historical terminology, literary conventions, and cultural references. It is useful in traditional, artistic, historical, and specialized writing.

### 9.2 Ancient technological compatibility

Ancient Ulthyriakyiai machines and infrastructure may retain the original symbolic interfaces, instruction formats, and programming conventions for which they were designed. Modern readers with specialist knowledge can interpret legacy records, interfaces, commands, and protocols.

### 9.3 Military and specialist role

Symbolic literacy is valuable for personnel who maintain or operate ancient defence infrastructure, autonomous systems, archives, and other legacy installations. Literacy levels can range from reading warnings and labels to interpreting technical instructions and maintaining legacy systems.

Knowing the script is not the same as having authorization to operate a system. Authentication and access controls can remain separate requirements.

### 9.4 Ancient programming systems

Ancient Ulthyriakyiai machines use native symbolic programming languages and instruction systems. These are not simply old spellings of modern code; they developed alongside the machinery and may be deeply integrated into its architecture.

Modern programmers generally use newer alphabetic-standard languages for new software and infrastructure. A smaller specialist community studies and maintains the ancient symbolic codebases. Compatibility or translation interfaces may allow modern software to communicate with legacy machinery, while some systems may still require direct symbolic interaction.

The legacy code may be mature, tested, and operationally important even when it is difficult to modify, poorly documented, or impractical to replace. Its age does not by itself make it primitive.

### 9.5 Ancient guardian networks and Ulthyriakyiai mainframes

The ancient automated guardians of Kulsirakyil and Sulmakaraik proved particularly difficult to pacify and reintegrate. One major reason was the loss of much of the symbolic-script heritage and associated technical knowledge on which their original command structures, interfaces, and maintenance practices depended. The survival of the machines did not mean that later generations retained a complete understanding of how to communicate with them. Modern Aphyriakar, despite retaining visual ancestry from selected ancient glyphs, was not a direct substitute for the full symbolic systems and machine protocols that had been lost.

A significant breakthrough came when the surviving **Ulthyriakyiai mainframes** were discovered. These mainframes controlled and maintained the Ulthyriakyiai civilization's own ancient guardian counterpart. Through that counterpart and its still-functioning infrastructure, contact could be established with the remaining Kulsirakyil and Sulmakaraik guardian systems.

The relationship is important to describe precisely:

- The Ulthyriakyiai mainframes directly control their **own** guardian counterpart.
- That guardian counterpart provides a surviving communication link through which it can interact with the Kulsirakyil and Sulmakaraik guardian systems.
- The Ulthyriakyiai system is not thereby established as the direct controller of all three civilizations' guardians. It serves as an intermediary and a means of restoring communication and coordination.
- This connection made it possible to approach the other guardian systems, understand their responses, and work toward their pacification and reintegration.

The discovery was therefore not simply the recovery of a universal shutdown command. It was the rediscovery of a surviving technological relationship: the Ulthyriakyiai guardian network retained a functioning point of contact with its own counterpart, and that counterpart could communicate with the other two ancient systems. The precise protocols, limits of this communication, and the stages of reintegration remain open for further worldbuilding.

## 10. Established modern sound and spelling notes

The following conventions have been specified for modern Ijyiakaryai romanized spellings:

| Spelling | Established sound/value |
|---|---|
| `th` | /θ/, the voiceless dental fricative as in English “think”. |
| `y` | Consonantal /j/ in one role; vocalic /y/ in another role. |
| `ss` | /sː/, a long or geminated S. |
| `ph` | /pʰ/, an aspirated P, not /f/. |
| `r` | /ɹ/, a voiced alveolar approximant, similar to English R. |

An optional vowel-like role for `r` has been discussed but is not a required convention. Its use and pronunciation remain undecided. The value and analysis of other consonants and vowels are not yet fully established.

The following syllabifications were supplied by the user and should be preserved exactly:

- `I•jyiak•ar•yai`
- `Nia•rie•kyi•ai`
- `Ki•sa•ra•kyil`
- `Sa•ki•ga•raik`
- `Ha•yak•i•yiai`
- `Me•rass•yil•ri`
- `Ul•thy•ria•kyi•ai`

The exact analysis of recurring `ky` sequences remains undecided. The division `thy` has been discussed in relation to `th` and vocalic `y`, but the complete phonological inventory is still in progress.

## 11. Design decisions still open

The following questions should remain open until explicitly decided:

1. **Merassyilri language-name spelling:** Is the later form ``Maieve`Saayi`` a correction of ``Maene`Saayi``, a separate form, or a temporary spelling?
2. **Niariekyiai sign unit:** Will each Hiragana-inspired sign represent a mora-like unit, a syllable, a phoneme, or another unit?
3. **Niariekyiai visual design:** Which elements of Hiragana's visual style should be used as inspiration, and how much should the resulting signs differ?
4. **Hayakiyiai base inventory:** Which common or elementary Chinese character list, frequency range, or distribution should guide the initial semantic inventory?
5. **Hayakiyiai glyph design:** How much should the forms be simplified or redesigned rather than copied directly?
6. **Merassyilri modifier system:** What is the full set of its original modifiers, and which modify sounds, readings, syllables, or meanings?
7. **Semantic modification:** What is the full design and rule set for any semantic modifier distinct from the smaller backtick reading modifier?
8. **Syllable-block structure:** What are the exact positional rules for consonant and vowel components in original Merassyilri blocks?
9. **Cross-script alphabet:** What is the name and exact design of the alphabetic adaptation used to represent Kisarakyil and Sakigaraik vocabulary in the symbolic writing environment?
10. **Historical readability:** How much of the ancient symbolic spelling remains readable to modern users without specialist training?

## 12. Core design principles

- Preserve the distinction between a language, a people, a culture, and a writing system.
- Treat the three Ulthyriakyiai ancestral traditions as complete traditions in their own right, not merely as collections of borrowed symbols.
- Let semantic characters, phonetic signs, and syllable blocks coexist because they serve different purposes.
- Do not require every word to follow one construction pattern.
- Use the Japanese and Chinese writing systems as references for particular design problems, not as templates that must be copied wholesale.
- Keep the alphabetic and symbolic systems fully usable in modern life, with different strengths and historical roles.
- Separate confirmed decisions from plausible explanations and untested proposals.

---

**Reference note:** The descriptions of Hiragana and Chinese character formation in this document are comparative design references. The fictional Niariekyiai, Hayakiyiai, and Merassyilri systems retain their own sound systems, glyph designs, and historical development.
