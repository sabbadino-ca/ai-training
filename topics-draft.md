# GOALS

    - a bottom up approach to let you "guardare sotto il cofano"
    - what falls under the model (API side= and what falls under the harness 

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

### instructions and rules

### commands skills

    - skill lazy loading 
    - skill gotcha

### multi agent / sub agents when yes when not

    - the 3 rules 

### branch and rewind

### deep dive: analyze a cloud code session
