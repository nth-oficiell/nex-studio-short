# Nex Studio — Short vidéo (format YouTube Shorts)

Vidéo verticale de promotion pour le serveur Discord **NexStudio ✨** (boutique de bots Discord, dès 1 €/mois).

- **Fichier** : `nex_studio_short.mp4` — 1080×1920 (9:16), 30 i/s, 35 s, H.264 + AAC
- **Lien raw** : https://raw.githubusercontent.com/nth-oficiell/nex-studio-short/main/nex_studio_short.mp4
- **CDN (lecture directe)** : https://cdn.jsdelivr.net/gh/nth-oficiell/nex-studio-short@main/nex_studio_short.mp4

## Contenu de la vidéo
1. Accroche : « La boutique de bots Discord… la plus sous-côtée ».
2. Révélation Nex Studio + prix « dès 1€/mois » (PayPal, virement, 1 à 12 mois).
3. Six cartes : Gestion (133 commandes), Shield (antiraid), Giveaway, Voice Master, Musique, Ghost Backup.
4. Mise en route : paiement, /changetoken, bot en ligne en 2 minutes, mises à jour automatiques.
5. Appel à l'action : discord.gg/qc66WNmGfx, lien dans la description.

## Titre et description YouTube
- **Titre** : La boutique de bots Discord la plus sous-côtée 👀 (dès 1€/mois)
- **Description** : Gestion, antiraid, giveaways, musique, sauvegarde… Découvre Nex Studio, la boutique de bots Discord dès 1€/mois. Rejoins le serveur : https://discord.gg/qc66WNmGfx #discord #botdiscord #nexstudio

## Sources
- `video/` : scripts Python (voix off edge-tts, mixage audio, rendu PIL + ffmpeg)
- `assets/` : polices, icône du serveur
- `build/vo/` : voix off et horodatages

Régénérer : `python3 video/tts.py && python3 video/mix.py && python3 video/render.py --full nex_silent.mp4` puis mélanger avec `build/audio_pre.wav` (ffmpeg, loudnorm -14 LUFS).
