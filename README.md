# agent-skills-cloud

Repository lưu trữ sẵn 5 bộ skill cho AI coding agent (Antigravity / universal `.agents/skills/`) để tự động sử dụng trong các phiên Cloud mới.

## Các bộ skill đã cài (56 skills trong `.agents/skills/`)

| # | Nguồn GitHub | Số lượng | Ghi chú |
|---|--------------|----------|---------|
| 1 | [`DietrichGebert/ponytail`](https://github.com/DietrichGebert/ponytail) | 7 | `ponytail`, `ponytail-audit`, `ponytail-debt`, `ponytail-gain`, `ponytail-help`, `ponytail-review`, `ponytail-task-to-pr` |
| 2 | [`Graphify-Labs/graphify`](https://github.com/Graphify-Labs/graphify) | 1 | `graphify` (`SKILL.md` + `references/` từ `skills/graphify` trên nhánh `v8`) |
| 3 | [`addyosmani/agent-skills`](https://github.com/addyosmani/agent-skills) | 26 | Bộ engineering skills đầy đủ (bao gồm `test-driven-development`) |
| 4 | [`obra/superpowers`](https://github.com/obra/superpowers) | 15 | Bộ superpowers đầy đủ (`test-driven-development` được đổi tên thành `superpowers-test-driven-development` để tránh trùng với `addyosmani/agent-skills`) |
| 5 | [`nextlevelbuilder/ui-ux-pro-max-skill`](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | 7 | `ui-ux-pro-max`, `design`, `design-system`, `brand`, `ui-styling`, `banner-design`, `slides` |

## Sử dụng trên môi trường Cloud

Gắn repo này vào Project trên Antigravity Cloud — toàn bộ 56 skill trong `.agents/skills/*/SKILL.md` sẽ tự động được nhận diện ở các phiên Cloud mới.
