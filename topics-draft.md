# GOALS

    - NOT a duplication of calide code academy courses 
    - a bottom up approach to let you "guardare sotto il cofano"
    - know what falls under the model (API side= and what falls under the harness) 
    

## Json over HTTP

    - chat completions  API (Open Ai) - Born Stateless then got Statefull support
    - Responses API (Open Ai) - Born Statefull
    - Messages API - Born Stateless then got Statefull support

### APIs 'items' types (roles)

    - system
    - user
    - assistant 
    - tools-functions / assistant tool_calls / tool output response

## Local models, proxy Adapters and Routers
  
     Different products support different api formats. 
     Are we locked in ? not exactly: proxy exists to adapt one api interface to another to satisfy consumer needs
    
    - Local models: Ollama, LM Studio, vLLM. Support outpof the box the 3 APIs above but check how good the support is 
    - remote models : remote proxy  (e.g. open router) and local proxy (e.g. LiteLLM)
    

## Token consumption

    - context window size vs cumulative token 
    - prompt caching

## Tool calling & MCP

    - how it works 
    - parallel 
    - tips how write good functiosn 
        - description
        - prefer general flexible tools (similitudine meglio accesso a db con sql che una lista di api endpoints)
        - give instructions about tools only if necessary: try to improve description first (if you can) 
        - check what is returned; return only what really needed by hte model


### MCP

    - tools/list returns list of tools that can be put almost "as is" in the "tools" definition section of the API. More similar is Anthropic Messages API (guess why :) ) 

## Tool search (deferred loading)

## Programmatic tool calling (PTC)

## Harness Loop

    - the basic with a demo : send history and handle tool calls 

### Harness products

    Born mostly for coding 

    - claude code (Anthropic)
    - codex (responses api)
    - copilot (polyglot)
    - antigravity (Enterprise Gateway: Gemini like generateContent Api or Chat Completions - Nomrmal mode: not official)

### Spec driven development "products"

    - sit on top of an harness
    - steer the harness to a specific implementation "style" 
    - keep specs and rationale that bring to the code generation (in contrast to vibe coding).     

## Harness concepts and usage guidelines

### Loop 

you know by now 

### instructions and rules

### Output style 

### commands skills

    - skill lazy loading 
    - skill gotcha

## Advices

### About Writing instructions

Don't ask AI to write its own instructions (not blindly at least): you can ask why an agent did not behave as "you" expected, ask what it would suggest BUT never let it go autonomously, never accept blindly -> it tends to be over verbose and over-fit and mention context specific un-relevant details.
When asking AI to help you improve instructions, specify to consider delete and edit, or it will most times suggest to ADD.

### Requests for Suggestions and Reviews

- Non chiedere all'oste se il vino è buono / Don't imply a response (e.g. "find the bugs") -> **Sycophancy**
- If reviews don't converge, restart from scratch
- Consider asking the main chat to spawn 3 reviewers and then have main thread to "make a recap" (e.g. "what was mentioned/identified/etc.. by both 3 agents? and what by 2 only?")

### multi agent and sub agents when yes when not

Why tempting: start with fresh context. Do not "pollute" a single main conversation context.
Multi agent patterns:

    - routers 
    - orchestrator 
    - handoff 
    - etc.. 

All guidelines say "start with one agent" and then evaluate the split.
Evaluate means : measure before and after a new agent is introduced.

Do not split by functionality or tasks (as you do in classic programming), but SPLIT BY CONTEXT.

Example: an agent for coding test and agent for tests -> do not split : same context

the 3 rules : sub agents are a likely good idea when

    - ratio brief di input e contesto totale agente è basso
    - ratio risposta di output e contesto totale agente è basso
    - ratio del subagente non era già presente nel contesto del chiamante.
       

### Analyze and measure a claude code session

- /context command 
- a script on session files
  

 
