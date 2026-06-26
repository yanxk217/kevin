# Learnings

Corrections, insights, and knowledge gaps captured during development.

**Categories**: correction | insight | knowledge_gap | best_practice

---

## [LRN-20260626-001] haier_ac_integration

**Logged**: 2026-06-26T17:30:00+08:00
**Priority**: high
**Status**: pending
**Area**: home-assistant

### Summary
Successfully integrated 海尔中央空调 (KFRd-72NW/58DBA22) into Home Assistant via banto6/haier custom component

### Details
- Captured clientId and refreshToken from 海尔智家 app via Reqable packet capture
- Configured banto6/haier integration through HA REST API
- Discovered 海尔中央空调 Climate entity: climate.2c37c507ea64_climate
- Full control: temperature, fan speed, mode switching, swing

### Key Lessons
1. **banto6/haier** requires clientId + refreshToken from 海尔智家, NOT username/password
2. YAML: `hvac_mode: off` must be quoted as `"off"` — bare `off` is boolean false
3. Xiao Ai conversation sensor automation condition: use `| length >= 2` to allow short commands like "制冷" (2 chars)
4. **mode: restart** handles rapid re-triggering better than **mode: single**
5. use `{{ trigger.entity_id | replace('sensor.', 'text.') | replace('_conversation', '_execute_text_directive') }}` to dynamically resolve correct TTS speaker entity

### Suggested Action
Add a setup checklist for future Haier/Hon integrations

### Metadata
- Source: hands-on_testing
- Related Files: automations.yaml, configuration.yaml
- Tags: haier, home-assistant, xiao-ai, voice-control

---
