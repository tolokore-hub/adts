# PIPELINE.md
AI Native Development Toolkit (ADTS v1)
Version: 1.0
1. Mục tiêu
Pipeline là trái tim của ADTS.

Mọi request từ Developer đến AI đều phải đi qua Pipeline.

Pipeline chịu trách nhiệm:

Chuẩn hóa Request
Thêm Context
Gọi AI Provider
Thu thập Metadata
Sinh Event
Cập nhật Cache
Trả Response cho Developer
Pipeline KHÔNG chứa Business Logic.

Pipeline chỉ điều phối.

2. Design Principles
Stateless
Provider Agnostic
Event Driven
Pipeline Pattern
Single Responsibility
Readable
Easy Testing
Mỗi Step chỉ làm đúng một việc.

3. Pipeline Overview
text

                               User
                                 │
                                 ▼
                           Command Handler
                                 │
                                 ▼
                           Context Loader
                                 │
                                 ▼
                          Prompt Compiler
                                 │
                                 ▼
                           AI Provider
                                 │
                                 ▼
                        Metadata Extractor
                                 │
                                 ▼
                           Event Writer
                                 │
                                 ▼
                           Cache Builder
                                 │
                                 ▼
                          Output Formatter
                                 │
                                 ▼
                               User
4. Pipeline Steps
Step 1 - Command Handler
Input

CLI Command

Ví dụ

adts ask

Responsibility

Parse command
Validate input
Tạo PipelineContext
Output

PipelineContext

Không gọi AI.

Không ghi File.

Step 2 - Context Loader
Input

PipelineContext

Responsibility

Đọc

Project Config

Current Task

Developer

Architecture Context

Coding Guideline

Prompt Template

Output

Context Object

Ví dụ

ProjectContext

TaskContext

DeveloperContext

ArchitectureContext

Step 3 - Prompt Compiler
Input

Developer Prompt

Loaded Context

Responsibility

Ghép Prompt thành Prompt hoàn chỉnh.

Prompt cuối gồm

System Prompt

Project Prompt

Architecture Prompt

Coding Guideline

Task Context

Developer Prompt

Output

Compiled Prompt

Developer không nhìn thấy Prompt này.

Step 4 - AI Provider
Input

Compiled Prompt

Responsibility

Forward Request

↓

AI Provider

↓

Receive Response

Không xử lý nội dung.

Không Parse Metadata.

Output

Raw AI Response

Step 5 - Metadata Extractor
Input

Raw AI Response

Responsibility

Tách

Code

Metadata

Ví dụ

AI Response

...

=====ADTS=====

{

...

}

=====END=====

↓

Metadata

Nếu không có Metadata

↓

Sinh Metadata mặc định.

Output

Metadata Object

Step 6 - Event Writer
Input

Metadata

Pipeline Context

Technical Info

Responsibility

Sinh Event

Event được lưu dưới dạng JSON.

Không ghi Report.

Không cập nhật Dashboard.

Output

event_xxx.json

Step 7 - Cache Builder
Input

Event

Responsibility

Update

overview.json

timeline.json

tasks.json

developers.json

Cache luôn được build Incremental.

Không đọc lại toàn bộ Event.

Step 8 - Output Formatter
Input

Raw Response

Responsibility

Loại bỏ Metadata Block.

Developer chỉ nhìn thấy

Code

Markdown

Text

Metadata không hiển thị.

Output

Console

5. Sequence Diagram
Developer

↓

adts ask

↓

Command Handler

↓

Context Loader

↓

Prompt Compiler

↓

AI Provider

↓

LLM

↓

Response

↓

Metadata Extractor

↓

Event Writer

↓

Cache Builder

↓

Output Formatter

↓

Developer

6. Pipeline Context
PipelineContext

Bao gồm

Project

Task

Developer

Provider

Model

Current Phase

Working Directory

Timestamp

Request ID

PipelineContext chỉ tồn tại trong một Request.

7. Event Lifecycle
Prompt

↓

Compiled Prompt

↓

Provider

↓

AI Response

↓

Metadata

↓

Event

↓

Cache

↓

Summary

↓

Report

Event chỉ sinh sau khi AI hoàn thành.

8. Retry
Nếu Provider Timeout

Retry

3 lần

Nếu vẫn lỗi

↓

Return Error

↓

Không sinh Event.

9. Error Handling
Prompt Compiler Error

↓

Stop Pipeline

Provider Error

↓

Retry

Metadata Parse Error

↓

Generate Default Metadata

Cache Error

↓

Log Warning

↓

Pipeline vẫn Success

Dashboard sẽ rebuild sau.

10. Provider Contract
Pipeline không biết

GPT

Claude

Gemini

Codex

OpenRouter

Pipeline chỉ gọi

AIProvider

Ví dụ

ask()

↓

AIResponse

Done.

11. Pipeline Data
Pipeline sử dụng

AIRequest

↓

AIResponse

↓

Metadata

↓

Event

↓

Cache

Không truyền JSON Raw giữa các Step.

Tất cả đều là Object.

12. Logging
Pipeline Log

DEBUG

INFO

WARNING

ERROR

Không lưu Prompt vào Log System.

Prompt chỉ lưu trong Event.

13. Performance
Target

Prompt Compile

< 50 ms

Metadata Parse

< 20 ms

Event Write

< 10 ms

Cache Update

< 30 ms

Pipeline Overhead

< 100 ms

14. Folder
pipeline/

base.py

handler.py

context.py

compiler.py

provider.py

extractor.py

writer.py

cache.py

formatter.py

15. Interface
PipelineStep

Python

class PipelineStep:

    def execute(
        self,
        context: PipelineContext
    ) -> PipelineContext:
        ...
Mọi Step implement Interface này.

16. Dependency Rule
Pipeline chỉ được gọi Step kế tiếp.

Không được Skip.

Không được gọi ngược.

Ví dụ

Prompt Compiler

Không được gọi

Cache Builder.

17. Extension Rule
Muốn thêm bước mới

Ví dụ

Security Scanner

↓

Insert

sau

Metadata Extractor

Không sửa Step khác.

18. Unit Test
Mỗi Step

Unit Test riêng.

Pipeline

Integration Test.

Coverage

=90%

19. MVP Scope
Có

✅ Context Loader

✅ Prompt Compiler

✅ AI Provider

✅ Metadata Extractor

✅ Event Writer

✅ Cache Builder

✅ Output Formatter

Không có

❌ Async Queue

❌ Parallel Pipeline

❌ Plugin System

❌ Middleware Chain

❌ Event Bus

20. Future (v2)
Multi Provider Routing
MCP Integration
Plugin Pipeline
Event Bus
Streaming Response
IDE Extension
AI Reflection
Prompt Optimization
PHỤ LỤC A - PIPELINE CONTEXT (RẤT QUAN TRỌNG)
Đây là phần tôi đề xuất bổ sung vì sẽ giúp dev tránh phải sửa kiến trúc sau này.

Thay vì truyền nhiều object rời rạc giữa các step, toàn bộ Pipeline chỉ truyền duy nhất một PipelineContext.

Ví dụ:

Python

class PipelineContext:
    request: AIRequest
    response: AIResponse | None

    project: ProjectContext
    task: TaskContext
    developer: DeveloperContext

    metadata: Metadata | None
    event: Event | None

    cache_updates: list[CacheUpdate]

    errors: list[PipelineError]

    state: PipelineState
Mỗi step chỉ được:

Đọc những gì cần.
Ghi vào đúng trường mình sở hữu.
Không sửa dữ liệu của step trước nếu không thật sự cần.
Ví dụ:

PromptCompiler chỉ cập nhật request.compiled_prompt.
MetadataExtractor chỉ cập nhật metadata.
EventWriter chỉ tạo event.
CacheBuilder chỉ sinh cache_updates.
Nhờ đó:

Unit test rất đơn giản.
Dễ debug vì chỉ cần dump PipelineContext.
Sau này nếu thêm bước như SecurityScanner hay CostTracker, chỉ cần bổ sung trường mới hoặc cập nhật state, không phải thay đổi toàn bộ pipeline.
 


