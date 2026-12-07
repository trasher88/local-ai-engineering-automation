# Интеграция инструментов через MCP

[← RAG & Hybrid Retrieval](04-rag-and-hybrid-retrieval.md) · [К описанию кейса](../README.md) · [Agentic AI & Skills →](06-agentic-ai-and-skills.md)

## Инженерная задача

Для использования локальными LLM и клиентскими приложениями специализированных инструментов требовался стандартизованный способ обращения к поиску, базам знаний и файловым операциям. Model Context Protocol (MCP) применялся как механизм интеграции, позволяющий отделять инструментальный интерфейс от реализации прикладной операции.

## Архитектура интеграций

```mermaid
flowchart TD
    subgraph RAG[RAG tool integration]
        RC[MCP client] <--> RS[FastMCP / SSE]
        RS --> RT[Search and answer tools]
        RT --> RR[Retrieval]
        RT -->|Answer tool only| RL[Local LLM]
    end
    subgraph FILE[Filesystem integration]
        FC[llama.cpp client interface] <--> PX[llama-server MCP Proxy]
        PX <--> FS[Filesystem MCP / Node.js]
        FS <--> FW[Restricted workspace]
    end
    subgraph KB[Knowledge Base integration]
        KC[Agent client] <--> KM[MCP server for knowledge access]
        KM <--> KW[Open WebUI knowledge bases]
    end
```


## RAG Tools & MCP Server

Самостоятельно разработан MCP-сервер на Python с использованием FastMCP. В командной работе реализованы архитектура инструментальных интеграций, SSE-транспорт, развёртывание с FastAPI и Uvicorn и два специализированных инструмента:

| Инструмент | Назначение |
|---|---|
| `rag_search` | Поиск релевантных фрагментов и возврат результатов с метаданными без обязательной генерации ответа. |
| `rag_answer` | Использование retrieval и локальной LLM для формирования ответа на основании найденного контекста. |

Поисковая логика описана в [RAG & Hybrid Retrieval](04-rag-and-hybrid-retrieval.md). MCP обеспечивает доступ клиента к операциям, но сам по себе не определяет логику агентного планирования.

## Другие интеграционные сценарии

### Filesystem MCP

В рамках командной работы развёртывался Filesystem MCP Server на Node.js с подключением через llama-server MCP Proxy. Настраивались ограничения файлового доступа и разрешений инструментов. Не заявляются конкретные каталоги, правила доступа, параметры транспортного соединения или независимый аудит безопасности.

### Интеграция базы знаний

Совместно разработан MCP-сервер для доступа к базам знаний Open WebUI и выполнено подключение MCP-серверов к DeepSeek Harness. Эта интеграция не отождествляется с собственным FastMCP-сервером кодового поиска. Пользовательская среда описана в [LLM Research & AI Workspace](07-llm-research-and-ai-workspace.md).

## Развёртывание и проверка

Командная работа включала подготовку тестовых MCP-клиентов на Python, офлайн-развёртывание серверов и зависимостей, настройку транспорта и сквозное тестирование инструментальных взаимодействий.

## Личный вклад

**Самостоятельно:** разработка Python MCP-сервера на FastMCP.

**Совместно с коллегами:** архитектура MCP-интеграций, SSE, FastAPI/Uvicorn, реализация rag_search и rag_answer, тестовые Python-клиенты, MCP Proxy, Filesystem MCP, ограничения файлового доступа и разрешений инструментов, доступ к базам знаний Open WebUI, подключение DeepSeek Harness, офлайн-развёртывание и сквозное тестирование.

## Результат и ограничения

Получен практический опыт подключения локальных AI-компонентов к специализированным инструментам поиска и работы с данными. Интеграции разрабатывались и тестировались.

## Технологический стек

Model Context Protocol, Python, FastMCP, SSE, FastAPI, Uvicorn, Tool Calling, llama-server MCP Proxy, Filesystem MCP, Node.js, Open WebUI, DeepSeek Harness, Tool Permissions.
