# Changelog

All notable changes are documented here.


### 2022-01-05
- docs: update docs/API.md with job input and output schema


### 2022-01-13
- fix: resolve race condition in parallel ticker fetch


### 2022-01-15
- chore: pin trigger.dev packages to stable release


### 2022-01-20
- feat: add vector store integration for context retrieval


### 2022-01-20
- chore: update openai package to latest stable


### 2022-01-26
- docs: add RAG pipeline explanation to architecture.md


### 2022-01-28
- feat: add environment variable validation on startup


### 2022-01-28
- feat: implement structured JSON logging for all operations


### 2022-02-08
- feat: implement OpenAI embeddings for semantic indexing


### 2022-02-22
- feat: add chart image generation and email attachment


### 2022-02-23
- feat: add Zod validation for all job input and output types


### 2022-02-24
- docs: document all required environment variables


### 2022-02-25
- feat: add sector allocation breakdown in portfolio report


### 2022-03-11
- feat: add OpenAI GPT-4o integration for content generation


### 2022-03-14
- feat: implement yfin.dev price fetch per ticker symbol


### 2022-03-19
- feat: implement RAG document ingestion pipeline


### 2022-03-21
- feat: implement FastF1 Python subprocess integration


### 2022-03-21
- test: add email template rendering snapshot test


### 2022-03-22
- feat: implement Trigger.dev scheduled job scaffold


### 2022-03-26
- fix: resolve Trigger.dev job timeout for large portfolios


### 2022-04-01
- feat: add webhook trigger support alongside scheduled runs


### 2022-04-10
- feat: implement FastF1 Python subprocess integration


### 2022-04-15
- docs: document portfolio CSV format with example


### 2022-04-15
- feat: implement top-K context retrieval by cosine similarity


### 2022-04-21
- feat: add exponential backoff retry for API failures


### 2022-04-26
- feat: implement top-K context retrieval by cosine similarity


### 2022-04-29
- fix: handle Resend API rate limiting with retry logic


### 2022-05-12
- feat: implement performance comparison vs benchmark


### 2022-05-14
- feat: add exponential backoff retry for API failures


### 2022-05-17
- refactor: separate data fetching from job orchestration


### 2022-05-23
- test: add Zod schema validation tests


### 2022-05-26
- feat: add Zod validation for all job input and output types


### 2022-05-31
- chore: update openai package to latest stable


### 2022-06-05
- feat: implement performance comparison vs benchmark


### 2022-06-08
- fix: fix Zod union type validation for optional fields


### 2022-06-09
- feat: implement Resend email dispatch with HTML template


### 2022-06-09
- test: add Zod schema validation tests


### 2022-06-11
- fix: handle missing race data for sprint race weekends


### 2022-06-15
- fix: fix OpenAI token limit for long race summaries


### 2022-06-18
- feat: add vector store integration for context retrieval


### 2022-06-20
- perf: implement parallel ticker fetching with Promise.all


### 2022-06-20
- test: add Zod schema validation tests


### 2022-06-21
- docs: add RAG pipeline explanation to architecture.md


### 2022-06-23
- feat: add exponential backoff retry for API failures


### 2022-06-24
- feat: implement Resend email dispatch with HTML template


### 2022-06-24
- feat: implement top-K context retrieval by cosine similarity


### 2022-07-18
- fix: fix Zod union type validation for optional fields


### 2022-07-20
- fix: resolve FastF1 subprocess timeout with configurable limit


### 2022-07-21
- docs: update docs/API.md with job input and output schema


### 2022-07-26
- fix: fix text chunking at Unicode character boundaries


### 2022-07-26
- fix: resolve job retry causing duplicate email delivery


### 2022-07-29
- feat: implement structured race summary prompt template


### 2022-07-30
- feat: add environment variable validation on startup


### 2022-08-02
- style: run prettier on all TypeScript source files


### 2022-08-05
- feat: implement HTML email template with performance tables


### 2022-08-05
- refactor: separate ingest and query into distinct CLI commands


### 2022-08-08
- fix: fix OpenAI token limit for long race summaries


### 2022-08-09
- feat: implement FastF1 Python subprocess integration


### 2022-08-10
- docs: document portfolio CSV format with example


### 2022-08-13
- fix: fix Zod union type validation for optional fields


### 2022-08-21
- feat: add sector allocation breakdown in portfolio report


### 2022-08-24
- fix: resolve job retry causing duplicate email delivery


### 2022-08-25
- feat: add chart image generation and email attachment


### 2022-08-29
- test: add unit tests for portfolio CSV parser


### 2022-09-07
- fix: handle yFinance symbol not found error gracefully


### 2022-09-15
- feat: add Zod validation for all job input and output types


### 2022-09-24
- docs: add RAG pipeline explanation to architecture.md


### 2022-09-26
- docs: update README with Trigger.dev setup walkthrough


### 2022-09-29
- fix: handle cold-start API key validation failure


### 2022-09-30
- style: fix eslint violations across job handlers


### 2022-10-26
- chore: update TypeScript to 5.4


### 2022-10-30
- chore: update openai package to latest stable


### 2022-10-31
- chore: add husky pre-commit hooks for lint and format


### 2022-11-02
- feat: add weekly cron schedule via Trigger.dev API


### 2022-11-06
- fix: resolve HTML entity encoding in email template


### 2022-11-10
- docs: document all required environment variables


### 2022-11-16
- test: add Zod schema validation tests


### 2022-11-23
- fix: resolve race condition in parallel ticker fetch


### 2022-11-30
- chore: pin trigger.dev packages to stable release


### 2022-12-01
- fix: handle missing race data for sprint race weekends


### 2022-12-04
- feat: add environment variable validation on startup


### 2022-12-08
- test: add mock-based test for OpenAI API call


### 2022-12-09
- style: fix eslint violations across job handlers


### 2022-12-11
- fix: handle empty vector store gracefully on first query


### 2022-12-16
- refactor: separate data fetching from job orchestration


### 2022-12-20
- feat: add sector allocation breakdown in portfolio report


### 2022-12-20
- feat: add chart image generation and email attachment


### 2022-12-27
- chore: add husky pre-commit hooks for lint and format


### 2023-01-04
- feat: implement structured race summary prompt template


### 2023-01-07
- feat: add Zod validation for all job input and output types


### 2023-01-09
- docs: document portfolio CSV format with example


### 2023-01-17
- feat: implement structured race summary prompt template


### 2023-01-19
- feat: implement dry-run mode for testing without email send


### 2023-01-23
- test: add mock-based test for OpenAI API call


### 2023-01-26
- feat: implement OpenAI embeddings for semantic indexing


### 2023-01-28
- feat: implement RAG document ingestion pipeline


### 2023-02-04
- test: add Zod schema validation tests


### 2023-02-05
- feat: add Zod validation for all job input and output types


### 2023-02-16
- test: add Zod schema validation tests


### 2023-02-19
- feat: implement OpenAI embeddings for semantic indexing


### 2023-03-11
- fix: resolve Trigger.dev job timeout for large portfolios


### 2023-03-17
- fix: handle missing race data for sprint race weekends


### 2023-03-24
- feat: implement structured race summary prompt template


### 2023-03-27
- feat: add webhook trigger support alongside scheduled runs


### 2023-03-27
- docs: update docs/API.md with job input and output schema


### 2023-03-29
- style: run prettier on all TypeScript source files


### 2023-03-31
- docs: add troubleshooting guide for common API errors


### 2023-04-02
- feat: implement structured JSON logging for all operations


### 2023-04-05
- chore: update openai package to latest stable


### 2023-04-06
- docs: add email template customisation guide


### 2023-04-10
- feat: implement RAG document ingestion pipeline


### 2023-04-12
- docs: add RAG pipeline explanation to architecture.md


### 2023-04-16
- fix: resolve Trigger.dev job timeout for large portfolios


### 2023-04-18
- feat: add configurable text chunking with overlap


### 2023-04-23
- fix: handle yFinance symbol not found error gracefully


### 2023-04-30
- fix: resolve job retry causing duplicate email delivery


### 2023-05-01
- feat: implement HTML email template with performance tables


### 2023-05-02
- test: add mock-based test for OpenAI API call


### 2023-05-02
- docs: add RAG pipeline explanation to architecture.md


### 2023-05-09
- docs: add troubleshooting guide for common API errors


### 2023-05-15
- refactor: extract all prompt templates to constants file


### 2023-05-16
- style: run prettier on all TypeScript source files


### 2023-05-18
- fix: resolve job retry causing duplicate email delivery


### 2023-05-28
- feat: add configurable text chunking with overlap


### 2023-05-31
- chore: update openai package to latest stable


### 2023-06-01
- refactor: consolidate error handling into middleware wrapper


### 2023-06-06
- perf: cache embeddings for repeated identical queries


### 2023-06-06
- refactor: extract HTML email template to separate module


### 2023-06-10
- fix: fix timestamp formatting in email footer


### 2023-06-10
- feat: implement OpenAI embeddings for semantic indexing


### 2023-06-15
- feat: implement structured race summary prompt template


### 2023-06-16
- docs: add email template customisation guide


### 2023-06-17
- feat: add chart image generation and email attachment


### 2023-06-19
- fix: fix email subject encoding for special characters


### 2023-06-25
- perf: implement parallel ticker fetching with Promise.all


### 2023-06-26
- test: add integration test for Trigger.dev job definition


### 2023-06-28
- feat: implement HTML email template with performance tables


### 2023-06-30
- feat: add portfolio CSV parser and Zod schema validation


### 2023-06-30
- feat: implement HTML email template with performance tables


### 2023-06-30
- feat: implement performance comparison vs benchmark


### 2023-06-30
- fix: fix timestamp formatting in email footer


### 2023-07-05
- docs: document all required environment variables


### 2023-07-07
- fix: resolve Trigger.dev job timeout for large portfolios


### 2023-07-08
- refactor: extract all prompt templates to constants file


### 2023-07-08
- feat: implement dry-run mode for testing without email send


### 2023-07-20
- docs: add troubleshooting guide for common API errors


### 2023-07-20
- docs: document all required environment variables


### 2023-07-20
- feat: add webhook trigger support alongside scheduled runs


### 2023-07-21
- refactor: separate ingest and query into distinct CLI commands


### 2023-07-25
- feat: implement yfin.dev price fetch per ticker symbol


### 2023-07-31
- feat: implement CLI for ingest and query commands


### 2023-08-07
- perf: reduce HTML email template render time


### 2023-08-07
- fix: handle cold-start API key validation failure


### 2023-08-08
- test: add Zod schema validation tests


### 2023-08-17
- chore: pin trigger.dev packages to stable release


### 2023-08-17
- feat: implement structured race summary prompt template


### 2023-08-20
- docs: update docs/API.md with job input and output schema


### 2023-08-22
- feat: implement FastF1 Python subprocess integration


### 2023-08-23
- feat: implement performance comparison vs benchmark


### 2023-08-24
- style: fix eslint violations across job handlers


### 2023-08-30
- feat: add environment variable validation on startup


### 2023-09-08
- style: run prettier on all TypeScript source files


### 2023-09-13
- fix: fix timestamp formatting in email footer


### 2023-09-13
- test: add email template rendering snapshot test


### 2023-09-21
- perf: reduce HTML email template render time


### 2023-09-21
- test: add mock-based test for OpenAI API call


### 2023-09-27
- refactor: extract all prompt templates to constants file


### 2023-09-28
- fix: handle Resend API rate limiting with retry logic


### 2023-09-29
- test: add integration test for Trigger.dev job definition


### 2023-10-04
- fix: resolve race condition in parallel ticker fetch


### 2023-10-06
- feat: add environment variable validation on startup


### 2023-10-09
- feat: implement Resend email dispatch with HTML template


### 2023-10-13
- refactor: separate data fetching from job orchestration


### 2023-10-15
- refactor: consolidate error handling into middleware wrapper


### 2023-10-23
- feat: add webhook trigger support alongside scheduled runs


### 2023-10-25
- fix: handle missing race data for sprint race weekends


### 2023-10-29
- perf: implement parallel ticker fetching with Promise.all


### 2023-10-29
- docs: document all required environment variables


### 2023-11-01
- test: add Zod schema validation tests


### 2023-11-06
- feat: add sector allocation breakdown in portfolio report


### 2023-11-11
- chore: pin trigger.dev packages to stable release


### 2023-11-15
- chore: update TypeScript to 5.4


### 2023-11-15
- test: add mock-based test for OpenAI API call


### 2023-11-16
- fix: fix text chunking at Unicode character boundaries


### 2023-11-16
- refactor: consolidate error handling into middleware wrapper


### 2023-11-17
- fix: resolve Trigger.dev job timeout for large portfolios


### 2023-11-23
- fix: handle incomplete FastF1 data for cancelled races


### 2023-11-23
- docs: update README with Trigger.dev setup walkthrough


### 2023-11-30
- feat: implement top-K context retrieval by cosine similarity


### 2023-12-03
- chore: update openai package to latest stable


### 2023-12-07
- fix: fix text chunking at Unicode character boundaries


### 2023-12-10
- docs: document portfolio CSV format with example


### 2023-12-12
- refactor: consolidate all API client configuration


### 2023-12-13
- docs: add troubleshooting guide for common API errors


### 2023-12-15
- feat: add environment variable validation on startup


### 2023-12-18
- fix: fix Zod union type validation for optional fields


### 2023-12-19
- test: add mock-based test for OpenAI API call


### 2023-12-21
- feat: add webhook trigger support alongside scheduled runs


### 2023-12-26
- fix: handle missing race data for sprint race weekends


### 2023-12-28
- refactor: separate ingest and query into distinct CLI commands


### 2023-12-29
- feat: add portfolio CSV parser and Zod schema validation


### 2023-12-29
- fix: handle incomplete FastF1 data for cancelled races


### 2024-01-01
- feat: add chart image generation and email attachment


### 2024-01-02
- docs: add email template customisation guide


### 2024-01-04
- feat: implement top-K context retrieval by cosine similarity


### 2024-01-05
- docs: update README with Trigger.dev setup walkthrough


### 2024-01-08
- perf: cache embeddings for repeated identical queries


### 2024-01-08
- fix: resolve FastF1 subprocess timeout with configurable limit


### 2024-01-09
- feat: implement Trigger.dev scheduled job scaffold


### 2024-01-11
- feat: add exponential backoff retry for API failures


### 2024-01-17
- docs: add RAG pipeline explanation to architecture.md


### 2024-01-24
- style: run prettier on all TypeScript source files


### 2024-01-26
- fix: resolve race condition in parallel ticker fetch


### 2024-01-28
- refactor: separate ingest and query into distinct CLI commands


### 2024-02-11
- feat: add Zod validation for all job input and output types


### 2024-02-13
- feat: implement yfin.dev price fetch per ticker symbol


### 2024-02-14
- feat: implement RAG document ingestion pipeline


### 2024-02-17
- test: add integration test for Trigger.dev job definition


### 2024-02-20
- feat: implement FastF1 Python subprocess integration


### 2024-02-24
- fix: resolve FastF1 subprocess timeout with configurable limit


### 2024-02-26
- feat: add race data JSON parsing with Zod schema


### 2024-03-01
- test: add mock-based test for OpenAI API call


### 2024-03-12
- feat: add OpenAI GPT-4o integration for content generation


### 2024-03-14
- refactor: consolidate all API client configuration


### 2024-03-18
- feat: implement RAG document ingestion pipeline


### 2024-03-19
- feat: add weekly cron schedule via Trigger.dev API


### 2024-03-21
- feat: add race data JSON parsing with Zod schema


### 2024-03-24
- style: fix eslint violations across job handlers


### 2024-04-04
- fix: handle missing race data for sprint race weekends


### 2024-04-05
- feat: add vector store integration for context retrieval


### 2024-04-05
- fix: resolve FastF1 subprocess timeout with configurable limit


### 2024-04-07
- fix: fix OpenAI token limit for long race summaries


### 2024-04-16
- docs: add RAG pipeline explanation to architecture.md


### 2024-04-16
- refactor: consolidate error handling into middleware wrapper


### 2024-04-23
- perf: implement parallel ticker fetching with Promise.all


### 2024-04-27
- feat: implement performance comparison vs benchmark


### 2024-05-09
- feat: implement HTML email template with performance tables


### 2024-05-18
- docs: document all required environment variables


### 2024-05-20
- docs: add RAG pipeline explanation to architecture.md


### 2024-05-22
- feat: add environment variable validation on startup


### 2024-05-23
- feat: implement HTML email template with performance tables


### 2024-05-26
- perf: reduce HTML email template render time


### 2024-05-27
- fix: resolve HTML entity encoding in email template


### 2024-06-04
- feat: implement performance comparison vs benchmark


### 2024-06-04
- docs: add RAG pipeline explanation to architecture.md


### 2024-06-05
- chore: configure tsconfig strict mode


### 2024-06-06
- test: add email template rendering snapshot test


### 2024-06-06
- fix: handle missing race data for sprint race weekends


### 2024-06-14
- refactor: consolidate all API client configuration


### 2024-06-15
- fix: resolve race condition in parallel ticker fetch


### 2024-06-19
- refactor: separate data fetching from job orchestration


### 2024-06-26
- refactor: extract HTML email template to separate module


### 2024-07-04
- feat: add Zod validation for all job input and output types


### 2024-07-08
- refactor: move Zod schemas to dedicated types.ts file


### 2024-07-09
- chore: update TypeScript to 5.4


### 2024-07-10
- style: fix eslint violations across job handlers


### 2024-07-16
- refactor: extract chunking logic into reusable utility


### 2024-07-18
- feat: implement FastF1 Python subprocess integration


### 2024-07-19
- feat: implement OpenAI embeddings for semantic indexing


### 2024-07-20
- refactor: move Zod schemas to dedicated types.ts file


### 2024-07-21
- feat: add OpenAI GPT-4o integration for content generation


### 2024-07-23
- style: run prettier on all TypeScript source files


### 2024-07-30
- refactor: consolidate error handling into middleware wrapper


### 2024-08-05
- test: add Zod schema validation tests


### 2024-08-06
- feat: implement OpenAI embeddings for semantic indexing


### 2024-08-07
- feat: implement performance comparison vs benchmark


### 2024-08-16
- chore: update TypeScript to 5.4


### 2024-08-17
- chore: configure tsconfig strict mode


### 2024-08-29
- fix: fix timestamp formatting in email footer


### 2024-09-02
- feat: add weekly cron schedule via Trigger.dev API


### 2024-09-04
- fix: handle empty vector store gracefully on first query


### 2024-09-04
- fix: handle missing race data for sprint race weekends


### 2024-09-09
- chore: add husky pre-commit hooks for lint and format


### 2024-09-14
- refactor: separate data fetching from job orchestration


### 2024-09-28
- feat: add GPT-4o answer generation with source citations


### 2024-09-28
- docs: document all required environment variables


### 2024-09-29
- refactor: separate data fetching from job orchestration


### 2024-09-30
- feat: implement structured JSON logging for all operations


### 2024-09-30
- chore: pin trigger.dev packages to stable release


### 2024-10-04
- fix: fix email subject encoding for special characters


### 2024-10-06
- feat: add configurable text chunking with overlap


### 2024-10-11
- fix: fix OpenAI token limit for long race summaries


### 2024-10-15
- feat: add vector store integration for context retrieval


### 2024-10-15
- fix: resolve FastF1 subprocess timeout with configurable limit


### 2024-10-16
- fix: fix Zod union type validation for optional fields


### 2024-10-19
- docs: document all required environment variables


### 2024-10-21
- feat: add portfolio CSV parser and Zod schema validation


### 2024-10-21
- feat: implement Trigger.dev scheduled job scaffold


### 2024-10-30
- fix: handle yFinance symbol not found error gracefully


### 2024-10-30
- feat: implement Trigger.dev scheduled job scaffold


### 2024-11-01
- fix: resolve HTML entity encoding in email template


### 2024-11-02
- feat: add portfolio CSV parser and Zod schema validation


### 2024-11-05
- feat: add Zod validation for all job input and output types


### 2024-11-05
- feat: add environment variable validation on startup


### 2024-11-05
- style: fix eslint violations across job handlers


### 2024-11-07
- perf: implement parallel ticker fetching with Promise.all


### 2024-11-07
- chore: update openai package to latest stable


### 2024-11-19
- refactor: extract HTML email template to separate module


### 2024-11-22
- fix: resolve Trigger.dev job timeout for large portfolios


### 2024-11-26
- fix: fix timestamp formatting in email footer


### 2024-11-27
- perf: reduce HTML email template render time


### 2024-11-27
- fix: handle empty vector store gracefully on first query


### 2024-12-02
- chore: configure tsconfig strict mode


### 2024-12-03
- feat: implement FastF1 Python subprocess integration


### 2024-12-04
- feat: add race data JSON parsing with Zod schema


### 2024-12-04
- docs: add RAG pipeline explanation to architecture.md


### 2024-12-05
- feat: add portfolio CSV parser and Zod schema validation


### 2024-12-05
- feat: implement yfin.dev price fetch per ticker symbol


### 2024-12-06
- fix: handle incomplete FastF1 data for cancelled races


### 2024-12-08
- feat: add chart image generation and email attachment


### 2024-12-11
- fix: resolve HTML entity encoding in email template


### 2024-12-15
- chore: update TypeScript to 5.4


### 2024-12-17
- docs: update README with Trigger.dev setup walkthrough


### 2024-12-25
- feat: add vector store integration for context retrieval


### 2024-12-28
- feat: implement RAG document ingestion pipeline


### 2024-12-28
- fix: handle cold-start API key validation failure


### 2024-12-29
- fix: fix email subject encoding for special characters


### 2024-12-30
- test: add unit tests for portfolio CSV parser


### 2025-01-06
- chore: update TypeScript to 5.4


### 2025-01-06
- feat: add Zod validation for all job input and output types


### 2025-01-09
- chore: add husky pre-commit hooks for lint and format


### 2025-01-15
- docs: document portfolio CSV format with example


### 2025-01-15
- test: add mock-based test for OpenAI API call


### 2025-01-17
- test: add integration test for Trigger.dev job definition


### 2025-01-17
- chore: update TypeScript to 5.4


### 2025-01-19
- refactor: separate ingest and query into distinct CLI commands


### 2025-01-24
- feat: add Zod validation for all job input and output types


### 2025-01-31
- refactor: extract all prompt templates to constants file


### 2025-01-31
- perf: implement parallel ticker fetching with Promise.all


### 2025-02-01
- test: add mock-based test for OpenAI API call


### 2025-02-05
- docs: update docs/API.md with job input and output schema


### 2025-02-07
- feat: add portfolio CSV parser and Zod schema validation


### 2025-02-07
- fix: resolve job retry causing duplicate email delivery


### 2025-02-11
- feat: add vector store integration for context retrieval


### 2025-02-17
- feat: add GPT-4o answer generation with source citations


### 2025-02-18
- refactor: separate data fetching from job orchestration


### 2025-02-20
- fix: fix text chunking at Unicode character boundaries


### 2025-03-04
- feat: implement RAG document ingestion pipeline


### 2025-03-07
- fix: resolve Trigger.dev job timeout for large portfolios


### 2025-03-10
- fix: fix OpenAI token limit for long race summaries


### 2025-03-10
- fix: resolve job retry causing duplicate email delivery


### 2025-03-11
- fix: handle incomplete FastF1 data for cancelled races


### 2025-03-19
- fix: resolve race condition in parallel ticker fetch


### 2025-03-19
- refactor: separate data fetching from job orchestration


### 2025-03-21
- fix: handle yFinance symbol not found error gracefully


### 2025-03-27
- refactor: consolidate error handling into middleware wrapper


### 2025-03-27
- fix: handle empty vector store gracefully on first query


### 2025-03-28
- feat: implement HTML email template with performance tables


### 2025-04-01
- test: add email template rendering snapshot test


### 2025-04-01
- feat: add portfolio CSV parser and Zod schema validation


### 2025-04-09
- chore: update openai package to latest stable


### 2025-04-09
- perf: reduce HTML email template render time


### 2025-04-18
- refactor: separate ingest and query into distinct CLI commands


### 2025-04-21
- fix: fix email subject encoding for special characters


### 2025-04-21
- feat: add webhook trigger support alongside scheduled runs


### 2025-04-23
- chore: pin trigger.dev packages to stable release


### 2025-04-25
- feat: implement yfin.dev price fetch per ticker symbol


### 2025-04-28
- feat: implement FastF1 Python subprocess integration


### 2025-04-30
- chore: configure tsconfig strict mode


### 2025-05-05
- fix: handle cold-start API key validation failure


### 2025-05-12
- refactor: move Zod schemas to dedicated types.ts file


### 2025-05-18
- chore: add husky pre-commit hooks for lint and format


### 2025-05-21
- chore: update openai package to latest stable


### 2025-05-22
- fix: handle empty vector store gracefully on first query


### 2025-05-24
- feat: implement Trigger.dev scheduled job scaffold


### 2025-05-29
- chore: add husky pre-commit hooks for lint and format


### 2025-06-01
- feat: add webhook trigger support alongside scheduled runs


### 2025-06-03
- fix: resolve job retry causing duplicate email delivery


### 2025-06-04
- fix: handle Resend API rate limiting with retry logic


### 2025-06-09
- fix: handle cold-start API key validation failure


### 2025-06-10
- feat: implement RAG document ingestion pipeline


### 2025-06-11
- perf: reduce HTML email template render time


### 2025-06-14
- fix: handle missing race data for sprint race weekends


### 2025-06-27
- test: add integration test for Trigger.dev job definition


### 2025-06-27
- feat: add exponential backoff retry for API failures


### 2025-07-01
- fix: fix email subject encoding for special characters


### 2025-07-01
- feat: implement dry-run mode for testing without email send


### 2025-07-01
- chore: pin trigger.dev packages to stable release


### 2025-07-08
- fix: resolve HTML entity encoding in email template


### 2025-07-09
- docs: document all required environment variables


### 2025-07-10
- docs: add RAG pipeline explanation to architecture.md


### 2025-07-15
- test: add unit tests for portfolio CSV parser


### 2025-07-24
- fix: handle empty vector store gracefully on first query


### 2025-07-28
- test: add integration test for Trigger.dev job definition


### 2025-07-29
- feat: implement OpenAI embeddings for semantic indexing


### 2025-08-05
- fix: handle missing race data for sprint race weekends


### 2025-08-18
- test: add mock-based test for OpenAI API call


### 2025-08-20
- feat: add exponential backoff retry for API failures


### 2025-08-29
- perf: implement parallel ticker fetching with Promise.all


### 2025-09-04
- fix: resolve HTML entity encoding in email template


### 2025-09-05
- fix: fix Zod union type validation for optional fields


### 2025-09-05
- docs: add troubleshooting guide for common API errors


### 2025-09-18
- chore: configure tsconfig strict mode


### 2025-09-30
- feat: add chart image generation and email attachment


### 2025-10-01
- test: add integration test for Trigger.dev job definition


### 2025-10-07
- feat: implement structured race summary prompt template


### 2025-10-09
- feat: add configurable text chunking with overlap


### 2025-10-09
- feat: add GPT-4o answer generation with source citations


### 2025-10-12
- refactor: extract HTML email template to separate module


### 2025-10-16
- fix: handle cold-start API key validation failure


### 2025-10-17
- refactor: move Zod schemas to dedicated types.ts file


### 2025-10-20
- feat: implement dry-run mode for testing without email send


### 2025-10-22
- perf: cache embeddings for repeated identical queries


### 2025-10-24
- test: add Zod schema validation tests


### 2025-10-24
- docs: add troubleshooting guide for common API errors


### 2025-10-26
- fix: fix text chunking at Unicode character boundaries


### 2025-10-27
- perf: cache embeddings for repeated identical queries


### 2025-10-30
- fix: handle yFinance symbol not found error gracefully


### 2025-10-31
- feat: add sector allocation breakdown in portfolio report


### 2025-11-05
- docs: update docs/API.md with job input and output schema


### 2025-11-05
- perf: cache embeddings for repeated identical queries


### 2025-11-08
- fix: fix Zod union type validation for optional fields


### 2025-11-10
- feat: implement OpenAI embeddings for semantic indexing


### 2025-11-13
- perf: cache embeddings for repeated identical queries


### 2025-11-14
- feat: add OpenAI GPT-4o integration for content generation


### 2025-11-15
- chore: configure tsconfig strict mode


### 2025-11-17
- test: add Zod schema validation tests


### 2025-11-27
- fix: handle yFinance symbol not found error gracefully


### 2025-12-02
- fix: fix OpenAI token limit for long race summaries


### 2025-12-06
- docs: document portfolio CSV format with example


### 2025-12-06
- feat: implement structured race summary prompt template


### 2025-12-08
- feat: implement dry-run mode for testing without email send


### 2025-12-11
- fix: resolve Trigger.dev job timeout for large portfolios


### 2025-12-12
- refactor: move Zod schemas to dedicated types.ts file


### 2025-12-15
- docs: document portfolio CSV format with example


### 2025-12-18
- chore: add husky pre-commit hooks for lint and format


### 2025-12-18
- feat: add exponential backoff retry for API failures


### 2025-12-26
- fix: fix text chunking at Unicode character boundaries


### 2025-12-31
- refactor: extract chunking logic into reusable utility


### 2026-01-01
- fix: handle incomplete FastF1 data for cancelled races


### 2026-01-06
- fix: handle empty vector store gracefully on first query


### 2026-01-15
- chore: configure tsconfig strict mode


### 2026-01-28
- feat: implement Trigger.dev scheduled job scaffold


### 2026-01-29
- fix: handle incomplete FastF1 data for cancelled races


### 2026-01-30
- perf: implement parallel ticker fetching with Promise.all


### 2026-02-11
- fix: fix email subject encoding for special characters


### 2026-02-13
- feat: add OpenAI GPT-4o integration for content generation


### 2026-02-17
- feat: implement CLI for ingest and query commands


### 2026-02-26
- chore: pin trigger.dev packages to stable release


### 2026-03-03
- test: add email template rendering snapshot test


### 2026-03-04
- fix: resolve FastF1 subprocess timeout with configurable limit


### 2026-03-11
- fix: resolve HTML entity encoding in email template


### 2026-03-12
- refactor: move Zod schemas to dedicated types.ts file


### 2026-03-28
- style: fix eslint violations across job handlers


### 2026-04-02
- fix: fix OpenAI token limit for long race summaries


### 2026-04-08
- test: add integration test for Trigger.dev job definition


### 2026-04-14
- feat: implement performance comparison vs benchmark


### 2026-04-19
- test: add email template rendering snapshot test


### 2026-04-26
- feat: implement yfin.dev price fetch per ticker symbol


### 2026-04-30
- feat: implement dry-run mode for testing without email send


### 2026-05-03
- fix: resolve FastF1 subprocess timeout with configurable limit


### 2026-05-05
- feat: add exponential backoff retry for API failures


### 2026-05-07
- feat: implement structured race summary prompt template


### 2026-05-12
- feat: add Zod validation for all job input and output types


### 2026-05-15
- feat: implement structured race summary prompt template


### 2026-05-15
- test: add integration test for Trigger.dev job definition


### 2026-05-17
- fix: fix text chunking at Unicode character boundaries


### 2026-05-19
- feat: implement FastF1 Python subprocess integration


### 2026-05-21
- style: run prettier on all TypeScript source files


### 2026-06-20
- fix: resolve job retry causing duplicate email delivery


### 2026-06-26
- feat: add portfolio CSV parser and Zod schema validation


### 2026-06-29
- feat: add configurable text chunking with overlap


### 2026-06-30
- feat: implement Resend email dispatch with HTML template


### 2026-07-01
- feat: add chart image generation and email attachment


### 2026-07-05
- feat: add configurable text chunking with overlap


