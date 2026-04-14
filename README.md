# RamaLama Installation - Outreachy

## Table of Contents

- [Overview](#overview)
- [System Setup](#system-setup)
- [Step 1 — Installing RamaLama](#step-1--installing-ramalama)
- [Step 2 — Verifying the Installation](#step-2--verifying-the-installation)

- [Model 1: granite:2b via Ollama Transport](#model-1-granite2b-via-ollama-transport)
  - [Pulling the Model](#pulling-the-model)
  - [Running the Model](#running-the-model)

- [Model 2: merlinite:7b via HuggingFace Transport](#model-2-merlinite7b-via-huggingface-transport)
  - [Pulling the Model](#pulling-the-model-1)
  - [Running the Model](#running-the-model-1)

- [Model 3: tinyllama via OCI Registry Transport](#model-3-tinyllama-via-oci-registry-transport)

- [Solution - Trying Model: tinyllama via HuggingFace Transport](#solution---trying-model-tinyllama-via-huggingface-transport)

- [Model 4: gemma3:12b via HuggingFace Transport](#model-4-gemma312b-via-huggingface-transport)
  - [Attempt with `ramalama run`](#attempt-with-ramalama-run)
  - [Solution: Using `--nocontainer`](#solution-using---nocontainer)
  - [Solution: Using `ramalama serve`](#solution-using-ramalama-serve)

- [Comparison Table](#comparison-table)
- [Models Assemble!](#models-assemble)
- [Key Findings](#key-findings)
- [Conclusion](#conclusion)

## Overview

- In this task I will be installing Ramalama on my system to understand how it can be used to run different AI models locally.

- Not just that but I'll be pulling them using different transports (such as huggingface, ollama, OCI registries etc.) and observing how models responds to different transports, comparing the differences and debugging any errors with proper reasoning.

- While performing all these tasks, I debugged errors, learned about resource constraints and container logs, experimented with inference flags, and even discovered that RamaLama can automatically utilize GPU acceleration through Vulkan without CUDA drivers.

---

## System Setup

- **OS:** Fedora 43 Workstation
- **RAM:** 12GB
- **CPU and GPU:** Only CPU at First later Nvidia GPU detected via Vulkan
- **Container:** Podman

- At first I tried enable CUDA acceleration but got some kernel conflicts so I proceeded with the CPU based inference, later while testing the gemma3:12b model, container logs revealed that Ramalama detected my RTX 3050 via vulkan.

---

## Step 1 — Installing RamaLama

- Installing it was very easy just one DNF command and all set. No complications or any manual dependencies.

**Command:**

```bash
sudo dnf install ramalama
```

![Installation](./assests/installed-ramalama.jpeg)

---

## Step 2 — Verifying the Installation

**Command:**

```bash
ramalama version
```

**Output:**

```
ramalama version 0.17.1
```

![Version Output](./assests/-version.jpeg)

**Command:**

```bash
ramalama info
```

**Output:**

![Info Output](./assests/info-ramalama.jpeg)

**What is found from `ramalama info`:**

- In the ramalama info the output showed `"Accelerator": "none"`, which means that it doesn't detected my GPU but my system has Nvidia RTX 3050. So I tried to enable CUDA by installing `akmod-nvidia` and `nvidia-container-toolkit`. But it caused kernel conflict, which was no wifi drivers on the new kernel I tried rebooting but nothing happened so I used only CPU-based inference. ANd what I learned later that Ramalama detected the GPU via **Vulkan** automatically.

---

## Model 1: granite:2b via Ollama Transport

### Pulling the Model

**Command:**

```bash
ramalama pull ollama://granite3.1-dense:2b
```

**Output**
- Successfully downloaded but took a bit time because it was of 1.46GB in size.

![Granite Pull](./assests/granite-pull.jpeg)

### Running the Model

**Command:**

```bash
ramalama run granite:2b "What are the Four Foundations of the Fedora project?"
```
**Output:**

![Granite Run](./assests/granite-run.jpeg)

**Analysis:**

- No errors found.
- Response was generated at a decent speed and didn't take much time.
- Response was good it mentioned all the four foundations and explained them briefly.

---

## Model 2: merlinite:7b via HuggingFace Transport

### Pulling the Model

**Command:**

```bash
ramalama pull huggingface://instructlab/merlinite-7b-lab-GGUF/merlinite-7b-lab-Q4_K_M.gguf
```

- This is a heavy model, the size was 4.07GB so it took a while to download.
- But Ramalama made it simple through a one-line command.

**Output:**

![Merlinite Pull](./assests/merlinite-pull.jpeg)

### Running the Model

**Command:**

```bash
ramalama run merlinite "What are the Four Foundations of the Fedora project?"
```

**Initial issue:**

- At the run command the model went into looping, generating lots of question repeatedly instead of answering mine.
- This hallucination was controlled by the `--temp 0` flag.

![Merlinite Run](./assests/merlinite-loop.jpeg)

**Command:**

```bash
ramalama run merlinite "What are the Four Foundations of the Fedora project?" --temp 0
```

**The `--temp` flag** makes the model fully deterministic by setting it to 0.

**Output:**

![Merlinite Run](./assests/merlinite-success%20.jpeg)

**Analysis:**

- It was very slower than the granite:2b model due to larger model size (7B vs 2B parameters).
- The quality of response was better though, it also provided links.
- Needed to use `--temp 0` to make it deterministic.
- This was the only model that provided the correct answer.

---

## MOdel 3: tinyllama via OCI Registry Transport

**Command:**

```bash
ramalama pull oci://quay.io/ramalama/tinyllama
```
**Output:**

This pull showed two Errors:

- Unable to copy source from docker.
- Unauthorized error

![OCI Error](./assests/tiny-oci-unauthorized.jpeg)

**Analysis:**

- Got to know that OCI transport on quay.io requires authentication via a Red hat account.
- It doesn't allow any public access like other transport(Ollama or HuggingFace)

---

## Solution - Trying Model: tinyllama via HuggingFace Transport

**Command:**

```bash
ramalama pull tinyllama

ramalama run tinyllama "What are the Four Foundations of the Fedora project?"
```
**Output:**

![TinyLlama Run](./assests/tinyllama-pull-run.jpeg)

**Analysis:**

- This model was the fastest of all the models tested, very efficient( size was 0.46GB)
- Response was not deep at all, headings were provided and a conclusion statement at the end.
- Useful for short answer questions were deep information is not needed.

---

## Model 4: gemma3:12b via HuggingFace Transport

- This was the largest size of model I tested( size was 7.59GB)
- Used the pull command to download it and it took way too much time.

![Gemma Timed out](./assests/gemma-pull.jpeg)

### Attempt with `ramalama run`

**Command:**

```bash
ramalama run gemma3:12b "What are the Four Foundations of the Fedora project?"
```

**Output:**

```
It showed timed out error as shown in the screenshot:
```

![Gemma Timed out](./assests/gemma-run-timeout.jpeg)

**Analysis:**

- This run got health check timeout.
- Got to know that it loaded successfully but took more than 20 seconds through the container logs(`podman logs`).
- By running `podman logs` on the container, I got to know that Ramalama detected my GPU via Vulkan.

![Gemma Logs](./assests/gemma-logs-vulkan.jpeg)

![Gemma Logs](./assests/gemma-loaded-success.jpeg)

### Solution: Using `--nocontainer`

- Why `--nocontainer`? Tried to bypass containers because of the health check timeout, thought it would load it without this overhead.

**Command:**

```bash
ramalama --nocontainer run gemma3:12b "What are the Four Foundations of the Fedora project?"
```

**Output:**

- Failed because `llama-server` was not found locally.
- Tried to bypass but failed.

![No Container Error](./assests/-nocontainer-error.jpeg)

### Solution: Using `ramalama serve`

Instead of using the `ramalama run` command we are going to use the `ramalama serve`, because `ramalama run` got timed out during the health check before the model loaded.

**Command: for the First terminal**

```bash
ramalama serve gemma3:12b
```

![Gemma AsServer](./assests/gemma-asServer.jpeg)

We are going to use two terminals one as server and another one as client, I have done this while making a multithreaded server when I studied the concept of multithreading in OS(Operating Systems).

**Command: for the Second terminal**

```bash
curl http://127.0.0.1:8134/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"gemma3:12b","messages":[{"role":"user","content":"What are the Four Foundations of the Fedora project?"}],"max_tokens":500}'
```

**Result:**

- It took time but responded to the curl request and provided a partially correct answer for the four foundations of fedora.
- Generation speed was relatively slow (~1.89 tokens/second)
- Using `ramalama serve` allowed the model to fully load and run as a local API server.
- This was my key learning and it was good to practice some previous learnings.

![Gemma Serve Response](./assests/server-response.jpeg)

---

## Comparison Table

| Model         | Size   | Transport    | Correct?     | Quality                  |
|--------------|--------|--------------|--------------|--------------------------|
| granite:2b   | 1.46GB | Ollama       | No         | Confident but wrong      |
| merlinite:7b | 4.07GB | HuggingFace  | Yes       | Accurate with `--temp 0` |
| tinyllama    | 0.46GB | HuggingFace  | No         | Fast but shallow         |
| gemma3:12b   | 7.59GB | HuggingFace  | Partial    | Slow but halfway correct    |

---

## Models Assemble!

**Command:**

```bash
ramalama list
```

![RamaLama List](./assests/models-assemble.jpeg)

---

### Key Findings

- Different transports behave differently: Ollama and HuggingFace allow easy, anonymous access, while OCI registries (e.g., quay.io) may require authentication.

- Model size directly impacts performance: Smaller models are faster and more efficient, while larger models provide better quality responses but utilizes more RAM and takes time.

- RamaLama can automatically detect and utilize GPU acceleration via Vulkan, even without explicitly configuring CUDA, helps and simplifies setup.

- Debugging with proper reasoning helps in learning effectively, as trying different solutions broadens understanding and improves problem-solving skills.

- The `--temp` flag is known as Temperature control flag, which makes the models deterministic and `ramalama serve` command runs the model as a local API server.

- Health check timeouts can become a limitation for large models, as they may require more time to initialize than the default container limits allow.

---

## Conclusion

- Does it makes using AI boring? Well I find it boring and cool at the same time, before I use to think that GUI provides a more involved and interactive engagement with AI models. But making things work from one place is just pretty cool and amazing.

- Ramalama delivers a great and the simplest way to work with AI models and get bored, there are many developers who find command line as a great and interesting way to interact with systems and I'm also becoming one (no surprise).

- And for the Outreachy Fedora Project of Developing a SLM/LLMs using the Ramalama RAG, this issue has truly helped me understand the workflow and understand how Ramalama can pull models and even serve. From the moment this issue got assigned to me I have educated myself to have a clear foundation for understanding Ramalama, especially the RED HAT DEVELOPERS channel on youtube has helped me alot in clearing my doubts. Looking forward to connect more dots in the upcoming weeks.

## References

- Ramalama Documentation: https://github.com/containers/ramalama/tree/main/docs
- Fedora Project Documentation: https://docs.fedoraproject.org/

- Granite Model (Ollama): https://ollama.com/library/granite
- Merlinite Model (HuggingFace): https://huggingface.co/instructlab/merlinite-7b-lab-GGUF
- TinyLlama Model: https://huggingface.co/TinyLlama
- Gemma Models (Google): https://huggingface.co/google/gemma

- Podman Documentation: https://podman.io/docs

- Red Hat Developers YouTube Channel: https://www.youtube.com/@RedHatDevelopers


## AI Usage Note

- Claude is used to refine the structure of this documentation, and to troubleshoot some specific errors which occured while executing this task.


## Related posts

- Blog post link- https://utkarsh-blog.hashnode.dev/can-ramalama-really-make-ai-boring-let-s-find-out

- Twitter post link-  https://x.com/Ub_Mishra14/status/2043638103697678451 


