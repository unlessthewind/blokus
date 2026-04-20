# Blokus 角斗士棋 - 多人在线对战

一个基于 Supabase Realtime 的 Blokus 多人在线对战游戏。

## 游戏规则

- 20×20 棋盘，4个玩家
- 每人21块不同形状的多联骨牌
- 第一块必须覆盖己方起始角
- 后续落子必须与己方棋子角接触，不能边接触
- 剩余格数最少者获胜

## 部署步骤

### 1. 创建 Supabase 数据表

在 Supabase 控制台 → SQL Editor 中执行：

```sql
-- 创建房间表
CREATE TABLE blokus_rooms (
    room_id TEXT PRIMARY KEY,
    host_id TEXT,
    players JSONB,
    status TEXT,
    created_at TIMESTAMP
);

-- 创建游戏状态表
CREATE TABLE blokus_games (
    room_id TEXT PRIMARY KEY,
    board JSONB,
    current_turn INTEGER,
    used_pieces JSONB,
    updated_at TIMESTAMP
);

-- 启用 Realtime
ALTER PUBLICATION supabase_realtime ADD TABLE blokus_rooms;
ALTER PUBLICATION supabase_realtime ADD TABLE blokus_games;
```

### 2. 部署到 GitHub Pages

1. 在 GitHub 创建新仓库，比如 `blokus`
2. 上传 `index.html` 文件
3. Settings → Pages → Source: main branch → Save
4. 等待部署完成，访问 `https://你的用户名.github.io/blokus/`

### 3. 玩家流程

1. 创建房间 → 复制邀请链接
2. 分享给微信好友
3. 好友点链接加入
4. 所有人准备后，房主开始游戏
5. 不足4人时 AI 自动补位

## 技术栈

- 原生 HTML + CSS + JavaScript
- Supabase Realtime（实时通信）
- GitHub Pages（免费部署）
