---
name: phonon-voice-docker
description: Start or reuse a local Phonon text-to-speech server in Docker and synthesize speech files from scripts, including narration, dialogue, and voiceovers for video projects. Use when asked to run Phonon or Gradium's xn-ptts in Docker or generate voice with that server.
---

# Phonon voice in Docker

## Start or reuse the server

Use the bundled [Compose file](compose.yaml) with Docker Compose v2 or newer. The pinned upstream CPU image supports Linux amd64 and arm64. The default public Phonon 31m English model needs no credentials. First startup needs internet access to pull the image and fetch model weights and voices. A named volume keeps downloads across restarts.

Set `skill_dir` to this skill's absolute path and run these commands from the user's project. If a Phonon endpoint is already available, check its health and model and reuse it when they match the task.

```bash
export PHONON_URL="http://127.0.0.1:${PHONON_PORT:-8880}"
docker compose -f "$skill_dir/compose.yaml" up -d &&
curl -fsS --connect-timeout 2 --max-time 5 \
  --retry 30 --retry-all-errors --retry-delay 2 --retry-max-time 65 \
  "$PHONON_URL/health"
```

The API has no authentication. Compose publishes it on loopback. If the port is occupied by another service, export a free `PHONON_PORT` and rerun the startup commands. If readiness fails, check `docker compose -f "$skill_dir/compose.yaml" ps` and `docker compose -f "$skill_dir/compose.yaml" logs --tail 80 phonon` for model download or startup errors.

If Docker cannot reach Hugging Face, use an existing local checkpoint with `config.json`, `tokenizer.json`, q8 weights, and its default voice. Stop the instance you started before running the service with that checkpoint. Set `model_dir` to an absolute path Docker can mount. An empty voice catalog setting keeps startup local and serves checkpoint voices.

```bash
docker compose -f "$skill_dir/compose.yaml" run --rm -d --service-ports \
  --volume "$model_dir:/models:ro" -e PTTS_MODEL=/models \
  -e PTTS_VOICE_CATALOG= phonon
```

Check the same health endpoint and use the container ID printed by this command to stop the instance with `docker stop` when needed.

For another language, set both `PTTS_MODEL` and `PTTS_LANG` before startup, for example `PTTS_MODEL=hf://gradium/phonon-40m-fr` and `PTTS_LANG=fr`. Downloads from gated or private repositories require a Hugging Face token with read access to that repository. For a gated 40m checkpoint, first accept the terms on the model page with the account that owns the token. Export the token as `HF_TOKEN` in the shell that starts Compose. The bundled Compose file passes that variable to the container. Keep the token out of the Compose file and project files. Check supported models and licenses in [Phonon's model setup guide](https://github.com/gradium-ai/xn-ptts/blob/v0.8.0/README.md#model-setup).

If Hugging Face returns HTTP 401 or 403 for a gated checkpoint, check the token and the account's access to the selected repository. DNS errors during a download indicate a connectivity issue. Check Docker's network access or use the local checkpoint procedure above.

## Generate a voiceover

Inspect `GET /v1/models` and `GET /v1/audio/voices` on `$PHONON_URL`. Use a listed voice or `default`. The `tts-1` model field is accepted for API compatibility. Compose selects the actual checkpoint. The API accepts up to 4096 characters per request and serves one synthesis at a time by default. Split a long script at scene or sentence boundaries and generate the clips sequentially with the same voice for a given narrator. Leave `speed` at its default.

Run the following with Bash, `curl`, `jq`, and `ffmpeg`. Set `script_path` to a UTF-8 text file and `output` to a new WAV path in an existing project directory. Change `default` to the chosen voice. The server streams raw 24 kHz mono PCM here, and FFmpeg wraps it in a WAV with a finalized header at 48 kHz for video editing.

```bash
(
  set -euo pipefail
  raw=$(mktemp)
  trap 'rm -f "$raw"' EXIT
  jq -n --rawfile input "$script_path" --arg voice default \
    '{model:"tts-1", input:$input, voice:$voice, response_format:"pcm"}' |
    curl -fsS --connect-timeout 5 --max-time 300 \
      -H 'Content-Type: application/json' --data-binary @- \
      --output "$raw" "$PHONON_URL/v1/audio/speech"
  test -s "$raw"
  ffmpeg -v error -nostdin -n -f s16le -ar 24000 -ac 1 -i "$raw" \
    -ar 48000 -c:a pcm_s16le "$output"
)
```

Check the output duration with `ffprobe -v error -show_entries format=duration "$output"` and spot-check the delivery and ending before using it. A streaming generation error can truncate audio after the HTTP response has begun. In a timed video, place the generated clips using their actual durations and regenerate individual lines when delivery or timing needs adjustment.

If the task calls for stopping the instance you started, run `docker compose -f "$skill_dir/compose.yaml" down` to retain the model cache. For additional API settings, see the [upstream server guide](https://github.com/gradium-ai/xn-ptts/blob/v0.8.0/ptts-openai-server/README.md).
