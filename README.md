# RamaLama Installation - Outreachy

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

![Installation](installed-ramalama.jpeg)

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

![Version Output](-version.jpeg)

**Command:**

```bash
ramalama info
```

**Output:**

![Info Output](info-ramalama.jpeg)

**What is found from `ramalama info`:**

- In the ramalama info the output showed `"Accelerator": "none"`, which means that it doesn't detected my GPU but my system has Nvidia RTX 3050. So I tried to enable CUDA by installing `akmod-nvidia` and `nvidia-container-toolkit`. But it caused kernel conflict, which was no wifi drivers on the new kernel I tried rebooting but nothing happened so I used only CPU-based inference. ANd what I learned later that Ramalama detected the GPU via **Vulkan** automatically.

---

## Model 1: granite:2b via Ollama Transport

### Pulling the Model

**Command:**

```bash
ramalama pull ollama://granite3.1-dense:2b
```

- Successfully downloaded but took a bit time because it was of 1.46GB in size.

![Granite Pull](granite-pull.jpeg)

### Running the Model

**Command:**

```bash
ramalama run granite:2b "What are the Four Foundations of the Fedora project?"
```

![Granite Run](granite-run.jpeg)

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

![Merlinite Pull](merlinite-pull.jpeg)

### Running the Model

**Command:**

```bash
ramalama run merlinite "What is the role of RPM packaging in the Fedora project?"
```

**Initial issue:**

- At the run command the model went into looping, generating lots of question repeatedly instead of answering mine.
- This hallucination was controlled by the `--temp 0` flag.

![Merlinite Run](merlinite-run-looping.jpeg)

**The `--temp` flag** makes the model fully deterministic by setting it to 0.

![Merlinite Run](flag--temp-in-merlinite.jpeg)

**Analysis:**

- It was very slower than the granite:2b model due to larger model size (7B vs 2B parameters).
- The quality of response was way too better though, it also provided links.
- Needed to use `--temp 0` to make it deterministic.
- Should be used if we have to deep dive into something.

---

## MOdel 3: tinyllama via OCI Registry Transport

**Command:**

```bash
ramalama pull oci://quay.io/ramalama/tinyllama
```

This pull showed two Errors:

- Unable to copy source from docker.
- Unauthorized error

![OCI Error](tiny-oci-unauthorized.jpeg)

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

![TinyLlama Run](tinyllama-pull-run.jpeg)

**Analysis:**

- This model was the fastest of all the models tested, very efficient( size was 0.46GB)
- Response was not deep at all, headings were provided and a conclusion statement at the end.
- Useful for short answer questions were deep information is not needed.

---

## Model 4: gemma3:12b via HuggingFace Transport

- This was the largest size of model I tested( size was 7.59GB)
- Used the pull command to download it and it took way too much time.

![Gemma Timed out](gemma-pull.jpeg)

### Attempt with `ramalama run`

**Command:**

```bash
ramalama run gemma3:12b "What are the Four Foundations of the Fedora project?"
```

**Result:**

```
It showed timed out error as shown in the screenshot:
```

![Gemma Timed out](gemma-run-timeout.jpeg)

**Analysis:**

- This run got health check timeout.
- Got to know that it loaded successfully but took more than 20 seconds through the container logs(`podman logs`).
- By running `podman logs` on the container, Ramalama detected my GPU via vulkan.

![Gemma Logs](gemma-logs-vulkan.jpeg)

![Gemma Logs](gemma-loaded-success.jpeg)

### Solution: Using `--nocontainer`

- Why `--nocontainer`? Tried to bypass containers because of the health check timeout, thought it would load it without this overhead.

**Command:**

```bash
ramalama --nocontainer run gemma3:12b "What are the Four Foundations of the Fedora project?"
```

**Result:**

- Failed because `llama-server` was not found locally.
- Tried to bypass but failed.

![No Container Error](-nocontainer-error.jpeg)

### Solution: Using `ramalama serve`

Instead of using the `run` command we are going to use the `serve`, because `ramalama run` got timed out during the health check before the model loaded.

**Command: for the First terminal**

```bash
ramalama serve gemma3:12b
```

![Gemma AsServer](gemma-asServer.jpeg)

We are going to use two terminals one as server and another one as client, I have done this while making a multithreaded server when I studied the concept of multithreading in OS(Operating Systems).

**Command: for the Second terminal**

```bash
curl http://127.0.0.1:8134/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"gemma3:12b","messages":[{"role":"user","content":"What are the Four Foundations of the Fedora project?"}],"max_tokens":500}' \
  | python3 -m json.tool
```

**Result:**

- It took time but responded to the curl request and provided a detailed answer for the four foundations of fedora.
- Can be used for getting detailed response for any questions.
- This was my key learning and it was good to practice some previous learnings.

![Gemma Serve Response](server-response.jpeg)

---

## Models Assemble!

**Command:**

```bash
ramalama list
```

![RamaLama List](models-assemble.jpeg)

---

### Key Findings

- Ollama and HuggingFace transport allows anonymous access, but OCI registeries don't.

- Size and Quality are related, if the size is huge it will generate quality respons, but utilizes more RAM and time.

- Debugging with proper reasoning is a great way to learn.

- The `--temp` Flag is known as Temperature control flag.

- Health Check Timeout Limitation can be an obstacle in loading the huge models.

---

## Conclusion

- Does it makes using AI boring? Well I find it boring and cool at the same time, because I think GUI provides a more involved and interactive engagement with AI models. But making everything work from one place is also amazing.

- Ramalama delivers a great and the simplest way to work with AI models and get bored, but there are many who find this great way to interact with systems( I'm also becoming one now surprisingly).

- And for the Outreachy Fedora Project of Developing a SLM/LLMs using the Ramalama RAG, this issue has truly helped me understand the workflow and understand how Ramalama can pull models and even serve. From the moment this issue got assigned to me I have educated myself to have a clear foundation for understanding Ramalama, especially the RED HAT DEVELOPERS channel on youtube has helped me alot in clearing my doubts. Looking forward to connect more dots in the upcoming weeks.
