# AI-setup-local
local LLM, codeeditor, mcp (local) etc all OFFLINE

tools
- `ollama` , deepseek v4 (on dedicated gpu)
- `non-llm` models, for data analytsis and analysis in general . like xgboost, etc. research more for this
- `ghidra mcp`, mcp to use locally with opencode
- `opencode`, with some config changes in `~/.config/opencode/..<file-stuff>` to have LLM, MCP as locally

my idea is to have plugin or mcp or **skill** like usage button to use local LLM , or non-llm model or etc component of my harness

### the flow i want -

my auditing process :

  - scoping and basic recon like cloc, wget ( to index docs ), check test coverage
  - static analysis
  - recon & noting (shallow learning)
  - fuzzing (for proof of initial static analysis)
  - manual review
  - formal verification
  - dissambly ( ghidra )
  - deep learning (file by file)

so i want command like `/ghidra` , `/static`, `/xgboost` etc which i can run into opencode.
and i also want skill which will follow it's skill for audit harness for protocol and also follow auditing harness steps and use each tool directly and stuff.

like i also will need a skill which creates correct tests for `stateful` fuzzing and `formal verification`
