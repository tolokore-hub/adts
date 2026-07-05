# CONTRIBUTING.md
Rule
Không viết logic trong CLI.

CLI chỉ parse command.

Business nằm trong Pipeline.

Không hardcode Provider.

Mọi Provider implement

AIProvider.

Không đọc JSON trực tiếp trong Dashboard.

Dashboard chỉ đọc Cache.

Không tạo thêm Database.

Không dùng Global State.

Unit Test bắt buộc.