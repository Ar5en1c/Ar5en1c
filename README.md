# Kuldeep Singh

Senior iOS Platform Engineer at Walmart (US shopping app, 100M+ downloads) · Founder of [YouxAI](https://youxai.app) · Creator of [AI Receipts](https://ar5en1c.github.io/ai-receipts/) ([@AIReceiptsShow](https://www.youtube.com/@AIReceiptsShow))

I build 100M+ scale iOS platform systems and AI that runs on your own machine: custom WGSL WebGPU engines, GPU driver fixes, and MCP tools. On [AI Receipts](https://ar5en1c.github.io/ai-receipts/) I benchmark local models on a normal 12GB PC and publish the reproducible CLI flags, playable builds, and broken runs.

### Product

[YouxAI](https://youxai.app) is a Chrome extension and web app that tracks job applications, fills forms from your profile and scores how well a job fits. The model is Google's Gemma 4 E2B, running in the browser through Google's LiteRT-LM web runtime, so your profile isn't sent to a server for those tasks. The code is private. [Chrome Web Store](https://chromewebstore.google.com/detail/youxai-apply-agent/mggpimiojdmbijnlfeibpokbjnbcblnl)

### Browser AI and GPU debugging

- [gemma4-webgpu-engine](https://github.com/Ar5en1c/gemma4-webgpu-engine): an alpha WebGPU engine for Gemma 4 E2B in TypeScript and WGSL, Apache-2.0, no runtime dependencies. I wrote it from Google's published architecture, without copying code from another engine. My earlier speed figures are withdrawn until I re-measure, so the [live bench](https://ar5en1c.github.io/gemma4-webgpu-engine/) runs on your own hardware.
- [gemma4-webgpu-nvidia-subgroup-fix](https://github.com/Ar5en1c/gemma4-webgpu-nvidia-subgroup-fix): root cause and fix for an in-browser Gemma engine that printed garbage on NVIDIA GPUs under Windows. It runs at 213 to 223 tokens/s with correct output on an RTX 5070, against 193 for the community workaround. Reproducer for [Chromium issue 535116173](https://crbug.com/535116173). My patch is [PR #13](https://huggingface.co/spaces/webml-community/gemma-4-webgpu-kernels/discussions/13) on the Hugging Face Space, open and not merged.
- [headroom](https://github.com/Ar5en1c/headroom): a 30-second browser test of your GPU's memory-bandwidth ceiling, plus a canary for that NVIDIA bug. [Try it](https://ar5en1c.github.io/headroom/).
- [webllm-bench](https://github.com/Ar5en1c/webllm-bench) and [qwen2.5-1.5b-ctx8192-mlc](https://github.com/Ar5en1c/qwen2.5-1.5b-ctx8192-mlc): earlier browser benchmarks and an extended-context Qwen build, from before YouxAI moved to Gemma 4.

### MCP and agent tools

- [context-guardian](https://github.com/Ar5en1c/context-guardian): a local MCP server that indexes code, logs and config and gives coding agents search tools. On npm as `context-guardian-mcp`, latest release 0.3.1. Its README reports 43.3% fewer tokens with no accuracy loss on three real scenarios, a small benchmark.
- [youxpc](https://github.com/Ar5en1c/youxpc): a macOS MCP server that shows app windows to an agent as numbered text. A fork of [Ghost OS](https://github.com/ghostwright/ghost-os) by Ghostwright (MIT), and the README says so. On 17 desktop tasks, 3 trials each on one M1, it passed 51 of 51 runs against 46 of 51 for Ghost OS 2.2.1, with 77% fewer tokens. I wrote the harder tasks myself.
- [social-ops-mcp](https://github.com/Ar5en1c/social-ops-mcp): reads analytics from seven platforms through official APIs and drafts posts, with no tool that posts on its own. Publishing needs an exact approval hash and a human yes. Not on npm yet, so build it from source.
- [youxai-mcp](https://github.com/Ar5en1c/youxai-mcp): a hosted remote MCP server with fresh roles from employers' own careers sites, public employer filing records for 20 employers, and OAuth tools for your YouxAI tracker.
- [us-internships-and-new-grad-jobs](https://github.com/Ar5en1c/us-internships-and-new-grad-jobs): US internship and new-grad listings pulled daily from employers' own job boards.
- [localqa](https://github.com/Ar5en1c/localqa): a local sidecar that compacts logs, browser evidence and repo context for coding agents. 53.39% fewer input tokens on one controlled task, and the README says size ratios aren't billing savings.

### Elsewhere

[Portfolio](https://ar5en1c.github.io/react-portfolio/) · [AI Receipts Hub](https://ar5en1c.github.io/ai-receipts/) · [Explainers](https://ar5en1c.github.io) · [YouTube](https://www.youtube.com/@AIReceiptsShow) · [X](https://x.com/kuldeep_youxai) · [LinkedIn](https://www.linkedin.com/in/kuldeep-5ingh/) · [Instagram](https://www.instagram.com/youxai.app/) · [Hugging Face](https://huggingface.co/Ar5en1c) · [Notes](https://ar5en1c.hashnode.dev) · [kponia05@gmail.com](mailto:kponia05@gmail.com)
