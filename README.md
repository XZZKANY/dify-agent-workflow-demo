\# Dify Agent Workflow Demo



本项目是一个基于 Dify 搭建的实验型 AI Agent 工作流原型，主要用于验证复杂任务中的任务拆解、RAG 知识检索、内容生成、结果审核和失败重试流程。



\## 项目背景



复杂任务通常需要人工完成需求拆解、资料检索、内容生成和结果检查。为降低这类重复性工作的成本，我基于 Dify 搭建了一个多步骤 Agent Workflow Demo。



\## 技术栈



\- Dify

\- Docker Compose

\- RAG / Knowledge Base

\- Workflow

\- LLM Agent

\- PostgreSQL

\- Redis

\- Weaviate

\- Nginx



\## 核心功能



1\. 任务自动拆解  

&#x20;  用户输入复杂目标后，Planner Agent 将任务拆分为多个可执行步骤。



2\. RAG 知识库检索  

&#x20;  系统根据任务需求检索本地知识库内容，增强回答准确性。



3\. 内容生成  

&#x20;  Executor Agent 根据任务目标和检索结果生成代码、文档总结或结构化答案。



4\. 结果审核  

&#x20;  Reviewer Agent 检查输出是否完整、准确，是否符合用户需求。



5\. 失败重试  

&#x20;  如果结果不符合要求，系统会重新规划任务或补充检索资料。



\## 本地部署说明



本项目基于 Dify 本地部署环境进行实践。



```bash

cd dify/docker

docker compose up -d

docker compose ps

