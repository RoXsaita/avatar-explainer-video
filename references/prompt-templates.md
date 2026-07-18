# Scene Prompt Templates

Battle-tested prompt structures for `generate_video` (seedance_2_0) and the anchor still. Replace bracketed parts; keep the quality language.

## Anchor still (generate_image)

```
Documentary film still, [16:9]. <<<element_id>>> stands [on a dirt path in a vast
wind farm] at golden hour, medium shot, facing the camera with a confident, warm
expression, about to speak. He wears [a casual dark field jacket over a plain shirt].
Behind him, [the subject environment] under a warm amber sky with soft atmospheric
haze. Natural sunlight from the side, realistic skin texture, photorealistic,
cinematic depth of field, grounded realism, no text, no graphics.
```

Wardrobe and setting chosen here carry through the whole video — pick them deliberately.

## Scene 1 — presenter intro (start_image = anchor still job_id)

```
Photorealistic handheld documentary footage, [16:9], [golden hour + palette].
Multi-shot sequence: [Shot 1, ~2s] sweeping aerial drone shot over [the environment].
[Shot 2, ~5s] cut to medium handheld shot of the man from the reference image
speaking directly to camera with warm energy and natural hand gestures, accurate
lip-sync, slight natural camera sway. [Shot 3, ~3s] closer three-quarter angle as he
turns and gestures toward [the subject]. He speaks [Egyptian Arabic dialect], natural
warm male voice, friendly documentary presenter tone: «[DIALOGUE — 2 short sentences
in the actual dialect]» Natural ambience of [wind/street/room tone] under his voice.
Grounded realism, real skin texture, natural lighting imperfections, no text, no
captions, no graphics, no music.
```

## Middle scene — cutaway / mechanism (voiceover, presenter optional)

```
Photorealistic cinematic documentary footage, [16:9], same [palette] as previous
scenes, same male narrator voice as the reference audio. Multi-shot sequence:
[Shot 1, ~2.5s] camera pushes in from [establishing angle] toward [the mechanism].
[Shot 2, ~4s] seamless transition into a realistic technical cutaway: [the internals,
one mechanism explained visually], warm practical light, fine dust in light beams,
grounded engineering realism, not sci-fi. [Shot 3, ~3.5s] pull back to a majestic
wide of [the environment]. Continuous voiceover in [dialect], calm documentary
narration: «[DIALOGUE]» Soft [mechanical hum/ambience] under the voice. No text, no
captions, no labels, no graphics, no music.
```

Pass scene 1's job_id as `medias` role `audio` so "same narrator voice" is anchored, not hoped for.

## Closing scene — presenter outro (identity via <<<element_id>>>)

```
Photorealistic handheld documentary footage, [16:9], [environment] at deep sunset.
Medium-close handheld shot of <<<element_id>>> walking slowly toward the camera,
speaking to camera warmly and wrapping up, natural gestures, accurate lip-sync;
behind him [payoff visual — e.g. village lights switching on]. He speaks [dialect],
the same natural voice, friendly closing tone: «[PAYOFF DIALOGUE — end on the
so-what]» He smiles at the end. [Ambience]. Grounded realism, real skin texture,
natural lighting imperfections, no text, no captions, no graphics, no music.
```

## Dialogue examples (Egyptian Arabic, wind-turbine explainer)

- Intro: «شايفين المراوح العملاقة دي ورايا؟ دي بتحوّل الهوا لكهربا. لما الهوا بيعدي على الريش الكبيرة دي، بيلفّها زي مروحة ضخمة.»
- Mechanism: «جوّه راس التوربينة، فيه عمود بينقل الحركة لعلبة تروس بتسرّعها، وبعدين المولّد بياخد الحركة دي ويحوّلها لكهربا.»
- Payoff: «وكده يا جماعة، من هوا وبس، بيوت كاملة بتنوّر. الطاقة النظيفة دي هي المستقبل.»

## Why these work

- **Explicit shot list with timings** forces true multi-camera cuts instead of one static take.
- **Dialogue verbatim in «guillemets»** — the model speaks exactly this, so dialect vocabulary lives in the script, not in adjectives.
- **"Grounded realism / not sci-fi"** suppresses the glossy-AI look on technical shots.
- **Palette repetition across scenes** is what makes stitched clips read as one film.
- **The trailing ban list** ("no text, no captions…") prevents baked-in gibberish typography, the most common AI tell.
