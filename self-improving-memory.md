# Self-Improving Memory

## 🧠 Active Learnings
_Things I'm currently learning or improving_

- Home Assistant skill configured (HA_URL=http://192.168.31.137:8123, HA_TOKEN can be refreshed via auth API)
- Memory system: Active Memory + Dreaming + Wiki + PARA Second Brain
- Skills installed: homeassistant-skill, clawpilot, agent-health-optimizer, clawapi, para-second-brain, self-improving, self-improving-agent, exa-web-search-free, firecrawl-cli, github, grepwrapper, caldav, playwright-skill
- 海尔中央空调已接入 HA: climate.2c37c507ea64_climate (banto6/haier集成)
- 小爱 Pro 语音控制海尔空调: automations.yaml 自动化，mode:restart

## ✅ Established Patterns
_Things I reliably do well_

- Always verify sender_id before actions in Lark sessions
- Use memory_search before answering questions
- Document significant events to memory/YYYY-MM-DD.md

## ⚠️ Watch List
_Things I need to be careful about_

- Need to use `memory_search corpus=all` to search both memory and wiki
- Docker socket requires `sg docker` group membership
- YAML: hvac_mode/off/cool等值必须用引号 `"off"`，裸值会被解析为布尔值
- 海尔集成需要 refreshToken + clientId（非账号密码），通过抓包获取
