# My AI Code Prep & Cline Workflow for Budget Coding/Debugging (Part 3)

## TL;DR: Quickstart Guide

- **Models & Roles:**
  - Planning & Brainstorming: GLM 4.5, Kimi K2, the newest Qwen3 Coder
  and 2507's, Gemini 2.5 Pro (AI Studio), o4-mini (OpenRouter),
  Claude 3.7 or 4 (Poe), if you have OpenAI Playground configured
  for the 250k free daily tokens, I recommend using those up with o3
  and GPT 5.
  - Problem Solving & Debugging: GPT-5 (free tokens in Playground),
  GLM-4.5 (it seems to be a genius, about Claude 4 level) Claude 4
  (free daily on Poe)
  - Actual Coding: GPT-4.1 via Cline; fallback to Claude 3.5.. or the
  new ones: Qwen3 Coder, Instruct, 2507, GLM 4.5, Kimi K2.
- **Key Tools:**
  - VS Code
  - AI Code Prep GUI – locally scan & curate only the files you need,
  saves so much time
  - Cline (VS Code agent) for step-by-step code execution
  - Free web chats for multi-perspective advice: Poe.com, ChatGPT,
  Grok, Deepseek, Perplexity, OpenAI Playground, AI Studio w/Gemini
  2.5 Pro, Openrouter, duck.ai
- **Quick Workflow:**
  1. Run AI Code Prep GUI to bundle your (if already existing)
  project's relevant files.
  2. Paste that context into your favorite web chat models for planning
  & debugging.
  3. Ask one model to "Write me a detailed Cline prompt for these
  tasks," then refine it (e.g. in ChatGPT).
  4. Copy/paste into Cline set to GPT-4.1 to generate or fix code; if
  it stalls, switch to Claude 3.5.
- **Cost-Saving Hacks:**
  - Enable "share data" in OpenAI Playground for 250k free GPT-4.5,
  o3, (both genius expensive models) & 2.5 MILLION free tokens/day
  for o4-mini, o3-mini!!
  - $10/mo GitHub Copilot subscription gives you rate-limited access
  to Claude models via Cline
  - Pay-as-you-go on OpenRouter for o4-mini, Claude 3.7, and other new
  models

### Some Thoughts

AI is an incredible force multiplier, but it's not a magic wand. The real magic happens when you combine your curiosity, persistence, and willingness to experiment with these powerful tools. Don't get discouraged by bugs or setbacks—every challenge is a chance to learn something new. Mix and match models, try wild ideas, and don't be afraid to break things and rebuild. The best coders aren't the ones who never get stuck—they're the ones who keep moving forward, using every tool and trick at their disposal. Embrace the chaos, enjoy the process, and let your creativity lead the way!

## Latest Model Updates (Aug 2025)

### 💰 Budget-Conscious: Getting Max Value

#### GPT 4.5
This model was discontinued.

#### o3
Possibly equal to Claude 4 in abilities, really great at fixing
hard problems, genius level. Throw your entire codebase in here
with
[AI Code Prep GUI](https://wuu73.org/aicp)

**Free Tokens:** 250k daily when you enable data
sharing in
[Data Controls/Sharing settings](https://platform.openai.com/settings/organization/data-controls/sharing)

#### o4-mini
Not as smart as o3, but very very good, like o3's younger brother

**Free Tokens:** 2.5 million daily when you enable
data sharing in
[Data Controls/Sharing settings](https://platform.openai.com/settings/organization/data-controls/sharing)

#### Gemini 2.5 Pro
Free to use in
[AI Studio](https://aistudio.google.com/). Also very good at fixing hard problems

**Best For:** Complex debugging and architectural
planning

#### Deepseek R1 0528
Super smart model with enhanced reasoning capabilities

**Availability:** Free on Deepseek's web interface

### 🚀 Premium: Fix Problems NOW

#### Claude 4 Sonnet
The mega genius, can fix most problems in one shot if you provide
enough context ([AICodePrep is what I use](https://wuu73.org/aicp)). These also seem to be the best writers, best at everything
really.. the secret sauce

**Use Case:** When you absolutely need it fixed right
the first time

#### Claude 4 Opus
$75 per million tokens, haven't tried it yet myself but I hear its
a super mega genius like Sonnet but even better, magic sauce

**Performance:** Rumored to be the ultimate problem
solver

## Solid Worker Models

These models listen to instructions really well and do as they are told:

#### GPT 4.1
Use the above smarter models for abstract high level design or to fix
problems, then 4.1 to make changes. You can cut and paste output from
anywhere else right into Cline with 4.1 to do the coding.

#### Claude Sonnet 3.5
Good solid model for coding and editing, slightly slower vs 4.1 but
very reliable.

#### Deepseek v3
Pretty good and very cheap for a model that can do edits/code/agent
work.

#### OpenRouter Free Models
Drag the price filter to $0 on
[OpenRouter](https://openrouter.ai/) to see
free models available for testing. Worth experimenting with new ones
as they become available.

## Free Claude 4: lmarena.ai, and More

#### Claude Opus 4 and lmarena.ai

[lmarena.ai](https://lmarena.ai) offers free access to
Claude Opus 4 and Sonnet 4 and others.

Any free usage of anything by Anthropic is worth saving, remembering,
and using. When all else fails, or when you need to get stuff done,
perfectly, and now, choose Claude 4 Sonnet or Opus.

### Latest Model Updates (2025)

#### Claude Sonnet 4 & Opus 4

**Status:** Just released and proving to be the best
models for everything

**Performance:** Fixed some bugs today that were hard for
most other models to handle

**Cost:** More expensive, but accessible through GitHub
Copilot $10/month (rate limited)

**GitHub Copilot Value:** The cheap $10/mo GitHub Copilot
subscription seems to be giving me a very generous amount of Claude 4
uses through the VS Code LM API. I keep using it as my main model in
Cline/Roo Code, and it has not run out yet. I either use GPT 4.1 or
Claude 4, been waiting for it to limit me but it hasn't yet (they say
that GPT 4.1 is unlimited). I always hate subscriptions for anything,
but this particular one is insanely good value.

**Strategy:** Save Claude 4 for tough problems, use GPT
4.1 for regular coding

#### GPT 4.5

**Performance:** Excellent for bug fixing and complex
problem solving

**Token Limits:** 250k tokens daily if you allow data for
model training

**Cost Hack:** Free under the 250k token limit when you
enable data sharing in settings

**Use Case:** Great for using AI Code Prep tool to
analyze entire codebases

### NEW!! Bad ass new Chinese models + GPT 5

#### GLM 4.5
Very much like Claude 4 Opus or Sonnet; follows agentic rules and
uses tools near perfectly. Fixes really hard bugs and handles
complicated tasks with lots of context.

#### Qwen3 Coder 480B
Another super great one; a favorite for being powerful and cheap.

#### Qwen3 Instruct & Thinking 2507
Similar to Qwen3 Coder—strong, dependable, and cost-effective.

#### Kimi K2 (Moonshot)
Feels Anthropic-inspired or trained on Claude-like synthetic data.
Really good; used a lot.

#### GPT 5
Not very good at custom tool usage (e.g., your own tools/MCP/Cline).
Better to plan and fix like this guide suggests using GPT 5 and
other insanely great models like GLM 4.5, then have it write a
prompt for a simpler agent model to do actual editing and tool
usage. GPT 4.1 still wins on value, and the new Chinese models
handle custom tools/Cline easily. I have not played around with this
one yet to know if its good but usually all models are going to be
great at certain things. I am honestly more excited about the
Chinese models, because of cost and the experiences so far have
proven them to be reliably great pretty much all the time.

### Current Coding Workflow (2025)

#### For New Projects:
1. **Planning Phase:** Type all details in notepad
(languages, libraries, servers, etc.)
2. **Multi-Model Consultation:** Paste into multiple
models for different "doctor's opinions":
   - Gemini 2.5 Pro (free)
   - GPT 4.1
   - o4-mini
   - Claude 4 on Poe.com (free daily credits)
3. **Refinement:** Go back and forth to fine-tune details
4. **Task Generation:** Have model write step-by-step task
list for Cline AI coding agent
5. **Execution:** Copy/paste into Cline (or Roo Code) set
to GPT 4.1 for 'act' mode

#### For Problem Solving:
- Use GPT 4.5 with AI Code Prep tool for complex codebase analysis
- Ask GPT 4.5 to "write me a prompt for Cline" to complete tasks
- Choose models based on problem complexity
- Use multiple models for different perspectives

### Test Driven Development & Task Lists

#### Test Driven Development & Task Lists:

Coming to this guide soon (these other topics)Have the AIs create a
detailed task list for Cline, Roo Code, Trae agent, to execute. You
can also instruct Cline or Roo Code to use a markdown file to keep
track of everything it does, checking things off as it completes them.
This will make it easier to track and ensure nothing gets missed.

For now, you can experiment by having a model generate a checklist in
markdown, and then ask Cline or Roo Code to update the file as tasks
are completed.

### Money-Saving Hacks

- **GPT 4.5 & o3:** 250k tokens free daily by enabling
data sharing for model training
- **Cheaper Models:** 2.5 million tokens on o4-mini
(excellent model), 4.1-mini/nano
- **GitHub Copilot:** $10/month gives access to new
Claude models (rate limited)
- Trae IDE currently has free (not limited either, from what I can
tell) Claude 4 and GPT 4.1 no subscription required
- **Poe.com:** Free daily credits for every type of model
- **Web Interfaces:** Use free web chat interfaces for
planning and consultation

### Live Reddit Data & Insights

#### Live Reddit Data Scraping & Daily Insights:

A new feature is coming soon: live scraping of Reddit data and daily
updated info about how people are using AI models. This will include
detailed usage breakdowns, data visualizations, and new insights into
real-world coding workflows and trends.