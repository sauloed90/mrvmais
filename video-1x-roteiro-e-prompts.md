# "1x": pacote de produção (30 s, 9:16)

Este pacote acompanha `video-1x.mp4`, a versão animada com silhuetas, luz e grão de filme. Use os prompts abaixo em um gerador de vídeo fotorrealista (Veo, Sora, Kling, Runway, Hailuo) para chegar ao visual "fotografia de cinema". A trilha e os tempos do MP4 servem de guia de montagem.

## Personagem fixo (cole no início de TODOS os prompts)

> Adult person, around 30 years old, short dark wavy hair, light stubble, olive skin, charcoal grey crew-neck sweater, tired but gentle eyes. Same person, same wardrobe in every shot.

Dica: gere primeiro uma imagem de referência desse personagem e use-a como *character reference* / *image-to-video* em todas as cenas. É o jeito mais confiável de manter o mesmo rosto.

## Estilo base (anexar a todos)

> Photorealistic, cinematic 35mm film look, shallow depth of field, anamorphic bokeh, subtle film grain, vertical 9:16, 24fps.

- Cenas 1 a 3: `cool teal-blue grade, restless handheld camera, fast cuts, high contrast`
- Cenas 4 e 5: `warm golden light, long static or slow dolly shots, soft contrast, calm`

## Cenas

| Tempo | Prompt (EN) | Narração |
|---|---|---|
| 0–5 s | Extreme close-up of a finger tapping the "2x" speed button on a voice-message player on a smartphone screen. Behind the phone, a city through a window bursts into time-lapse: clouds racing, car light trails streaking, day and night flickering. Restless handheld micro-shake. Cool blue grade. | "Quando foi que vinte segundos viraram tempo demais?" |
| 5–7 s | Top-down shot: the character eats mechanically, fork moving fast, eyes locked on a bright phone scrolling beside the plate. Cold light from the screen. | "Aceleramos as conversas, as refeições," |
| 7–9 s | The character walks through a dense crowd at rush hour, looking down at the phone; the crowd is a motion-blurred smear, only the character is in focus. Handheld. | "os afetos." |
| 9–11 s | On a sofa, someone beside the character turns and gestures, trying to talk; the character keeps typing, face lit blue by the phone, never looking up. The other person is out of focus. | "Até o descanso." |
| 11–17 s | Night, dark bedroom. The character lies in bed, exhausted face lit only by the phone. In the background, a wall clock's hands spin faster and faster into a blur. Slow creeping push-in, slight tremor. | "Corremos para ganhar tempo... e não sobra tempo para viver." |
| 17–17,4 s | Hard cut to black. Total silence. | (silêncio) |
| 17,4–20 s | Real-time, static shot: steam slowly curling from a ceramic coffee mug on a wooden table in warm morning light; a smartphone lies face down next to it. | "Uma semente não cresce em 2x." |
| 20–22 s | Rain drops sliding slowly down a window, warm blurred lights outside. Real speed, very still camera. | |
| 22–24 s | A long, unhurried embrace between the character and a loved one, backlit by a warm window, slow gentle sway, slow push-in. | "Um abraço também não." |
| 24–27 s | The character, seen from behind, watches the sun setting over the sea; shoulders rise with a deep breath. Golden hour, lens flare. | "A vida não tem pressa." |
| 27–30 s | Close profile in golden light: the character breathes out slowly and closes the eyes. Fade to soft darkness. | "Por que você tem?" |
| 28–30 s | Texto na tela: **1x** (serifa fina, branco quente, centralizado no céu). Única legenda do vídeo. | |

## Áudio

- **Voz:** português do Brasil, calma, pausada, timbre grave e próximo do microfone. A voz do MP4 é sintética (Piper, modelo pt-BR de baixa resolução) e serve só como guia: troque por locução humana ou por uma TTS melhor (ElevenLabs, Azure pt-BR "Antonio"/"Francisca").
- **Trilha:** tique-taque que acelera de 2 para ~18 batidas/s entre 0 e 17 s, com drone grave subindo; **corte seco aos 17,0 s**; 0,4 s de silêncio; chuva leve e piano suave (Fá maior: Fmaj7, C/E, Dm7, B♭maj7, F) até o fim.
- **Mixagem:** voz à frente, música abaixada sob a fala, cerca de −14 LUFS (padrão de redes).

## Entrega

- 1080×1920, 30 fps, H.264 + AAC, 30 s.
- Sem legendas além do "1x" final. A interface "1x → 2x" do player na cena 1 faz parte da ação.
