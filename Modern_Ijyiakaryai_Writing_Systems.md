# Modern Ijyiakaryai Writing Systems

**Updated reference document — 10 December 2026**

This document consolidates the current worldbuilding decisions about the ancestral languages, the development of the two modern Ijyiakaryai writing systems, and the newer design direction for the symbolic tradition. This revision incorporates subsequent decisions about ancestral-language names and pronunciation, the Saaeveyiai adoption of Aphyriakar before the later Merassyilri renaming, the separate semantic-modifier systems, the group-level reading marker, ancient-script readability, symbolic-system security and accessibility, and digital font implementation. It also retains the established history of the ancient guardian networks and their connection to surviving Ulthyriakyiai mainframes. Confirmed decisions, working ideas, and unresolved questions are distinguished so that proposals are not accidentally treated as canon.

## 1. Modern Ijyiakaryai: two writing systems

Modern Ijyiakaryai uses two writing systems concurrently:

1. **Alphabetic writing** — inherited from the shared Kulsirakyil–Sulmakaraik alphabetic tradition. It is the more widespread and usual system for everyday writing, education, administration, law, publications, websites, and modern software development.
2. **Symbolic writing** — inherited from the Niariekyiai, Hayakiyiai, and Merassyilri traditions, which were synthesized through Ulthyriakyiai. It is less common in everyday use but remains fully functional and legally recognized. Complete texts may be written entirely in Symbolic, and the two systems may also be mixed within one text.

The two systems preserve different aspects of Ijyiakaryai history. Alphabetic writing has comparatively strong continuity with its ancestral form. Symbolic writing preserves recognizable ancestral shapes and components, but their uses and conventions have been substantially adapted.

The modern alphabetic family is **Aphyriakar**, with three recognized cultural variants:

- **Kulsirakyil Aphyriakar**
- **Sulmakaraik Aphyriakar**
- **Ulthyriakyiai Aphyriakar**

These variants retain a shared alphabetic ancestry while reflecting the distinct histories and conventions of their respective cultures. The unified native symbolic tradition is known as the **Phuryiai Scripts** (or **Phuryiai**), developed through Ulthyriakyiai.

**Historical Aphyriakar adoption by the Saaeveyiai:** The people later known as the **Merassyilri** were formerly called the **Saaeveyiai**. While still known as the Saaeveyiai, they adopted Aphyriakar. Only afterward did they change their name to **Merassyilri**. The later Merassyilri name also reflects a dynasty bearing the same name. Thus, the Aphyriakar adoption belongs to the Saaeveyiai period of their history, before the people took the Merassyilri name.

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

This loss helps explain why modern Aphyriakar can preserve visual traces of older Kulsirakyil and Sulmakaraik glyphs without providing direct access to the full ancient scripts or to every system that once used them. It also provides important historical context for the difficulties encountered when restoring and communicating with their ancient automated guardians (see Section 9.6).

## 3. The three ancestral symbolic traditions

The ancient language names currently associated with the three traditions are:

| Ancestral people / language tradition | Ancient language name | Main writing contribution |
|---|---|---|
| Niariekyiais | **Niahagiraiz** | Phonetic signs and multi-component word construction; visual design may use Hiragana as a reference. |
| Hayakiyiais | **Haein Yaeig Kyi** | Single-character words and meaning-bearing symbols; its basic inventory may use common elementary Chinese characters as a reference for coverage and distribution. |
| Saaeveyiai (later Merassyilris) | **Maieve`Saayi** | Its own phonetic letter tradition, syllable-block construction, semantic compounds, and inherited modifier conventions. |

The Merassyilri ancestral-language name **Maieve`Saayi** intentionally replaces the earlier recorded form **Maene`Saayi**. It is a deliberate updated name, not a typographical correction to be treated as optional. Its supplied pronunciation is **Mai-eve`Saa-yi**.

**Saaeveyiai** is the former name of the people, not the name of their ancestral language. Their later collective name, **Merassyilri**, followed their adoption of Aphyriakar and also reflects the dynasty of the same name.

The Hayakiyiai ancestral-language name **Haein Yaeig Kyi** consists of three words. Each word is spoken as a single-toned unit; the specific tone values or pitch contours have not yet been assigned. This description does not imply a set of multiple tone categories for each word.

### 3.1 Niariekyiai: phonetic signs and assembled words

**Current design direction:** use Japanese Hiragana as a visual and structural reference when designing Niariekyiai's written signs.

A technical distinction matters here: **Hiragana is a syllabary, not an alphabet**. Each basic kana represents a moraic sound unit rather than a consonant or vowel letter that can always be separated into independent pieces. It is therefore best described as a model for the shape and behavior of Niariekyiai phonetic signs, unless the Niariekyiai inventory is later defined to work differently. [Unicode's description of Hiragana](https://www.unicode.org/versions/Unicode18.0.0/core-spec/chapter-18/) identifies it as a cursive syllabary.

The design problem identified so far is that a purely phonetic sign system can record pronunciation but does not, by itself, distinguish meanings. Niariekyiai's role in the eventual unified system is therefore not to carry every semantic distinction alone. Its multi-component constructions can coexist with Hayakiyiai's meaning-bearing symbols:

- Niariekyiai-style signs can represent pronunciation or phonetic components.
- Multiple signs can be assembled into longer written words.
- Hayakiyiai symbols can be incorporated where a compact meaning-bearing character is useful.
- The combination can distinguish words that would otherwise look alike if written only phonetically.

The exact unit represented by each Niariekyiai sign—mora, syllable, phoneme, or another unit—has not yet been finalized. Hiragana is a reference, not a requirement to reproduce Japanese phonology or Japanese spelling rules.

Niariekyiai also experimented with applying a semantic-modifier approach to its own Hiragana-inspired phonetic signs. This produced only limited benefits: a sound-based sign does not inherently carry a complete meaning for a modifier to refine. The same general approach proved more useful when applied to Hayakiyiai's meaning-bearing characters.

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

**Hayakiyiai semantic-modifier placement:** a semantic modifier may occupy one of four corners around a word or meaning-bearing character: upper-left (UL), upper-right (UR), lower-left (LL), or lower-right (LR). Under the normal convention, only **one corner position** is used for a given word. The selected position contributes to the modified meaning; stacking several corner modifiers on one word is not the ordinary construction.

### 3.3 Merassyilri: phonetic blocks, semantic compounds, and modifiers

The people now known as the Merassyilri were formerly the **Saaeveyiai**. They adopted Aphyriakar while still bearing the Saaeveyiai name, then later changed their name to Merassyilri, which also reflects a dynasty of the same name. This alphabetic adoption is a separate part of their history from the development and preservation of their own symbolic and phonetic writing traditions.

Merassyilri had a complete writing tradition before meeting Niariekyiai and Hayakiyiai. Its script should not be treated merely as a collection of features borrowed by the later unified system.

One part of its ancestral writing tradition has a phonetic foundation:

- It has its own inventory of phonetic letters or components.
- Those components can be arranged into syllable blocks, with a broad structural inspiration from Hangul.
- The blocks provide a systematic way to represent spoken forms.
- Its letter forms and block rules have a visual identity distinct from both Niariekyiai and Hayakiyiai.

Merassyilri also has an established **semantic word-construction pattern**. Most Merassyilri words are formed by combining **two semantic components** and adding a **modifier** that changes the resulting meaning. The modifier's position can vary according to the intended meaning. Moving the modifier to a different position changes the meaning even when the same two semantic components and the same modifier are used.

This semantic compound pattern must not be conflated with Merassyilri's phonetic letters and syllable blocks. They are distinct aspects of its writing tradition; the exact way they interact within every word type remains to be specified.

Merassyilri's semantic modifier approach may also have helped Hayakiyiai simplify its older, more repetitive character construction. One possible benefit is reducing the need to duplicate a base component repeatedly to express a related or expanded meaning. This is a design rationale under consideration; the complete inventory and exact semantics of Merassyilri's modifiers remain to be developed.

Merassyilri's semantic modifiers are distinct from the smaller backtick reading modifier. The latter changes how written material is read, while semantic modifiers change the meaning produced by the component arrangement.

## 4. How the three traditions influenced one another

The current historical model is a sequence of cultural and writing-system exchange, not three isolated contributions made only at the moment of unification.

### 4.1 Hayakiyiai's influence on the other two

- Hayakiyiai contributed single-letter or single-character words to both Merassyilri and Niariekyiai.
- It also contributed ancient symbols that could be used as compact meaning-bearing elements.

The term “single-character word” describes a written form that can stand for a complete word or concept. It should not automatically be interpreted as a one-syllable spoken word.

### 4.2 Niariekyiai's influence on the other two

- Niariekyiai contributed multi-component word constructions to both Merassyilri and Hayakiyiai.
- Its constructions could incorporate Hayakiyiai's ancient symbols when those symbols simplified the spelling.
- Niariekyiai's influence later helped make Hayakiyiai's writing more economical.
- A modifier experiment applied to Niariekyiai's Hiragana-inspired phonetic signs produced only limited benefits. Modifier-based distinctions proved more useful when applied to Hayakiyiai's meaning-bearing semantic characters, where the written units already carried meanings that could be refined.

### 4.3 Merassyilri's influence on the other two

- Merassyilri brought its own phonetic letters and syllable-block construction, as well as a semantic word pattern built from two semantic components plus a position-sensitive modifier.
- Its component-based approach helped simplify Hayakiyiai's older, more elaborate character construction.
- Its semantic-modifier approach may have offered alternatives to repeatedly duplicating a base symbol to express related or intensified meanings. The complete modifier inventory and the precise meaning of each placement remain under development.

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
| Merassyilri-derived semantic compound | Combines two semantic components with a position-sensitive modifier; moving the modifier changes the resulting meaning. |
| Hayakiyiai semantic modifier | Occupies one of four corners around a meaning-bearing word or character, with one corner position used per word under the normal convention. |
| Smaller backtick reading modifier | Changes how an individual component or an entire written group is read; its group-level form is placed below the writing. |

A word does not have to use every component type. Some words may be represented by one meaning-bearing character; others may use multiple phonetic components; still others may mix semantic characters and phonetic signs. The system should not force every word into one spelling pattern.

### 6.1 Simplification, historical layers, and readability

The symbolic tradition preserves ancestral shapes but adapts their functions. Ancient documents may therefore look familiar in their component shapes even when vocabulary, grammar, and writing conventions have changed.

Ancient Hayakiyiai forms may be more elaborate than their later simplified descendants. Historical, ceremonial, or specialist writing may preserve older forms alongside modern conventions.

The current working estimate is that **slightly more than half of ancient symbolic spellings remain readable to modern users without specialist training**. This is an estimate about the continued readability of the spellings, not a guarantee that every reader will understand archaic vocabulary, historical context, rare forms, or technical terminology.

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

### 7.1 Digital encoding and font implementation notes

A custom digital font is a possible way to make Phuryiai readable and writable on modern computers. The following notes record the technical direction discussed so far; they do **not** mean that a final code-point allocation or font has already been created.

Unicode provides three Private Use Areas (PUAs) that can be assigned by a private project:

- Basic Multilingual Plane PUA: `U+E000–U+F8FF` (6,400 code points).
- Supplementary Private Use Area-A: `U+F0000–U+FFFFD` (65,534 code points).
- Supplementary Private Use Area-B: `U+100000–U+10FFFD` (65,534 code points).

Together these provide 137,468 private-use code points. They are not a pre-defined Phuryiai character block: the project would need to maintain its own stable character registry and assign code points to glyphs. The BMP PUA was discussed as a practical starting point, but no range assignment has been finalized.

A proposed design workflow is:

1. Draw and maintain master glyph artwork as vector SVGs in **Inkscape**.
2. Import the SVG outlines into **FontForge**, assign the relevant private-use code points, and build/export a TTF or OTF font.
3. Use **BabelMap** to inspect Unicode blocks and private-use code points and to copy/test assigned characters. BabelMap is a character-map utility, not a glyph editor.

The SVG artwork should remain the editable source of truth, while the font is the compiled delivery format. A versioned registry should record each assigned code point, character identity, glyph source, and any relevant usage or shaping notes. Documents relying on private-use characters will need the matching font installed or embedded to display consistently; another font may map the same private-use code point differently.

The font and code-point map control character identity and visual rendering, not the language's grammar, pronunciation, or semantic rules. Those remain part of the Phuryiai language and orthography specification. OpenType substitutions and positioning may support complex visual assembly, but they do not by themselves define the linguistic rules.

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

### 9.5 Security and accessibility

In the setting, the symbolic writing tradition is substantially more amenable to encryption and secure use than Aphyriakar. This advantage comes with a significant accessibility trade-off: Phuryiai is less immediately accessible to the general population and requires greater familiarity with its symbolic conventions. Its specialist value and its reduced everyday accessibility are two sides of the same design choice.

This security distinction should not be reduced to the idea that unfamiliar glyphs are automatically secure. The specific encryption methods, authentication mechanisms, and technical protections remain separate design questions.

### 9.6 Ancient guardian networks and Ulthyriakyiai mainframes

The ancient automated guardians of Kulsirakyil and Sulmakaraik proved particularly difficult to pacify and reintegrate. One major reason was the loss of much of the symbolic-script heritage and associated technical knowledge on which their original command structures, interfaces, and maintenance practices depended. The survival of the machines did not mean that later generations retained a complete understanding of how to communicate with them. Modern Aphyriakar, despite retaining visual ancestry from selected ancient glyphs, was not a direct substitute for the full symbolic systems and machine protocols that had been lost.

A significant breakthrough came when the surviving **Ulthyriakyiai mainframes** were discovered. These mainframes controlled and maintained the Ulthyriakyiai civilization's own ancient guardian counterpart. Through that counterpart and its still-functioning infrastructure, contact could be established with the remaining Kulsirakyil and Sulmakaraik guardian systems.

The relationship is important to describe precisely:

- The Ulthyriakyiai mainframes directly control their **own** guardian counterpart.
- That guardian counterpart provides a surviving communication link through which it can interact with the Kulsirakyil and Sulmakaraik guardian systems.
- The Ulthyriakyiai system is not thereby established as the direct controller of all three civilizations' guardians. It serves as an intermediary and a means of restoring communication and coordination.
- This connection made it possible to approach the other guardian systems, understand their responses, and work toward their pacification and reintegration.

The discovery was therefore not simply the recovery of a universal shutdown command. It was the rediscovery of a surviving technological relationship: the Ulthyriakyiai guardian network retained a functioning point of contact with its own counterpart, and that counterpart could communicate with the other two ancient systems. The precise protocols, limits of this communication, and the stages of reintegration remain open for further worldbuilding.

## 10. Sound and pronunciation notes

### 10.1 Ancestral language names

- **Maieve`Saayi** is pronounced **Mai-eve`Saa-yi**. Preserve the backtick in the written name and pronunciation guide.
- **Haein Yaeig Kyi** has a three-word structure. Each word is spoken in a single tone; the precise tone values or contours are not yet specified.
- No pronunciation for **Niahagiraiz** has been finalized in the current notes.

These are ancestral-language details and should not automatically be used to infer the pronunciation of modern Ijyiakaryai or the other ancestral languages.

### 10.2 Modern Ijyiakaryai sound and spelling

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

The following questions remain open and should not be treated as finalized canon until explicitly decided:

1. **Niariekyiai sign unit:** Will each Hiragana-inspired sign represent a mora-like unit, a syllable, a phoneme, or another unit?
2. **Niariekyiai visual design:** Which elements of Hiragana's visual style should be used as inspiration, and how much should the resulting signs differ?
3. **Hayakiyiai base inventory:** Which common or elementary Chinese character list, frequency range, or distribution should guide the initial semantic inventory?
4. **Hayakiyiai glyph design:** How much should the forms be simplified or redesigned rather than copied directly?
5. **Merassyilri semantic modifiers:** What is the full inventory of semantic modifiers, and what exact meanings are assigned to each available placement?
6. **Merassyilri phonetic/semantic interaction:** How do the phonetic syllable-block tradition and the two-component-plus-modifier semantic construction interact in different word types?
7. **Smaller backtick on an individual component:** The group-level form is established, but the exact attachment and visual placement rule for a modifier applied to a single component still needs definition.
8. **Syllable-block structure:** What are the exact positional rules for consonant and vowel components in original Merassyilri blocks?
9. **Cross-script alphabet:** What is the name and exact design of the alphabetic adaptation used to represent Kisarakyil and Sakigaraik vocabulary in the symbolic writing environment?
10. **Digital character registry:** Which exact private-use code points will be assigned to Phuryiai characters, and what will the stable glyph inventory and versioning scheme be?
11. **Encryption design:** Which concrete encryption, authentication, and technical protection methods account for the symbolic system's security advantages?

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
