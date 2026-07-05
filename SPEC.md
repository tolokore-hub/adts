# SPEC.md
=================================================================
 ADTS v1 SPEC
 AI Native Development Toolkit
 Version: 1.0
1. Mục tiêu
ADTS (AI Native Development Toolkit) là một Developer Tool mã nguồn mở giúp các nhóm phát triển phần mềm AI-Native tự động ghi nhận toàn bộ quá trình cộng tác với AI và sinh ra AI Collaboration Log theo đúng yêu cầu của Hackathon.
ADTS KHÔNG phải là:
IDE
AI Agent
Chatbot
Project Management Tool
ADTS chỉ giải quyết một bài toán duy nhất:
"Tự động hóa việc ghi nhận, tổng hợp và trực quan hóa quá trình cộng tác với AI."
Developer không phải ghi log.
Developer chỉ tập trung làm việc.
=================================================================
2. Design Principles
1. AI Collaboration Log phải được sinh tự động.
2. Developer không copy/paste log.
3. Mọi interaction với AI đều sinh Event.
4. Event là nguồn dữ liệu duy nhất (Single Source of Truth).
5. Dashboard chỉ đọc dữ liệu.
6. Không dùng Database.
7. Không phụ thuộc LLM cụ thể.
8. Provider có thể thay đổi mà không ảnh hưởng Core.
9. Toàn bộ dữ liệu lưu dưới dạng File.
10.         Có thể chạy offline sau khi đã có Event.
=================================================================
3. Kiến trúc tổng thể
Developer
 │
 IDE / CLI
 │
 ▼
 ADTS Client
 │
 ▼
 Prompt Compiler
 │
 ▼
 AI Provider Adapter
 (OpenAI / Claude / Gemini / Codex / OpenRouter / ...)
 │
 ▼
 AI Response
 │
 ▼
 Metadata Extractor
 │
 ▼
 Event Pipeline
 │
 ├── Event Store
 ├── Cache Builder
 ├── Git Mapper
 └── Report Generator
=================================================================
4. Core Architecture
ADTS được thiết kế theo Pipeline Architecture.
Pipeline gồm:
Command Handler
↓
Context Loader
↓
Prompt Compiler
↓
AI Adapter
↓
Metadata Extractor
↓
Event Writer
↓
Cache Builder
↓
Output Formatter
Mỗi Step chỉ làm đúng một nhiệm vụ.
=================================================================
5. AI Provider
Core không phụ thuộc bất kỳ LLM nào.
Định nghĩa Interface:
AIProvider
Mọi Provider đều implement Interface này.
Ví dụ:
OpenAIProvider
ClaudeProvider
GeminiProvider
OpenRouterProvider
CodexProvider
CustomProvider
Developer có thể đổi Provider chỉ bằng config.
=================================================================
6. Tech Stack
CLI
Python 3.12
Typer
Rich
Pydantic
PyYAML
GitPython
httpx
Dashboard
React
Vite
TypeScript
TailwindCSS
shadcn/ui
Recharts
Storage
JSON
Markdown
YAML
Không dùng Database.
=================================================================
7. Repository Structure
adts/
text
cli/
 
core/
 
pipeline/
 
providers/
 
prompt/
 
logger/
 
cache/
 
git/
 
reports/
 
schemas/
 
templates/
dashboard/
shared/
docs/
examples/
tests/
=================================================================
8. Project Structure sau khi init
.adts/
config.yaml
events/
tasks/
cache/
reports/
prompts/
=================================================================
9. Config
config.yaml
project:
name:
team:
language:
provider:
model:
prompt:
system:
architecture:
coding:
logging:
auto_summary:
git_hook:
=================================================================
10. Commands
adts init
Khởi tạo Project.

adts task use TASK_ID
Set Current Task.

adts ask
Workflow:
Load Context
↓
Compile Prompt
↓
Call AI
↓
Extract Metadata
↓
Write Event
↓
Update Cache
↓
Return Response

adts summarize task
Sinh Task Summary.

adts report
Sinh AI Collaboration Log.

adts dashboard
Mở Dashboard.
=================================================================
11. Prompt Compiler
Developer chỉ nhập Prompt nghiệp vụ.
Prompt Compiler tự động ghép:
System Prompt
Project Context
Architecture Context
Coding Guideline
Current Task
Developer Prompt
↓
Prompt hoàn chỉnh.
Developer không cần nhớ Template.
=================================================================
12. Event
Event là đơn vị dữ liệu nhỏ nhất.
Ví dụ:
id
timestamp
developer
task
phase
module
provider
model
duration
token
cost
prompt
response
intent
decision
artifacts
next_step
files
commit
parent
=================================================================
13. Metadata
AI chỉ sinh Metadata nghiệp vụ.
Ví dụ:
intent
decision
artifacts
next_step
Technical Metadata do Middleware sinh:
provider
model
duration
token
cost
developer
task
commit
timestamp
=================================================================
14. Event Pipeline
Sau mỗi AI Response.
Metadata Extractor
↓
Sinh Event
↓
Write JSON
↓
Update Cache
↓
Done
Không sinh Event nếu AI lỗi.
=================================================================
15. Git Integration
Git Hook sau Commit.
Tự động:
Đọc Commit Hash
↓
Update Event
↓
Done
=================================================================
16. Cache
CLI tự build.
overview.json
timeline.json
tasks.json
developers.json
Dashboard chỉ đọc Cache.
=================================================================
17. Dashboard
Dashboard chỉ là Read-only Viewer.
Không chỉnh sửa.
Các màn hình:
Overview
Timeline
Task Explorer
Developer Activity
Decision Graph (nếu kịp)
AI Collaboration Report
=================================================================
18. Report
Sinh tự động:
AI-COLLABORATION.md
Bao gồm:
Requirement Analysis
Architecture
Implementation
Testing
Deployment
Documentation
Lessons Learned
Metrics
=================================================================
19. MVP Scope
BẮT BUỘC
✅ CLI
✅ Prompt Compiler
✅ AI Adapter
✅ Event Logger
✅ Cache Builder
✅ Git Hook
✅ Summary
✅ Report
✅ Dashboard
KHÔNG LÀM
❌ Authentication
❌ Database
❌ Backend Server
❌ WebSocket
❌ MCP
❌ VSCode Extension
❌ Cursor Extension
❌ Cloud Sync
❌ Multi Workspace
=================================================================
20. Timeline
Milestone 1
CLI
Pipeline
Provider
Logger
Config
Milestone 2
Summary
Report
Git Hook
Cache
Milestone 3
Dashboard
Timeline
Developer Activity
Milestone 4
Testing
Docs
Release
=================================================================
21. Success Criteria
Developer chỉ cần:
adts task use FE-012
↓
adts ask
↓
Code
↓
Commit
↓
Done
Cuối Hackathon:
adts report
↓
Sinh AI Collaboration Log
adts dashboard
↓
Hiển thị toàn bộ quá trình cộng tác với AI.
=================================================================
 


