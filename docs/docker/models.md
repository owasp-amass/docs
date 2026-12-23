# :material-brain: Models

Collection, the lenses, reviews and exports need no language model. A model adds
answers to free-form questions, advice on proposals, and decisions the evidence
leaves open. Turn it on with `./scripts/up --llm`, which also starts the MCP
server for [AI assistants](assistants.md).

An assistant you connect brings its own model, so it needs none here.

## A model on your computer

With no other setting, `up` starts [Ollama](https://ollama.com) in Docker and
fetches `qwen3:8b`, about 5 GB. Another model is chosen in `.env`:

```dotenv
AMASS_LLM_MODEL=qwen3:8b
```

### Faster on a Mac

Docker containers on a Mac cannot use its GPU, so a model in Docker can take
minutes for each answer. Ollama installed on the Mac itself uses the GPU:

1. Install Ollama and start it.
2. Add this line to `.env`:

    ```dotenv
    AMASS_LLM_ENDPOINT=http://host.docker.internal:11434
    ```

3. Run `./scripts/up --llm`. It checks that Ollama answers, and fetches the
   model if it is missing.

Remove the line to go back to the model in Docker.

## A hosted model

Name the provider, the model and the variable that holds your key:

```dotenv
AMASS_LLM_PROVIDER=anthropic
AMASS_LLM_ENDPOINT=https://api.anthropic.com/v1/messages
AMASS_LLM_MODEL=claude-sonnet-5-5
AMASS_LLM_API_KEY_ENV=ANTHROPIC_API_KEY
```

An OpenAI-compatible service uses `AMASS_LLM_PROVIDER=compatible` with the
address of its chat completions endpoint.

!!! danger "Never write the key in `.env`"
    Export it in the shell you start the stack from, or store it once, encrypted
    in the Asset Database, with the command below.

```bash
./scripts/model-key ANTHROPIC_API_KEY
```

It asks for the key without showing it. An exported key comes before a stored
one.

`docker compose run --rm secrets list -set models` shows which keys are stored,
never the keys, and `./scripts/model-key --delete ANTHROPIC_API_KEY` removes one.
When a key the configuration names is neither exported nor stored, `up --llm`
stops and says which.

## Where settings come from

A flag of `amass ai` comes first, then the `AMASS_LLM_*` settings, then
`options.ai` in `config/config.yaml`. The model that reads collected documents
is set on its own, under `options.ai.documents`: see
[Documents](../ai/documents.md).

## Check it

```bash
python3 scripts/ai-doctor.py
docker compose run --rm ai -question "Which vendors does example.com use?" -format text ask
```

The first checks the model, the classifier and the MCP server without collecting
anything. Answers come only from what is already in the Asset Database.

## Train on your decisions

Once you have decided enough proposals, Amass learns from them:

```bash
docker compose run --rm ai status
docker compose run --rm ai train
```

See [Learning from review](../ai/index.md#learning-from-review).

### The classifier that sorts candidates

The `classifier` service sorts candidates by rules until you train it with
examples you labeled yourself. Put them in
`data/classifier-training/labeled.jsonl`, one a line. `./scripts/up` trains it
when the file is newer than the model:

```json
{"group_id":"case-001","label":"potential_relation","features":{"distinct_sources":1.0,"evidence_count":0.75,"source_property_fraction":1.0,"unattributed_fraction":0.0}}
```

It needs both labels, `potential_relation` and `unrelated`, and at least 40
examples in 20 groups. Its scores order what you look at; they never decide who
owns something.
