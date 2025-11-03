# OpenCode MCP Tools

MCP tools and n8n workflow templates for opencode development workflow.

## Tool Categories

### file-system
Advanced file operations with search and batch processing
- `mcp-tools.json` - MCP tool definitions
- Operations: smart_search, batch_edit, code_analysis

### git-workflow
Intelligent Git operations with context awareness
- `mcp-tools.json` - MCP tool definitions
- `smart-code-review.json` - n8n workflow template
- Operations: smart_commit, pr_creator, conflict_resolver

### build-deploy
Build, test, and deployment automation
- `mcp-tools.json` - MCP tool definitions
- `auto-deploy-pipeline.json` - n8n workflow template
- Operations: smart_build, test_runner, deploy_manager

### api-integrator
API testing, monitoring, and integration tools
- `mcp-tools.json` - MCP tool definitions
- Operations: api_tester, webhook_manager, api_doc_generator

### data-processor
Data transformation and analysis tools
- `mcp-tools.json` - MCP tool definitions
- Operations: csv_processor, json_transformer, data_validator

### monitoring-alerts
Application monitoring and alerting system
- `mcp-tools.json` - MCP tool definitions
- `api-health-monitor.json` - n8n workflow template
- Operations: log_analyzer, performance_monitor, alert_manager

## Usage

1. Configure MCP server with tool definitions from each category
2. Import n8n workflow templates into your n8n instance
3. Connect tools to your development workflow

## License

MIT