# 电影知识图谱生产发布

正式入口为 `https://doctor-dog.com/ai/skills/knowledge-graph`。前端静态资源由云服务器 Nginx 读取，后端仍在本机运行，经 FRP 映射为云服务器的 `127.0.0.1:6000`。

## 配置与鉴权

- 默认访问密钥直接配置在 `apps/ai/src/service/knowledge-graph.ts`，由前端在每个 KG 请求中添加 `X-API-Key`。更换密钥时修改该常量并重新构建发布；手动连接仍可使用其他密钥。
- 本地开发自动连接，生产通过 `.env.production` 的 `KG_PROXY_AUTH_ENABLED=true` 开启自动连接。
- KG 请求使用同源 `/ai/kg/*`。其他业务 API 的默认地址保持不变。
- Nginx 只负责转发，TLS server 中直接引用 `/lihong/code/doctor-dog-web/deploy/nginx/kg-proxy.locations.conf`。配置随 Git 更新，不需要单独的密钥文件或配置生成脚本。
- 前端使用的默认密钥会包含在发布资源中，本项目按可公开使用的访问值维护。

`deploy/nginx/kg-proxy.locations.conf` 只允许以下接口：

| 路径 | 允许的方法 |
| --- | --- |
| `/ai/kg/overview` | GET |
| `/ai/kg/graph` | GET |
| `/ai/kg/search` | POST |
| `/ai/kg/merge` | POST |
| `/ai/kg/answer` | POST |

Nginx 的 GET 限制同时允许 HEAD；后端决定是否支持 HEAD。未列出的 `/ai/kg/` 路径（包括 `ingest`）一律返回 404。五个精确路径优先于原有 `/ai/` SPA 前缀，避免 API 返回 HTML。

## 发布顺序

1. 从已审核提交创建隔离发布目录，保留原工作区中的其他改动。确认本地后端和 FRP 正常运行。
2. 在服务器备份当前前端提交和实际 Nginx 配置。确认实际 `doctor-dog.com` TLS server 引用上述仓库内的路由文件，保留其他线上配置。
3. 执行 `nginx -t`，通过后 reload。验证带 `X-API-Key` 的同源 `overview` 返回 JSON；不带密钥返回 401，`/ai/kg/ingest` 返回 404，错误方法被拒绝。
4. 在隔离目录本地执行 `KG_PROXY_AUTH_ENABLED=true pnpm --filter ai build`，并运行 `pnpm --filter ai test`。服务器不构建，其他应用的 dist 保持不变。
5. 提交并推送构建产物，再由服务器更新到指定提交。
6. 验证页面自动连接、真实图谱统计、检索问答和浏览器控制台；检查新静态资源可访问，保存截图与发布前后提交记录。

## 回滚

保留发布前的已知正常提交和 Nginx 备份。需要回滚时，将线上工作目录恢复到已记录的前端提交，并根据实际故障恢复 Nginx 备份；每次配置恢复先 `nginx -t`，通过后再 reload。只回滚本次发布，不清理数据库、图谱、FRP 数据或服务器私有密钥文件。

如果取消服务器代理自动鉴权，将 `.env.production` 的开关设为 `false`，或用 `KG_PROXY_AUTH_ENABLED=false pnpm --filter ai build` 显式覆盖后发布，页面会回退手动连接。仅省略命令行开关不会覆盖生产默认值。静态前端不会自行读取服务器 `.env`。
