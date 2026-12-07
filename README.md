# Ciao, I'm Lucio 👋

I'm a software engineer and MSc student in Data Science and Engineering at
Politecnico di Torino. I work on LLM inference and coding agents. I also
build embedded systems, especially when a project gives me a reason to take
the hardware outdoors.

At AutoForm in Zurich, I've been tuning vLLM for concurrent users and building
coding agents that help engineers investigate static-analysis findings across
a nine-million-line C++ codebase.

## Open source

**[OpenHands Software Agent SDK](https://github.com/OpenHands/software-agent-sdk)**  
While debugging LLM costs, I kept mistaking the running token total for the
cost of a single request. I [updated the visualizer](https://github.com/OpenHands/software-agent-sdk/pull/4146)
to show per-request usage alongside the total, then [fixed an edge case with
parallel tool calls](https://github.com/OpenHands/software-agent-sdk/pull/4193).
I also helped land [structured output support](https://github.com/OpenHands/software-agent-sdk/pull/4207),
so developers can use Pydantic models to define and validate tool responses.

**[HEARD 🏔️](https://github.com/luciobaiocchi/heard)**  
For my bachelor's thesis, I built handheld devices that let hikers share their
positions when there's no cell coverage. Each device uses an ESP32, GPS and
LoRa. The simulator runs the same C++ protocol as the devices, so you can
replay a hike from a GPX track and watch the mesh on 3D terrain in your browser.

**[garage-5060](https://github.com/luciobaiocchi/garage-5060)**  
How much can I get out of a single RTX 5060 Ti with 16 GB of VRAM?
In a single-user benchmark with a 32K-token prompt, quantized Qwen4-35B-A3B
generated 188.7 tokens/s with NInfer. I publish the exact weights, engine
revision and launch settings so others can [reproduce the benchmarks](https://luciobaiocchi.github.io/garage-5060/).

## Writing

I write about the engineering decisions behind my projects. In
[Agent Governance & Security Framework](https://luciobaiocchi.com/blog/agent-governance-security-framework),
I walk through how I decide what a coding agent can access, which credentials
it needs and where its commands should run.

[Website](https://luciobaiocchi.com)
