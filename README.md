# 交易所活动榜

<img src="./assets/readme/hero.svg" width="100%" alt="一张活动清单，读不到起止时间的条目会被标成待核实">

这个网页把交易所、钱包和链上协议的活动收成一份榜。榜上只出现两种记录：人工核对过的，或者程序从官方页面、官方接口成功读到的。读不到起止时间的，会标成「待核实」，不算进进行中。

旧的种子数据还在 `data/unverified-seed-activities.json`，不会当成真活动展示。

## 在本机打开

需要 Node.js。

```bash
npm install
npm run dev
```

如果要让它帮你整理字段，在 `.env.local` 里放 `GEMINI_API_KEY`。不放也能看已经采集到的活动。

长驻运行时，启动会采一次，之后每 30 分钟再采一次。页面上的手动刷新走 `POST /api/refresh`。`GET /api/refresh` 只给带着 `CRON_SECRET` 的定时任务用。
