<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

## 项目约束

- 问本人之前先查 `DECISIONS.md` 和 `NOT-DOING.md`。
- 审批（2026-11-08 本人确认）：自动检查和独立审阅都通过、且合并不会自动触发上线时，可直接合并主干，事后汇报。
- 须本人批准：正式上线（包括会自动触发上线的合并）、真实数据、删数据或未提交的文件、花钱、对外发消息、密钥、权限、改产品方向；拿不准先不做。
- 部署后确认线上版本包含这次提交，没核实不算完成。
- 验收运行 `npm run lint` 和 `npm run build`；不要运行 seed 或写生产库。
